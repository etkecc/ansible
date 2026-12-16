<!--
SPDX-FileCopyrightText: 2023-2026 Aine <https://etke.cc>
SPDX-FileCopyrightText: 2025 QEDeD
SPDX-FileCopyrightText: 2026 Slavi Pantaleev

SPDX-License-Identifier: GPL-3.0-or-later
-->

# system/security/ssh

This role manages **OpenSSH server (sshd)** configuration and **authorized / unauthorized SSH keys**.
It is primarily focused on **security hardening** while still allowing controlled exceptions for specific workflows (for example, port forwarding or tunnels).

> **NOTE**: See [`defaults/main.yml`](./defaults/main.yml) for the authoritative and complete list of supported variables and their default values.

---

## Overview

When enabled, this role:

* Applies a hardened `sshd_config` based on configurable defaults
* Manages SSH service name differences across distributions
* Controls authentication methods, forwarding features, crypto settings, and session behavior
* Manages authorized and revoked SSH public keys

---

## Core options

### Enable / service handling

* `system_security_ssh_enabled` (bool, default: `true`)

  * Enables or disables SSH hardening managed by this role.

* `system_security_ssh_services` (list, default: `["sshd", "ssh"]`)

  * Possible SSH service names to manage (distribution-dependent).

* `system_security_ssh_port` (int, default: `22`)

  * SSH daemon listening port.
  * ⚠️ **Has no effect on hosts where `sshd` is socket-activated**, which is the default on Ubuntu 24.04 and newer. There the listening port comes from `ssh.socket`'s `ListenStream=` and `sshd` is handed that socket, so the `Port` directive this role writes is ignored. Change the port on the socket unit instead (a `systemd` drop-in for `ssh.socket`), or disable `ssh.socket` and enable `ssh.service`. On Debian 13 with `ssh.socket` enabled by hand, the reload at the end of this role fails outright; see [`molecule/README.md`](./molecule/README.md) for the details.

---

## Authentication & access control

* `system_security_ssh_pubkey_authentication` (bool, default: `true`)

  * Enables or disables public key authentication.

* `system_security_ssh_password_authentication` (bool, default: `false`)

  * Enables or disables password authentication.

* `system_security_ssh_challenge_response_authentication` (bool, default: `false`)

  * Controls challenge-response authentication (for example, OTP-based auth).

* `system_security_ssh_permit_empty_passwords` (bool, default: `false`)

  * Allows or blocks empty passwords.

* `system_security_ssh_permit_root_login` (bool, default: `true`)

  * Controls root login over SSH.

* `system_security_ssh_max_auth_tries` (int, default: `3`)

  * Maximum number of authentication attempts per connection.

---

## Session & connection behavior

* `system_security_ssh_login_grace_time` (int, default: `30`)

  * Time (in seconds) allowed for successful login before disconnect.
  * `0` disables the timer, leaving stalled pre-auth connections un-reaped; keep it finite.

* `system_security_ssh_per_source_max_startups` (int, default: `4`)

  * Caps unauthenticated connections per source IP (`PerSourceMaxStartups`).
  * Requires OpenSSH ≥ 8.5. Set to `0` on older hosts (e.g. Debian bullseye, Ubuntu 20.04) to omit the directive, which they reject.

* `system_security_ssh_client_alive_interval` (int, default: `120`)

  * Interval (in seconds) for keepalive messages.

* `system_security_ssh_use_dns` (bool, default: `false`)

  * Enables or disables DNS lookups for incoming connections.

* `system_security_ssh_use_pam` (bool, default: `true`)

  * Enables or disables PAM integration.

---

## Forwarding, tunnels & graphical access

These options are **disabled by default** to reduce attack surface.

* `system_security_ssh_allow_tcp_forwarding` (bool, default: `false`)

  * Controls `AllowTcpForwarding`.
  * Enable this if you rely on:

    * SSH local or remote port forwarding
    * VS Code Remote / Remote Tunnels

* `system_security_ssh_allow_streamlocal_forwarding` (bool, default: `false`)

  * Controls `AllowStreamLocalForwarding`.

* `system_security_ssh_allow_agent_forwarding` (bool, default: `false`)

  * Controls `AllowAgentForwarding`.
  * Keep this off unless a workflow needs agent forwarding. A compromised server can use a forwarded agent to reach other hosts the key opens.

* `system_security_ssh_gateway_ports` (bool, default: `false`)

  * Controls `GatewayPorts`.

* `system_security_ssh_permit_tunnel` (bool, default: `false`)

  * Controls `PermitTunnel`.

