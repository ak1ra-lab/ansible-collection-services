.. _ansible_collections.ak1ra_lab.services.docsite.getting-started:

Getting started
===============

Install the collection
----------------------

Create a ``requirements.yml`` in the consuming repository:

.. code-block:: yaml

   ---
   collections:
     - name: ak1ra_lab.services
       version: ">=0.1.0"

Install into the project-local collections path:

.. code-block:: shell

   ansible-galaxy collection install -r requirements.yml -p ./.ansible/collections

Galaxy resolves ``ak1ra_lab.general >= 0.5.0`` from ``galaxy.yml``
automatically.

For local development, ``just collections-install-local`` installs this
checkout, its Galaxy dependencies, and the shared test-only collections into
``.ansible/collections`` for lint, mypy, and docs. It overlays the sibling
``ak1ra_lab.general`` checkout when it exists; set ``GENERAL_COLLECTION`` to
use another path.

Requirements
------------

- Controller: ``ansible-core >= 2.19.0``; tested with 2.19, 2.20, and 2.21
  plus the weekly ``devel``/``milestone`` builds.
- Controller Python ``>= 3.11``; tested with 3.11, 3.12, and 3.13.
- Managed nodes: systemd-based Debian 12 (target Python 3.11) and Debian 13
  (target Python 3.13).
- Collections: ``ak1ra_lab.general >= 0.5.0``.

Next steps
----------

- :doc:`architecture` for how service roles compose.
- :doc:`playbooks` for the operational playbooks in
  ``ansible-playbooks-services``.
- :doc:`collection_index` for the generated role reference.
