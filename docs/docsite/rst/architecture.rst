.. _ansible_collections.ak1ra_lab.services.docsite.architecture:

Architecture
============

``ak1ra_lab.services`` owns reusable self-hosted application-service roles.
Each role manages its own runtime installation, hardened systemd unit,
configuration files, and optional renewal hooks.

Certificate issuance stays outside this collection: consumer playbooks obtain
TLS certificates (for example via ``ak1ra_lab.certificate.certbot``) and pass
the certificate paths into the service role.

The role argument specs in ``roles/<role>/meta/argument_specs.yml`` are the
canonical variable reference, and :doc:`collection_index` renders them as the
generated role reference.

Roles
-----

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Role
     - Responsibility
   * - ``syncplay_server``
     - Deploy a hardened Syncplay server in a dedicated Python virtual
       environment using ``ak1ra_lab.general.pyproject_install``, systemd
       ``DynamicUser=true`` and ``LoadCredential=``, and an optional standalone
       renewal deploy hook.
