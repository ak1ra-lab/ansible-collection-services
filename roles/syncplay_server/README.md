# syncplay_server

> Role documentation generated from [`meta/argument_specs.yml`](meta/argument_specs.yml)
> is the canonical variable reference. This README covers purpose, deployed
> artifacts, and operational notes.

Deploy a hardened [Syncplay](https://syncplay.pl/) server in a dedicated Python
virtual environment on Debian 12 or Debian 13, managed by systemd.

The role installs Syncplay from an upstream release archive URL through
`ak1ra_lab.general.pyproject_install` with `--no-deps` and server-only Python
dependencies (`twisted[tls]`) so GUI/Qt dependencies are never installed.

By default the archive URL is built from the latest stable GitHub release,
resolved at run time from `https://api.github.com/repos/<repo>/releases/latest`,
which excludes drafts and prereleases such as `v1.7.4-Beta1`. Pin
`syncplay_server_version` to freeze a release, or set
`syncplay_server_archive_url` to install from a mirror, a `file://` archive or a
`#sha256=`-pinned URL, in which case no GitHub API query runs. Export
`GITHUB_TOKEN` on the controller to raise the API rate limit.

Certificate issuance stays outside this role: supply existing TLS paths (for
example from `ak1ra_lab.certificate.certbot`) and optionally enable the
standalone renewal deploy hook.

## Example Playbook

```yaml
- name: Deploy Syncplay server with externally managed TLS certificates
  hosts: syncplay_servers
  become: true
  roles:
    - role: ak1ra_lab.services.syncplay_server
      vars:
        syncplay_server_password: "{{ vault_syncplay_server_password }}"
        syncplay_server_isolate_rooms: true
        syncplay_server_stats_enabled: true
        syncplay_server_tls_enabled: true
        syncplay_server_tls_dir: /etc/letsencrypt/live/syncplay.example.com
        syncplay_server_tls_renewal_hook_enabled: true
```

To remove the service, unit file, secret environment file, role-managed renewal
hook, and virtual environment:

```yaml
- name: Remove Syncplay server
  hosts: syncplay_servers
  become: true
  roles:
    - role: ak1ra_lab.services.syncplay_server
      vars:
        syncplay_server_state: absent
```

## Requirements

- Managed nodes: systemd-based Debian 12 or Debian 13.
- Collection dependency: `ak1ra_lab.general` with `pyproject_install` URL
  source support (`pyproject_install_source: url`).
- Managed nodes need outbound access to github.com, plus api.github.com unless
  `syncplay_server_version` or `syncplay_server_archive_url` is set.
- When `syncplay_server_tls_enabled` is `true`, `cert.pem`, `privkey.pem`, and
  `chain.pem` must already exist at the configured paths before starting the
  service.

## Deployed Artifacts

- Virtual environment: `syncplay_server_venv_dir` (default
  `/opt/syncplay-server/venv`), kept outside `/var/lib/syncplay-server` so
  systemd `StateDirectory=` stays isolated.
- Systemd unit: `/etc/systemd/system/<syncplay_server_service_name>.service`,
  hardened with `DynamicUser=true`, `PrivateUsers=true`, and
  `LoadCredential=` for TLS files.
- Secret environment file: `/etc/default/<syncplay_server_service_name>-secrets`
  (`0600`, `root:root`), created only when a password or salt is configured.
- Optional renewal deploy hook: `syncplay_server_tls_renewal_hook_path`
  (`0755`), restarting the service when active on matching `RENEWED_LINEAGE`
  events so systemd reloads `LoadCredential=`.

## Variables

The canonical variable reference is generated from `meta/argument_specs.yml` in
the collection documentation.

## Notes

- Because TLS files are passed via `LoadCredential=`, `syncplay-server` reads
  them from read-only memory (`${CREDENTIALS_DIRECTORY}`) under
  `DynamicUser=true` without requiring `libnss-systemd` or copying keys into
  `/run`. Missing certificate files fail service startup instead of silently
  falling back to plaintext.
- `twisted[tls]` is the only runtime dependency the server needs: `certifi` and
  `pem` are imported by `syncplay/client.py` alone, and `zope.interface`
  arrives with Twisted. Because Syncplay itself is installed with `--no-deps`,
  a future upstream release that adds a server-side dependency needs
  `syncplay_server_python_dependencies` updated — worth keeping in mind when
  tracking the latest release.
- `syncplay_server_state: absent` removes the unit, secret file, role-managed
  renewal hook, and virtual environment. It intentionally preserves persistent
  databases under `/var/lib/<service>`.
