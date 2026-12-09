# AGENTS.md

## Project type

This repository is the `ak1ra_lab.services` Ansible collection: a library of
reusable roles for self-hosted application services, not a consumer or a
playbook project. Operational playbooks and inventories live in the separate
`ansible-playbooks-services` repository; this collection ships no runnable
playbooks or scripts.

## Skills

Actively use the `developing-ansible` skill for Ansible work; load it before
writing or reviewing playbooks, roles, plugins, inventory, Molecule, or
collection metadata.

Prefer a user-level installation of the skill. Agents that do not have it
installed may bootstrap from
`https://raw.githubusercontent.com/ak1ra-komj/agents-skills/refs/heads/master/skills/developing-ansible/SKILL.md`;
the URL is a fallback, not the normal workflow.

## Layout

- Service roles live under `roles/`.
- Roles may depend on `ak1ra_lab.general` helpers such as `pyproject_install`,
  `go_build`, and `github_releases_info`; references to that collection are
  intentional.
- `services` does not depend on `ak1ra_lab.certificate`; TLS material is an
  input, and certificate issuance belongs to the playbook project.
- Molecule scenarios are flat under `extensions/molecule/`; docs source is
  `docs/docsite/`.
- Role variables use the `<role>_*` prefix. Do not add a `kinds:` mapping to
  `.ansible-lint`, because remapping role defaults disables
  `var-naming[no-role-prefix]`.
- Role metadata uses `license: GPL-3.0-or-later` and
  `min_ansible_version: "2.19"`.

## YAML and documentation

Use `.yml` for Ansible and repository YAML files. Unavoidable exceptions:

- `galaxy.yml` already uses `.yml`.
- `changelogs/config.yaml` is hardcoded by antsibull-changelog.
- `.pre-commit-config.yaml` stays `.yaml` because pre-commit 4.7 discovers only
  that name.
- Target-host, upstream, or tool-discovered filenames keep their existing names.

`roles/<role>/meta/argument_specs.yml` is the canonical role variable
reference. Generated role docs come from argument specs; role READMEs are
concise narrative (purpose, requirements, artifacts, examples, teardown) and
must not duplicate variable tables. Never edit generated `*_role.rst` pages by
hand.

## Tooling and validation

- Use **uv** and **just**; never `pip` or `poetry`. `just sync` installs the
  `dev` group.
- Python: **ruff** and **mypy** via `just fmt` (fix), `just lint` (check), and
  `just typecheck`. `ansible-test sanity` remains the authoritative gate.
- Ansible: `just ansible-lint` (production profile) and **tox-ansible**
  (`just tox <env>`, `just unit-test`).
- Molecule: `just molecule-test`, `just molecule-test-one <scenario>`, or
  `just molecule-syntax`.
- Docs and changelog: `just docs-lint`, `just docs-build`, and
  `just changelog-lint`, using antsibull-docs/antsibull-changelog.
  `CHANGELOG.rst` is generated and must not be edited by hand.
- Runtime collection dependencies belong in `galaxy.yml`; installing the
  working tree (`.`) resolves them. The root `requirements.yml` is only the
  ansible-builder execution-environment list, and `tests/requirements.yml`
  holds only the test-only collections.
- `just collections-install` installs the released collection from Galaxy for
  a consumer-style check. `just collections-install-local` installs the
  working tree and `tests/requirements.yml`, then overlays a sibling
  `../ansible-collection-general` checkout when it exists; mypy and the docs
  recipes depend on it.
- Local lint and Molecule use the working tree too: ansible-compat installs it
  and its `galaxy.yml` dependencies, and Molecule's dependency action installs
  `tests/requirements.yml`. Tox-ansible/ADE and CI resolve the published
  general from Galaxy.

## Workflow and safety

- Run `just all` plus the relevant Molecule scenarios before commit.
- Preserve public behavior unless the task explicitly changes it; keep changes
  consistent with the existing layout and naming.
- Do not add unpublished-dependency workarounds to CI, tests, docs, or release.
- Do not edit installed copies under `.ansible/`, `.tox/`, or `.venv/`.
- Release: confirm Galaxy has the minimum `ak1ra_lab.general` in `galaxy.yml`.
  Match the release tag and changelog to `galaxy.yml`. Follow the build and
  protected publishing workflow in `CONTRIBUTING.md`.
