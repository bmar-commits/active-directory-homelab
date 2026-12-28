# Active Directory & Windows Server Homelab

A hands-on IT support and systems administration lab replicating a small Windows domain. Built on KVM virtualization using Windows Server 2022 and Windows 11 Pro.

> Portfolio edition: domain names, user identities and IP addresses below are fictional or reserved for documentation. No production systems, credentials or private network details are included.

## Objectives and results

- Deployed AD Domain Services and DNS; promoted a Windows Server 2022 VM to a domain controller.
- Joined Windows 11 client VMs to the domain and organized computer accounts in custom OUs.
- Created test users and departmental security groups; configured group memberships.
- Configured SMB shares and group-based NTFS permissions, testing access from different user accounts.
- Implemented departmental mapped drives through Group Policy Preferences and investigated security filtering and item-level targeting.
- Diagnosed policy application and permission issues using `gpresult`, `gpupdate`, and fresh user logon sessions.
- Configured remote desktop access using group membership.

## Architecture

```mermaid
flowchart TD
    DC["DC01 · Windows Server 2022<br/>AD DS · DNS · SMB"]
    W1["WS-001 · Windows 11 Pro"]
    W2["WS-002 · Windows 11 Pro"]
    W1 -->|"Domain authentication · DNS · GPO · SMB"| DC
    W2 -->|"Domain authentication · DNS · GPO · SMB"| DC
```

| Component | Example identity |
|---|---|
| Domain / forest | corp.example |
| NetBIOS name | CORP |
| Domain controller | DC01 · 192.0.2.10 |
| Workstations | WS-001, WS-002 |
| Client DNS | 192.0.2.10 |

The documentation uses RFC 5737 example addresses; substitute appropriate local lab addresses when reproducing the setup.

## Directory design

```text
corp.example
├── Domain Controllers
├── Computers (default container)
├── Users (default container)
└── Company (OU)
    ├── Users
    ├── Computers
    ├── Groups
    ├── Servers
    └── Service Accounts
```

Departmental security groups include IT, Help Desk, HR, Accounting and Sales. OUs organize directory objects and policy scope; security groups control authorization.

## Documentation

- [Build and configuration](docs/build.md)
- [File shares and Group Policy](docs/access-and-policy.md)
- [Troubleshooting and next steps](docs/troubleshooting.md)

## Scope

This is a personal training environment, not a production deployment. The completed work is documented independently of planned extensions. Screenshots containing private lab identifiers are intentionally omitted.
