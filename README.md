<!--
SPDX-FileCopyrightText: 2023 MASH project contributors

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Piped Ansible role

This is an [Ansible](https://www.ansible.com/) role which installs [Piped](https://github.com/TeamPiped/Piped) to run as [Docker](https://www.docker.com/) containers wrapped in systemd services.

Piped is a privacy-friendly alternative YouTube frontend which is efficient by design.

This role *implicitly* depends on:

- [`com.devture.ansible.role.playbook_help`](https://github.com/devture/com.devture.ansible.role.playbook_help)
- [`com.devture.ansible.role.systemd_docker_base`](https://github.com/devture/com.devture.ansible.role.systemd_docker_base)

Check [defaults/main.yml](defaults/main.yml) for the full list of supported options.

💡 See this [document](docs/configuring-piped.md) for details about setting up the service with this role.