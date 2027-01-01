# Netauto Ansible Collections

Install five independently maintained Fortinet collections from one [requirements file](requirements.yml). Each product repository owns its source, tests, issues, license and releases.

## Automation scope

| Collection | Vendor | Use cases |
| --- | --- | --- |
| [netauto.forticloud](https://github.com/mayuranasairatnam/forticloud-ansible-collection) | Fortinet | Automate account management, product registration and license tracking in FortiCloud |
| [netauto.fortigate](https://github.com/mayuranasairatnam/fortigate-ansible-collection) | Fortinet | Automate everyday FortiGate administration with tools that complement Fortinet's official Ansible modules |
| [netauto.fortimanager](https://github.com/mayuranasairatnam/fortimanager-ansible-collection) | Fortinet | Discover FortiGates, HA members and FortiLink switches across ADOMs and VDOMs with the `netauto.fortimanager.inventory` plugin |
| [netauto.fortiportal](https://github.com/mayuranasairatnam/fortiportal-ansible-collection) | Fortinet | Automate customer onboarding and offboarding, assign devices to sites and monitor license usage in FortiPortal |
| [netauto.fortiztp](https://github.com/mayuranasairatnam/fortiztp-ansible-collection) | Fortinet | Automate zero-touch device provisioning with FortiZTP and manage FortiManager settings and deployment scripts |

## Installation

From the catalog directory, use a compatible control environment with Git and read access to all five repositories.

```sh
ansible-galaxy collection install -r requirements.yml
```

## Documentation

- [Installation and updates](docs/installation.md)
- [Compatibility and pinned releases](docs/compatibility.md)

## Contributing and license

See the [Contributing Guidelines](CONTRIBUTING.md) and [Code of Conduct](CODE_OF_CONDUCT.md).
Each linked collection retains its own license. Device and service subscriptions are separate.
