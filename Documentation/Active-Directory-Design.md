# ACME Corporation — Active Directory Design

## 1. Purpose and status

This document defines the planned identity and directory design for the future ACME Windows lab. It is a design proposal, not a deployed Active Directory configuration. Implement it after the networking and Windows Server learning milestones are complete.

## 2. Domain and naming

Proposed internal lab domain: `corp.acme.test`.

The `.test` namespace is intended for private lab use. It is not a public production domain. The final naming choice must be reviewed before deployment and documented consistently in DNS and application configuration.

## 3. Domain services

The lab is expected to use:
- Active Directory Domain Services.
- DNS integrated with the lab domain where appropriate.
- Group Policy for workstation and server baselines.
- Domain-joined Windows clients.
- Security groups for resource and application access.

A single domain controller may be sufficient for the initial educational lab. A second controller can be introduced later to study redundancy and replication; high availability is not assumed in the first build.

## 4. Proposed Organizational Unit structure

```text
corp.acme.test
└── ACME
    ├── Users
    │   ├── Management
    │   ├── IT
    │   ├── HR
    │   ├── Finance
    │   ├── Red-Team
    │   └── Blue-Team
    ├── Workstations
    │   ├── Management
    │   ├── HR
    │   ├── Finance
    │   ├── IT
    │   ├── Red-Team
    │   └── Blue-Team
    ├── Servers
    │   ├── Infrastructure
    │   ├── Applications
    │   ├── Database
    │   └── Security-Monitoring
    ├── Groups
    └── Service-Accounts
```

This is a starting structure. Create OUs to support delegated administration and Group Policy scope, not merely to mirror every organizational label.

## 5. Account model

- Use one unique synthetic account for each simulated employee when the lab is built.
- Keep ordinary user accounts separate from privileged administrative accounts.
- Use dedicated accounts for approved administrative tasks.
- Disable accounts promptly during offboarding.
- Review group membership after a user changes role or department.
- Avoid shared administrator accounts.
- Document a naming convention before account creation.
- Do not publish real personal details or credentials.

## 6. Security group strategy

Illustrative groups:
- `GG-Management-Staff`
- `GG-IT-Staff`
- `GG-Network-Admins`
- `GG-Database-Admins`
- `GG-HR-Staff`
- `GG-Finance-Staff`
- `GG-RedTeam-Members`
- `GG-RedTeam-Leads`
- `GG-BlueTeam-Analysts`
- `GG-BlueTeam-Leads`
- `GG-Evidence-Custodians`
- `GG-ResearchLab-Operators`

Confirm the final naming convention and group nesting strategy before implementation. Use least privilege and avoid placing regular users in broad privileged groups.

## 7. Group Policy planning

Plan separate policy scopes for:
- Standard employee workstations.
- Management workstations.
- IT administration workstations.
- HR and Finance workstations.
- Red Team office workstations.
- Red Team Research Lab systems (where domain joining is appropriate).
- Blue Team analyst workstations.
- Member servers.
- Domain controllers.

Policies may address password and lockout settings, local administrator membership, firewall configuration, update settings, removable media, event logging, and other baselines. Test policies with a small number of lab machines before broad application.

## 8. Service accounts

- Use a distinct service identity for each application or service where practical.
- Grant only required permissions.
- Do not use Domain Admin credentials for application services.
- Keep secrets out of Git and source code.
- Document owner, purpose, permissions, and rotation/recovery process for every service identity.

## 9. Administrative separation and audit

- Restrict domain administration to designated IT personnel.
- Separate network administration from domain administration where practical.
- Keep DBA duties separate from business-record approval.
- Keep Red Team research identities separate from normal employee identities where justified.
- Do not domain-join intentionally vulnerable targets to the production-style domain unless a specific exercise requires it and the isolation design has been reviewed.
- Log account creation, disabling, group changes, privileged logons, and Group Policy changes.
- Review privileged access periodically.
