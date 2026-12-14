# exorCISm

![Release Build](https://img.shields.io/github/actions/workflow/status/UoA-eResearch/exorCISm/tag.yml?style=flat&label=release&logo=github) ![Main Build](https://img.shields.io/github/actions/workflow/status/UoA-eResearch/exorCISm/main.yml?style=flat&label=main&logo=github)

CIS Benchmark hardening, packaged as one Ansible role per operating system target. 

The collection is `uoa_eresearch.exorcism`. The `ubuntu2404` role applies the CIS Ubuntu Linux 24.04 LTS Benchmark v2.0.0, and the `ubuntu2604` role applies the CIS Ubuntu Linux 26.04 LTS Benchmark v1.0.0. The examples below use `ubuntu2404`; use `ubuntu2604` for a 26.04 host. Running the role with its shipped defaults gives a sensibly hardened host. It does not implement every CIS control, because some of them break working systems. Controls that carry that risk are opt-in, and everything the role cannot guess is a variable you supply.

## Requirements

- ansible-core 2.16 or later, which is the version Ubuntu 24.04 packages
- ansible-core 2.20 or later for `ubuntu2604`, which is the version Ubuntu 26.04 packages, because earlier versions do not support its Python 3.14

Every change is tested against ansible-core 2.16, 2.19 and 2.21 on Ubuntu 24.04, and 2.20 and 2.21 on Ubuntu 26.04. Older versions may work and are not checked, so `ansible-galaxy` warns and continues on those.

## Install

```sh
ansible-galaxy collection install git+https://github.com/UoA-eResearch/exorCISm.git
```

That tracks the default branch. Pin to a release instead, so an upstream change cannot alter what a host gets on the next run.

```sh
ansible-galaxy collection install git+https://github.com/UoA-eResearch/exorCISm.git,v0.9.0
```

To pin it in a project, put the same reference in `requirements.yml` and install with `ansible-galaxy collection install -r requirements.yml`.

```yaml
collections:
  - name: https://github.com/UoA-eResearch/exorCISm.git
    type: git
    version: v0.9.0
```

## Quick start

Always dry run first. This changes nothing and prints a diff of every file the role would write.

```sh
ansible-playbook uoa_eresearch.exorcism.ubuntu2404 -i inventory.yml --check --diff
```

Read the diff for `/etc/ssh/sshd_config.d/90-ssh.conf` before anything else. If you have set `exorcism_ssh_allow_users`, confirm your own account appears in it. Getting that wrong locks everyone out of the host.

When the diff looks right, apply it, and keep a second session open until you have confirmed you can still log in.

```sh
ansible-playbook uoa_eresearch.exorcism.ubuntu2404 -i inventory.yml
```

Add `--limit web01` to target one host or group.

## Variables

Every variable is optional. Running the role with none set still hardens the host. These are the ones most hosts need.

| Variable | Default | Set this when |
|---|---|---|
| `exorcism_ssh_allow_users` | `[]` | Restricting SSH to named accounts. Empty permits all users, and setting it replaces the list rather than adding to it |
| `exorcism_ipv4_ip_forward` | `0` | The host routes traffic, such as Docker, KVM, k3s or NAT |
| `exorcism_blacklist_kernel_modules_exclude` | `[]` | The host runs containers, which need `overlay`, or uses snaps, which need `squashfs` |
| `exorcism_blacklist_network_modules_exclude` | `[]` | The host needs an uncommon transport, such as `sctp` for telecoms signalling or `can` for a vehicle bus |
| `exorcism_ntp_servers` | `[]` | You have internal time servers |
| `exorcism_ntp_fallback_servers` | `[]` | The host uses `systemd-timesyncd`. CIS 2.3.2.1 requires `FallbackNTP` as well as `NTP`, and it fails until both are set |
| `exorcism_password_excluded_users` | `[]` | Service accounts must not have passwords expire or lock |
| `exorcism_shell_timeout` | `900` | Users keep idle shells open, such as tmux or screen panes, which close with their scrollback when the timeout fires. Set `0`, which leaves 5.4.3.2 failing |
| `exorcism_ssh_disable_forwarding` | `true` | It is a bastion, or users need port forwarding. Set `false` |
| `exorcism_ssh_allow_groups` | `[]` | Restricting SSH to named groups, which is the only way to express every directory user. With `exorcism_ssh_allow_users` also set, a user must match both |
| `exorcism_ssh_omit_directives` | `[]` | Another tool owns an sshd keyword, and the role should stop writing it |
| `exorcism_rp_filter` | `1` | The host is multi-homed and routes asymmetrically. Set `2` for loose mode |
| `exorcism_ipv6_accept_ra` | `0` | The host gets its IPv6 address by SLAAC and you cannot name the interface below. Set `1`, or it loses that address on the next boot |
| `exorcism_ipv6_accept_ra_interfaces` | `[]` | The host gets its IPv6 address by SLAAC. Name the uplink, which keeps its address while 3.3.2.7 and 3.3.2.8 still pass |
| `exorcism_remove_apport` | `true` | It is a desktop or DGX image, where purging `apport` takes metapackages with it. Set `false` |
| `exorcism_motd_text` | the warning banner | The site has its own `/etc/motd`, such as a name or ASCII logo, which the role otherwise overwrites |
| `exorcism_disable_bluetooth` | `true` | The host has bluetooth peripherals, such as a keyboard or mouse. Set `false`, or they stop working |
| `exorcism_disable_wireless` | `true` | The host uses wireless networking. Set `false` |
| `exorcism_web_server_action` | `purge` | The host serves HTTP, including where a web server only terminates TLS for an application. Set `keep` |
| `exorcism_print_server_action` | `purge` | cups is a dependency of other packages, as on desktop and DGX images. Set `mask`, or `keep` on a host that prints |
| `exorcism_avahi_action` | `purge` | avahi is a dependency of other packages, as on desktop and DGX images. Set `mask`, or `keep` where the host is found by mDNS |
| `exorcism_banner_text` | the CIS warning | Your compliance scanner compares the login banners against its own text, as Tenable does, or the site has its own wording |
| `exorcism_cron_allow_extra_users` | `[]` | Users other than root need `crontab`. Without this only root can edit a crontab, although jobs root installs for a user still run |
| `exorcism_restrict_motd_files` | `true` | You want to keep Ubuntu's dynamic message of the day. Set `false` |
| `exorcism_sudoers_dropin` | `true` | Another tool manages `/etc/sudoers.d` and removes files it did not write, as Puppet's sudo module does. Set `false`, and have that tool set `use_pty`, and on 24.04 a sudo log file. su stays restricted |
| `exorcism_apt_https` | `false` | 26.04 only. Your mirrors serve HTTPS, and you want 1.2.1.10 and 1.2.1.11 to pass. Set `true` to rewrite `http://` repository URIs |
| `exorcism_ipv4_route_localnet` | `0` | 26.04 only. The host is a Kubernetes node, where kube-proxy needs it for NodePorts on localhost. Set `1` |

For a worked example covering these in context, see [playbooks/ubuntu2404_example.yml](playbooks/ubuntu2404_example.yml). For the complete reference of every variable, with types, defaults and permitted values, run `ansible-doc -t role uoa_eresearch.exorcism.ubuntu2404`.

Variables fall into three kinds. Some are values the role cannot guess. Some are controls applied by default that you turn off when one breaks something. The rest are extra hardening left off by default because it can break a working system.

Four sections are off by default and are enabled per host. Set `exorcism_section_1_3_apparmor_enabled` to apply AppArmor, which confines applications by profile and blocks one whose profile does not match how you run it. Set `exorcism_section_1_4_bootloader_enabled`, with a hash from `grub-mkpasswd-pbkdf2` in `exorcism_grub_password_hash`, to password-protect editing GRUB boot entries; the host still boots unattended. Set `exorcism_section_4_4_firewall_enabled` to let the role own the host's iptables rulesets, after reading the rules it writes, because a default-DROP policy applied without review can cut the host off. Both benchmarks audit ufw only, so a compliance scan does not credit those rules. Set `exorcism_section_6_3_integrity_enabled` to install AIDE, whose first run builds a database of every file it watches and takes minutes to hours.

GDM configuration is on by default but applies only where GDM is installed, so a headless host is unaffected.

## Writing your own playbook

Most teams want their own playbook, so the variables live in their repository and get reviewed like any other change.

```yaml
- name: Harden research compute nodes
  hosts: compute
  become: true
  roles:
    - role: uoa_eresearch.exorcism.ubuntu2404
      vars:
        exorcism_ssh_allow_users: [alice, bob]
        exorcism_ipv4_ip_forward: 1
```

For a mixed estate, put the variables in inventory group vars instead, so each group gets what it needs and the playbook stays empty.

## Connecting to hosts

The role changes SSH configuration, so be deliberate about how you connect.

| Flag | Purpose |
|---|---|
| `-u alice` | Connect as a specific remote user |
| `--private-key ~/.ssh/id_ed25519` | Use a specific SSH key |
| `-k` | Prompt for the SSH password instead of using a key |
| `-K` | Prompt for the sudo password on the target |

## Applying part of the role

Every CIS section carries a tag, so sections can be applied or skipped individually. List them with `--list-tags`, then use `--tags 5.1_ssh` to run one or `--skip-tags 4.4_firewall` to exclude one.