* `system_security_ssh_x11_forwarding` (bool, default: `false`)

  * Enables or disables X11 forwarding.

---

## Environment, logging & UX

* `system_security_ssh_accept_env` (string, default: `'LANG LC_*'`)

  * Environment variables accepted from the client.

* `system_security_ssh_print_last_log` (bool, default: `true`)

  * Shows last login information on successful login.

* `system_security_ssh_print_motd` (bool, default: `false`)

  * Enables or disables MOTD printing.

* `system_security_ssh_compression` (bool, default: `false`)

  * Enables or disables SSH compression.

---

## Crypto & protocol hardening

The three crypto variables default to an empty string, which means **auto**. On every run the role asks the host's OpenSSH client which algorithms it supports (`ssh -Q KexAlgorithms`, `ssh -Q HostKeyAlgorithms`, `ssh -Q MACs`) and renders an allow-list from the preferred set. Names the host does not implement are dropped before `sshd_config` is written, so the same defaults work on OpenSSH 8.x, 9.x and 10.x without per-host tuning.

* `system_security_ssh_macs` (string, default: `''`)

  * MAC algorithms. Auto keeps only `umac-128-etm@openssh.com`, `hmac-sha2-512-etm@openssh.com` and `hmac-sha2-256-etm@openssh.com`.

* `system_security_ssh_kex_algorithms` (string, default: `''`)

  * Key exchange algorithms. Auto puts post-quantum hybrids first: `mlkem768x25519-sha256` and the other ML-KEM hybrids on 9.9+, `sntrup761x25519-sha512` and its `@openssh.com` name on 8.5+, then `curve25519-sha256` and the finite-field group16/group18 fallbacks.
  * The server can only offer these. The client's own preference still decides which one is negotiated, so an old client that prefers `curve25519-sha256` will still pick it. To force post-quantum on a controlled fleet, set an explicit list with only the hybrids you want.
  * Hosts older than OpenSSH 8.5 have no post-quantum KEX. The role warns when the effective list contains neither `mlkem` nor `sntrup`.

* `system_security_ssh_host_key_algorithms` (string, default: `''`)

  * Host key algorithms. Auto prefers `ssh-mldsa44-ed25519` and its certificate form when the build reports them (OpenSSH 10.6+), then Ed25519, RSA-SHA2 and ECDSA, including their certificate forms. `ssh-rsa` (SHA-1) is never included.
  * A setting is only useful if the host has the matching host key. Debian's OpenSSH 10.6 package generates `/etc/ssh/ssh_host_mldsa44_ed25519_key` by default, and `ssh-keygen -A` creates it on builds that support it.

Set any of the three variables to a comma-separated list to replace the computed policy. A list that starts with `-` keeps the old deny-list behaviour and subtracts from the build's defaults instead. The rendered file is still checked with `sshd -t` before it replaces the live one, so an explicit list with an algorithm this build does not implement fails the run safely.

> The role configures `sshd`; it does not install or upgrade OpenSSH. Keep the package current with your normal OS update process.

---

## Authorized / unauthorized SSH keys

This role can **add and revoke SSH public keys** automatically.

### Authorized keys

* `system_security_ssh_authorizedkeys_auto` (list)

  * Intended for **group vars**.

* `system_security_ssh_authorizedkeys_host` (list)

  * Intended for **host vars**.

* `system_security_ssh_authorizedkeys` (list)

  * Combined list used by the role:

    ```yaml
    system_security_ssh_authorizedkeys: "{{ system_security_ssh_authorizedkeys_auto + system_security_ssh_authorizedkeys_host }}"
    ```

* `system_security_ssh_authorized_keys_file` (string, default: `'.ssh/authorized_keys'`)

  * Controls the `AuthorizedKeysFile` path.
  * Additional absolute paths are allowed by sshd, but the role does not create them or set their permissions. Add one only when another role owns it.

### Unauthorized (revoked) keys

* `system_security_ssh_unauthorizedkeys_auto` (list)

  * Intended for **group vars**.

* `system_security_ssh_unauthorizedkeys_host` (list)

  * Intended for **host vars**.

* `system_security_ssh_unauthorizedkeys` (list)

  * Combined list of keys to remove from `authorized_keys`.

---

## SFTP

* `system_security_ssh_subsystem_sftp_path` (string)

  * Path to the `sftp-server` binary.

---

## Extensions

