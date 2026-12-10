# ak1ra_lab.services

[![CI](https://img.shields.io/github/actions/workflow/status/ak1ra-lab/ansible-collection-services/.github%2Fworkflows%2Fci.yml?branch=master)](https://github.com/ak1ra-lab/ansible-collection-services/actions/workflows/ci.yml)
[![Ansible Galaxy](https://img.shields.io/badge/galaxy-ak1ra__lab.services-1f6feb)](https://galaxy.ansible.com/ui/repo/published/ak1ra_lab/services/)
[![Docs](https://img.shields.io/badge/docs-online-0a7ea4)](https://ak1ra-lab.github.io/ansible-collection-services/)

Shared Ansible roles for self-hosted application services, published as the
`ak1ra_lab.services` collection.

Documentation: <https://ak1ra-lab.github.io/ansible-collection-services/>
Release notes: [CHANGELOG.rst](CHANGELOG.rst)

This collection focuses on reusable application-service roles (hardened systemd
units, isolated runtimes, service configuration, and optional TLS hook
integration). Certificate issuance stays out of scope: TLS material is supplied
as an input by the consumer playbook (for example via `ak1ra_lab.certificate`).

## Roles

| Role | Description |
| --- | --- |
| [`syncplay_server`](roles/syncplay_server/README.md) | Deploy a hardened Syncplay server in a Python virtual environment with systemd `LoadCredential=` TLS support and an optional standalone renewal hook. |

The role argument specs (`roles/<role>/meta/argument_specs.yml`) are the
canonical variable reference and are rendered in the generated role reference.
Role READMEs keep purpose, requirements, deployed artifacts, examples, and
teardown notes.

## Requirements

- Controller: `ansible-core >= 2.19.0`; tested with ansible-core 2.19, 2.20,
  and 2.21 (plus the weekly `devel`/`milestone` builds).
- Controller Python: `>= 3.11`; tested with Python 3.11, 3.12, and 3.13.
  ansible-core 2.20 and 2.21 additionally support Python 3.12-3.14.
- Managed nodes: systemd-based Debian 12 (target Python 3.11) and Debian 13
  (target Python 3.13). The roles use the managed node's `/usr/bin/python3`.
- Collections: `ak1ra_lab.general >= 0.6.0` (resolved from [`galaxy.yml`](galaxy.yml)).

## Install

Install the released collection from Ansible Galaxy:

```shell
ansible-galaxy collection install ak1ra_lab.services
```

Or pin a minimum version in a consumer `requirements.yml`:

```yaml
---
collections:
  - name: ak1ra_lab.services
    version: ">=0.1.0"
```

```shell
ansible-galaxy collection install -r requirements.yml
```

Galaxy resolves `ak1ra_lab.general` automatically from `galaxy.yml`.

## Versioning and deprecation

The collection follows semantic versioning once it reaches `1.0.0`. Before
`1.0.0`, a minor release may contain a documented breaking change; patch
releases are limited to compatible fixes.

- Breaking changes are listed under **Breaking Changes / Porting Guide** in
  `CHANGELOG.rst`.
- The `galaxy.yml` version, the Git tag (`vX.Y.Z`), and the changelog release
  must match for every release.

## Playbooks

This collection ships roles only. Operational playbooks, inventories, and site
composition live in the separate
[`ansible-playbooks-services`](https://github.com/ak1ra-lab/ansible-playbooks-services)
repository.

## Development

```shell
just sync
just all
just molecule-test
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full development, Molecule, and
release workflow.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
