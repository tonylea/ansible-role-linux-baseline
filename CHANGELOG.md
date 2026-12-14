# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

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