* `system_security_ssh_extension` (string, default: `''`)

  * Allows injecting **additional raw sshd configuration** lines.
  * A block without a `Match` line is placed **before** the role's own directives, so a keyword set here wins over the role's default: sshd uses the first value it reads for most keywords.
  * A block that contains a `Match` line is placed at the **end** instead. A `Match` block at the top would capture every role directive that follows it. Use this form for per-user or per-group overrides, and set the matching role variable for global changes.

Example:

```yaml
system_security_ssh_extension: |
  Match User deploy
    AllowTcpForwarding yes
```

---

## Examples

### 1. Hardened default SSH (recommended baseline)

Minimal configuration relying on secure defaults:

```yaml
system_security_ssh_enabled: true
system_security_ssh_port: 22
system_security_ssh_password_authentication: false
system_security_ssh_pubkey_authentication: true
system_security_ssh_permit_root_login: false
```

---

### 2. Enable SSH port forwarding (VS Code Remote / tunnels)

Required for VS Code Remote, SSH tunnels, and similar tooling:

```yaml
system_security_ssh_allow_tcp_forwarding: true
system_security_ssh_allow_streamlocal_forwarding: true
```

> ⚠️ Consider limiting this to specific users using `Match` blocks via `system_security_ssh_extension`.

---

### 3. Bastion / jump host

Typical configuration for a bastion host with forwarding but no shell access extensions:

```yaml
system_security_ssh_allow_tcp_forwarding: true
system_security_ssh_gateway_ports: false
system_security_ssh_x11_forwarding: false
system_security_ssh_permit_tunnel: false
system_security_ssh_use_dns: false
```

---

### 4. Group-wide authorized SSH keys

Define shared keys at group level:

```yaml
system_security_ssh_authorizedkeys_auto:
  - "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... user1@example"
  - "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5BBBB... user2@example"
```

---

### 5. Host-specific authorized SSH keys

Add or override keys for a single host:

```yaml
system_security_ssh_authorizedkeys_host:
  - "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5CCCC... deploy@example"
```

---

### 6. Revoke compromised or obsolete SSH keys

Remove keys from `authorized_keys` while keeping others intact:

```yaml
system_security_ssh_unauthorizedkeys_auto:
  - "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5OLDKEY... old@example"
```

---

### 7. Disable root login but allow deploy user with forwarding

```yaml
system_security_ssh_permit_root_login: false

system_security_ssh_extension: |
  Match User deploy
    AllowTcpForwarding yes
    X11Forwarding no
```

---

### 8. Custom SFTP-only setup

Useful for restricted file transfer users:

```yaml
system_security_ssh_extension: |
  Match User sftpuser
    ForceCommand internal-sftp
    AllowTcpForwarding no
    X11Forwarding no
```

---

## Notes

* Backward-compatible variables are preserved to avoid breaking existing inventories.
* Security-sensitive features (forwarding, tunnels, X11) are **disabled by default**.
* Always validate changes using `sshd -t` after applying custom extensions.
* Useful references:
  * [sshd_config manual](https://man.openbsd.org/sshd_config)
  * [Mozilla OpenSSH guidelines](https://infosec.mozilla.org/guidelines/openssh)
  * [openSUSE SSH guide](https://doc.opensuse.org/documentation/leap/security/html/book-security/cha-ssh.html#ex-sshd-conf)

---

## Testing

The role has a [Molecule](https://ansible.readthedocs.io/projects/molecule/) test suite. See [`molecule/README.md`](./molecule/README.md) for what it covers, what it deliberately does not, and how to run it.

---

## Releases

Tags are computed from the state of the repository rather than from commit messages: [`bin/compute-next-tag.sh`](./bin/compute-next-tag.sh) continues the release series of the newest existing tag whenever a commit touches `defaults/`, `meta/`, `tasks/` or `templates/`, and the [autotag workflow](./.github/workflows/autotag.yml) pushes the result. Commits which only touch documentation, CI configuration or the test suite are not released.

This role deploys no software of its own and so has no version to name a release after; the version component of the tags is a number chosen by hand. To open a new series — for a breaking change to the role's variables, say — tag one commit as `v2.0.0-0` by hand, and everything after it continues from there.

---

## Development

You can optionally install a Git pre-commit hook (via [mise](https://mise.jdx.dev/) + [prek](https://prek.j178.dev/)) that runs formatting and linting checks before each commit. See [`.pre-commit-config.yaml`](./.pre-commit-config.yaml) for which hooks are to be executed.

To install the hook, run the [`just`](https://github.com/casey/just) command below:

```sh
just prek-install-git-pre-commit-hook
```
