<!--
SPDX-FileCopyrightText: 2018-2026 Slavi Pantaleev
SPDX-FileCopyrightText: 2019-2022 Aaron Raimist
SPDX-FileCopyrightText: 2019-2023 MDAD project contributors
SPDX-FileCopyrightText: 2023 QEDeD
SPDX-FileCopyrightText: 2024 Fabio Bonelli
SPDX-FileCopyrightText: 2024 Nikita Chernyi
SPDX-FileCopyrightText: 2024-2026 Suguru Hirahara
SPDX-FileCopyrightText: 2026 spatterlight

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Molecule Testing

This role supports [Molecule](https://docs.ansible.com/projects/molecule/), an Ansible testing framework designed for developing and testing Ansible collections, playbooks, and roles.

## Prerequisites

To utilize Molecule you need to prepare several requirements:

- **x86** computer running one of these operating systems that make use of [systemd](https://systemd.io/):
  - **Archlinux**
  - **CentOS**, **Rocky Linux**, **AlmaLinux**, or possibly other RHEL alternatives (although your mileage may vary)
  - **Debian** (10/Buster or newer)
  - **Ubuntu** (18.04 or newer, although [20.04 may be problematic](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/ansible.md#supported-ansible-versions) if you run the Ansible playbook on it)
- `root` access on the computer which Molecule runs against
- [Ansible](http://ansible.com/) program
- [Python](https://www.python.org/)
  - Most distributions install Python by default, but some don't (e.g. Ubuntu 18.04) and require manual installation (something like `apt-get install python3`)
- [Docker](https://www.docker.com)
  - Access to Docker UNIX socket (`/var/run/docker.sock`) is required by default

## Installation

To set up the environment for using Molecule, run the command below on the terminal:

```bash
python3 -m venv ./molecule/venv
source ./molecule/venv/bin/activate
pip3 install -r ./molecule/requirements.txt
```

## Scenarios

Currently these testing scenarios are available. They differ only in the database that Etherpad is pointed at; each of them verifies the same things:

- the systemd service becomes active and Etherpad serves its index page, with the title that the role rendered into `settings.json`
- a pad is created, written to and read back through Etherpad's HTTP API, and then exported through a second, independent read path
- the pad is then looked for in the database itself, so that a scenario named after a backend cannot pass without Etherpad actually storing pads there
- the running Etherpad reports the version that `etherpad_version` asks for

Etherpad's HTTP API is unreachable with the shipped default (`authenticationMethod: sso`), so the scenarios switch it to API key authentication and hand it a key through a bind mount. See `molecule.yml` for details.

### `default`

Tests a standard Etherpad installation, storing pads in SQLite.

### `default-stale-container`

Tests that Etherpad is still considered to need a restart when its configuration changed, but the service was not restarted afterwards (e.g. because a previous run failed midway).

### `mariadb`

Tests a standard Etherpad installation with the MariaDB database, reached over a UNIX socket.

### `postgres`

Tests a standard Etherpad installation with the Postgres database.

### `valkey`

Tests a standard Etherpad installation with the Valkey data-store.

## Running

By default it is configured to run the scenarios on Ubuntu 26.04.

```bash
molecule test --scenario-name default
```

You can utilize other distributions by setting one to the `MOLECULE_DISTRO` environment variable:

```bash
# Ubuntu 24.04
MOLECULE_DISTRO=ubuntu2404 molecule test --scenario-name default

# Debian 13
MOLECULE_DISTRO=debian13 molecule test --scenario-name default

# Debian 12
MOLECULE_DISTRO=debian12 molecule test --scenario-name default
```
