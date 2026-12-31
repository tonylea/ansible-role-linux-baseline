# linux_baseline

Base setup for every Linux machine in the homelab:

- Packages installed, but never updated: patching is a separate, manual play.
- `unattended-upgrades` and its apt settings removed.
- `nano`, `wget` and `iproute2` installed.
- Timezone `Europe/London` and locale `en_GB.UTF-8`.
- Time kept by chrony from the UK NTP pool.
- IPv6 off on every interface.
- Passwordless sudo rules removed from `/etc/sudoers.d`, and the run fails if `/etc/sudoers` holds one.

Tested on Debian trixie (Raspberry Pi OS).

## Variables

| Variable | Default |
| --- | --- |
| `linux_baseline_packages` | `[nano, wget, iproute2]` |
| `linux_baseline_timezone` | `Europe/London` |
| `linux_baseline_locale` | `en_GB.UTF-8` |
| `linux_baseline_ntp_pool` | `uk.pool.ntp.org` |

## Requirements

The `ansible.posix` and `community.general` collections, pinned in `requirements.yml`.

## Usage

```yaml
- hosts: linux
  become: true
  roles:
    - linux_baseline
```

## Development

Tests run with Molecule in a Debian trixie container running systemd, and check the machine's real state.
Before converging, the test dry-runs the role (`--check`) on the fresh container.
Every run, dry or real, first refreshes apt's package lists, since a fresh host has none; in a dry run, that refresh is the one change the role makes.

```sh
pip install -r requirements-test.txt
molecule test
```

Commits follow Conventional Commits.
Releases are versioned and tagged automatically from `main`.
