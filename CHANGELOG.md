# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [3.0.0](https://github.com/tonylea/ansible-role-linux-baseline/compare/v2.1.2...v3.0.0) (2026-12-31)

### ⚠ BREAKING CHANGES

* the role no longer runs a full upgrade, no longer
  installs unattended-upgrades, and removes it, 20auto-upgrades and
  52unattended-upgrades-no-reboot from hosts it already built. Patch these
  hosts with the separate patch play.

### Features

* stop patching and remove unattended-upgrades ([4f0b878](https://github.com/tonylea/ansible-role-linux-baseline/commit/4f0b8789a86d6db548a2f5efdd582184f7dd22da))

## [2.1.2](https://github.com/tonylea/ansible-role-linux-baseline/compare/v2.1.1...v2.1.2) (2026-12-31)

### Bug Fixes

* stop a dry run skipping package tasks on a host without python3-apt ([f30a3d0](https://github.com/tonylea/ansible-role-linux-baseline/commit/f30a3d0b33e55a44ca338779f24c725f59a9bf5e))

## [2.1.1](https://github.com/tonylea/ansible-role-linux-baseline/compare/v2.1.0...v2.1.1) (2026-12-31)

### Bug Fixes

* probe for the apt module and the sysctl command before using them in check mode ([2e93556](https://github.com/tonylea/ansible-role-linux-baseline/commit/2e935564aab1bfac5bd2ebb21266adf1dccebbeb))
* refresh the package lists in check mode so a fresh host can find its packages ([575677a](https://github.com/tonylea/ansible-role-linux-baseline/commit/575677ae0211d842975e1ce599153eeb5069a725))
* skip the locale and chrony tasks in check mode until their packages exist ([922b791](https://github.com/tonylea/ansible-role-linux-baseline/commit/922b791e71496e0335fce2939aa99330b09c0c5c))

### Documentation

* say that CI dry-runs the role and that the dry run refreshes apt lists ([e348b67](https://github.com/tonylea/ansible-role-linux-baseline/commit/e348b674a7b798f9d09d4f5a388e155724020fe7))
* say that every run refreshes apt lists first, as the dry run's one change ([ee03251](https://github.com/tonylea/ansible-role-linux-baseline/commit/ee03251fae260886f6aae3467794735df7ca557f))

## [2.1.0](https://github.com/tonylea/ansible-role-linux-baseline/compare/v2.0.0...v2.1.0) (2026-12-14)

### Features

* remove passwordless sudo rules ([6003ed7](https://github.com/tonylea/ansible-role-linux-baseline/commit/6003ed7376b8272a69401a3a113489cb23ac1bd8))

## [2.0.0](https://github.com/tonylea/ansible-role-linux-baseline/compare/v1.1.0...v2.0.0) (2026-12-07)

### ⚠ BREAKING CHANGES

* the role no longer writes /etc/sudoers.d/<user>, and linux_baseline_sudo_user is
  gone. Playbooks must supply a become password.

### Features

* stop giving the login user passwordless sudo ([942c78f](https://github.com/tonylea/ansible-role-linux-baseline/commit/942c78fc4dd86a4f9688c0ddaf9e1197ccb9303a))

## [1.1.0](https://github.com/tonylea/ansible-role-linux-baseline/compare/v1.0.1...v1.1.0) (2026-12-03)

### Features

* turn off IPv6 on every interface ([4a925a4](https://github.com/tonylea/ansible-role-linux-baseline/commit/4a925a4bbaab721f3c106a2f7bce6f05f905981a))

### Documentation

* add a contributing guide ([81aa2df](https://github.com/tonylea/ansible-role-linux-baseline/commit/81aa2df86f6f753416297de8bf05ae79797b702a))
* put each sentence of the README on its own line ([cf14723](https://github.com/tonylea/ansible-role-linux-baseline/commit/cf14723676d31dcdd02a28aaa5c1140bc9c1f275))

## [1.0.1](https://github.com/tonylea/ansible-role-linux-baseline/compare/v1.0.0...v1.0.1) (2026-11-08)

### Bug Fixes

* set the locale in /etc/locale.conf, so systemd's link at /etc/default/locale survives ([4b07231](https://github.com/tonylea/ansible-role-linux-baseline/commit/4b0723184556899cdf740d749caf2b30404cfef9))

## 1.0.0 (2026-11-08)

### Features

* set up the base of every Linux machine ([f44a98b](https://github.com/tonylea/ansible-role-linux-baseline/commit/f44a98b416cf2fbe9f6a248dae4565faf8351830))

### Documentation

* describe what the role sets up and how to test it ([aff6573](https://github.com/tonylea/ansible-role-linux-baseline/commit/aff6573d79dc1b0f71c31d5f24bcf7db8b559d76))
