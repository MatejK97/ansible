# ansible

Ansible for the homelab's two Linux hosts: the cloud VPS (`vps01`) and the
Hyper-V VM at home (`ubuntu01`). It codifies the host setup that was first done
by hand: hardening, WireGuard, Docker, k3s, swap and the restic backups.

What it deliberately does **not** manage:

- **Services** (GitLab, Traefik, Renovate, BIND9, the runners, rest-server):
  those are Docker Compose repos deployed by GitLab CI.
- **Kubernetes workloads**: ArgoCD deploys those from the `gitops` repo.
- **netplan** (static IPs): a mistake there takes the host off the network,
  so it stays a manual, console-only change.

## Layout

```
ansible.cfg                  inventory path, SSH pipelining, readable output
site.yml                     one playbook, three plays (all / vps / home)
requirements.yml             community.general (ufw, timezone), ansible.posix (sysctl)
inventories/homelab/
  hosts.yml                  groups: vps (vps01), home (ubuntu01)
  group_vars/all/            admin user, timezone, base packages, Docker log rotation
  group_vars/vps/            firewall rules, swap, k3s version, backup secrets (vault)
  group_vars/home/           GRUB menu, backup secret (vault); firewall off
  host_vars/                 addresses and WireGuard peers per host
roles/
  common          base packages, timezone, unattended upgrades, GRUB menu
  ssh_hardening   key-only SSH drop-in, validated with sshd -t, rolled back on failure
  firewall        ufw: SSH first, then the host's rules, then default deny
  fail2ban        SSH jail on the systemd journal; never bans VPN addresses
  swap            swap file, fstab entry, swappiness
  wireguard       key generated on the host, config from inventory
  docker          Docker CE repo and packages, log rotation, start after WireGuard,
                  networks, optional weekly image cleanup
  k3s             config.yaml, pinned install, kubeconfig for the admin user
  restic_backup   VPS backup script, systemd service + 15-minute timer
  restic_prune    retention + integrity check on the home VM (append-only repo),
                  then the off-site copy to S3 with its own retention and a healthchecks.io ping
```

| Role | vps01 | ubuntu01 |
|---|---|---|
| common, ssh_hardening, wireguard, docker | yes | yes |
| firewall | yes (enabled) | yes (disabled, see below) |
| fail2ban, swap, k3s, restic_backup | yes | — |
| restic_prune | — | yes |

## Safety by design

These hosts are already running, so the roles are written to be safe to apply
on top of the manual setup:

- **Disruptive restarts are opt-in.** If the Docker, WireGuard or k3s config
  changes, the role writes it and prints a reminder, but doesn't restart the
  service, unless `docker_allow_restart`, `wireguard_allow_restart` or
  `k3s_allow_restart` is `true`. Restarting Docker restarts GitLab; restarting
  WireGuard can cut the very connection Ansible is using.
- **SSH can't lock you out.** The role refuses to disable passwords if the admin
  user has no `authorized_keys`, validates with `sshd -t`, rolls back on
  failure, and only *reloads* sshd (open sessions stay up).
- **The firewall allows SSH before enabling.** The home VM's firewall stays off
  (`firewall_enabled: false`) until you decide to turn it on.
- **WireGuard private keys never leave the host.** The role generates one only
  if missing, and only ever reads the public key.
- **k3s is never upgraded by accident.** The role installs the pinned version
  if k3s is missing, and otherwise only reports a version mismatch.
- **Secrets live in Ansible Vault** and are written with `no_log`.

## First run

Run Ansible from the **home VM** (Windows can't run it natively).

1. **Install Ansible and the collections:**
   ```bash
   sudo apt install -y pipx && pipx ensurepath
   pipx install --include-deps ansible
   pipx inject ansible ansible-lint
   ansible-galaxy collection install -r requirements.yml
   ```

2. **Fill in the WireGuard public keys** in `host_vars/vps01.yml`. The role
   refuses to run while a `REPLACE_WITH_...` placeholder is left. On the VPS:
   ```bash
   sudo wg show wg0 dump | awk 'NR>1 {print $1, $4}'
   ```
   (public key, then allowed IPs: `10.10.0.2/32` is the home VM, `.3` Windows,
   `.4` the phone).

3. **Create the vaults** from the examples, with values from KeePassXC:
   ```bash
   cp inventories/homelab/group_vars/vps/vault.yml.example  inventories/homelab/group_vars/vps/vault.yml
   cp inventories/homelab/group_vars/home/vault.yml.example inventories/homelab/group_vars/home/vault.yml
   # edit both, then:
   ansible-vault encrypt inventories/homelab/group_vars/*/vault.yml
   ```
   Store the vault password in KeePassXC too.

4. **SSH access:** the home VM needs to reach `matej@10.10.0.1` (it already
   does) and itself at `192.168.1.145`. For the latter, either add the VM's own
   key to its `authorized_keys`, or set `ansible_connection: local` in
   `host_vars/ubuntu01.yml` when you always run from the VM.

5. **Dry run first, always:**
   ```bash
   ansible-playbook site.yml --check --diff -K --ask-vault-pass
   ```
   `-K` asks for the sudo password. Read the diff: on hosts that were set up by
   hand, any change shown means the template and reality differ. Fix the
   variables until the dry run shows only intended changes, then run it for
   real without `--check`.

## Everyday use

```bash
# One role on one host
ansible-playbook site.yml --limit vps01 --tags firewall --check --diff -K --ask-vault-pass

# Apply a Docker config change and allow the restart this one time
ansible-playbook site.yml --limit ubuntu01 --tags docker -e docker_allow_restart=true -K --ask-vault-pass
```

Tags: `common`, `ssh`, `wireguard`, `docker`, `firewall`, `fail2ban`, `swap`,
`k3s`, `backup`.

## CI

`.gitlab-ci.yml` runs `yamllint`, `ansible-playbook --syntax-check` and
`ansible-lint` (production profile) on every merge request, plus the shared
gitleaks and Trivy jobs from `ci-templates`. CI never connects to the hosts.

## About this copy

This is a published snapshot of a repository that runs on my self-hosted
GitLab. The encrypted `vault.yml` files are left out (only the `.example`
files are included), and `203.0.113.10` is a documentation address standing
in for the VPS's real public IP. More about the lab:
[homelab](https://github.com/MatejK97/homelab)
