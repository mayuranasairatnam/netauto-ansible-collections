# Installation and updates

[Back to README](../README.md)

## Requirements

Use Git and an isolated Python environment. All five pinned releases were installed together with Python 3.13 and Ansible Core 2.21. Check the [runtime requirements](compatibility.md) before installing. Git must be able to read each source repository. Use a credential helper for private access.

## Install the collections

Run these commands from the catalog directory. Install Requests in the Python environment used to execute the cloud and portal modules.

```sh
python3 -m pip install 'requests>=2.31,<3'
ansible-galaxy collection install -r requirements.yml
```

## Updates

Each entry in the requirements file selects a specific Git release tag. A change on a product branch does not automatically change the catalog. Review the new releases before updating. If a collection is already installed with the same version, use a fresh environment or explicitly reinstall the selected releases with `ansible-galaxy collection install -r requirements.yml --force`.

## Authentication

For live tasks, follow the authentication guide in the relevant product repository. Keep credentials in Ansible Vault or a secure external store.
