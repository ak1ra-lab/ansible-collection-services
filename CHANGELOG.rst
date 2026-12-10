============================================
ak1ra\_lab.services Collection Release Notes
============================================

.. contents:: Topics

v0.1.0
======

Release Summary
---------------

Initial Galaxy release of the ``ak1ra_lab.services`` collection for
self-hosted application services on Debian-family hosts. It ships the
``syncplay_server`` role with systemd ``LoadCredential=`` TLS support,
runtime latest-release resolution, an optional standalone renewal deploy
hook, and full Molecule coverage.

The collection requires ``ansible-core >= 2.19.0`` and
``ak1ra_lab.general >= 0.6.0``.

Major Changes
-------------

- Add the ``syncplay_server`` role to deploy a hardened Syncplay server in an isolated Python virtual environment via ``ak1ra_lab.general.pyproject_install`` with systemd ``LoadCredential=`` TLS support and an optional standalone certificate renewal deploy hook.

Minor Changes
-------------

- syncplay_server - install only ``twisted[tls]`` as a server dependency; ``certifi`` and ``pem`` are imported by the Syncplay client alone.
- syncplay_server - resolve the latest stable GitHub release at run time when ``syncplay_server_version`` is empty, and add ``syncplay_server_repo`` for the release metadata query, which authenticates with the controller's ``GITHUB_TOKEN`` environment variable when present. Setting ``syncplay_server_archive_url`` skips the query entirely.
