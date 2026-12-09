.. _ansible_collections.ak1ra_lab.services.docsite.contributing:

Contributing
============

Development setup, the tox-ansible matrix, and the Molecule workflow are
documented in the repository's `CONTRIBUTING.md
<https://github.com/ak1ra-lab/ansible-collection-services/blob/master/CONTRIBUTING.md>`_.

Common commands
---------------

.. code-block:: shell

   uv sync --group dev
   just fmt            # ruff check --fix + ruff format
   just lint           # read-only ruff check + format check
   just typecheck      # mypy
   just unit-test      # tox-ansible unit environment
   just ansible-lint
   just changelog-lint # antsibull-changelog fragment lint
   just docs-lint      # antsibull-docs lint-collection-docs
   just docs-build     # regenerate reference pages and build Sphinx
