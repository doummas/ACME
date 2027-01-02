# ACME Corporation — Active Directory Design

## 1. Purpose and status

This document defines the planned identity and directory design for the future ACME Windows lab. It is a design proposal, not a deployed Active Directory configuration. Implement it only after the networking and Windows Server learning milestones are complete.

## 2. Domain and naming

Proposed internal lab domain: `corp.acme.test`.

The `.test` namespace is intended for private lab use. It is not a public production domain. Review the naming choice before deployment and document it consistently in DNS and application configuration.

## 3. Domain services

The lab is expected to use:
- Active Directory Domain Services.
- DNS integrated with the lab domain where appropriate.
- Group Policy for workstation and server baselines.
- Domain-joined Windows clients.
- Security groups for resource and application access.

A single domain controller may be sufficient for the initial educational lab. A second controller can be introduced later to study redundancy and replication; high availability is not assumed in the first build.

## 4. Organizational Unit structure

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
    │   ├── Administration
    │   ├── IT
    │   ├── HR
    │   ├── Finance
    │   ├── Red-Team-Office
    │   ├── Red-Team-Research-Lab
    │   └── Blue-Team-SOC
    ├── Servers
    │   ├── Infrastructure
    │   ├── Applications
    │   ├── Database
    │   ├── Security-Monitoring
    │   └── Evidence-Services
    ├── Groups
    └── Service-Accounts
```

This is a starting structure. Create OUs to support delegated administration and Group Policy scope, not merely to mirror every room or physical floor. A workstation's floor location does not by itself determine its security permissions.

## 5. Account model

- Use a unique account for each simulated employee.
- Use synthetic names and data only.
- Keep ordinary user accounts separate from privileged administrative accounts.
- Use dedicated accounts for approved administrative tasks.
- Disable accounts promptly during offboarding.
- Review group membership when a user changes department or role.
- Avoid shared administrator accounts.
- Document a simple account naming convention before creating users.
- Do not place real personal details in the public repository.

## 6. Security group strategy

Create groups based on job function and resource access. Examples:
- `GG-HR-Staff`
- `GG-Finance-Staff`
- `GG-IT-Helpdesk`
- `GG-Network-Admins`
- `GG-Database-Admins`
- `GG-RedTeam-Members`
- `GG-RedTeam-ResearchLab`
- `GG-Evidence-Custodians`
- `GG-BlueTeam-Analysts`
- `GG-BlueTeam-Leads`

Confirm the final naming convention and group nesting strategy before implementation. Use least privilege and avoid placing regular users in broad privileged groups.

## 7. Group Policy planning

Plan separate policy scopes for:
- Standard employee workstations.
- IT administration workstations.
- HR and Finance workstations.
- Red Team office workstations.
- Red Team Research Lab workstations.
- Blue Team analyst workstations.
- Member servers.
- Domain controllers.

Policies may address password and lockout settings, local administrator membership, firewall configuration, update settings, removable media, event logging, and other baselines. Test policies with a small number of lab machines before broad application.

## 8. Service accounts

- Use a distinct service identity for each application or service where practical.
- Grant only required permissions.
- Do not use Domain Admin credentials for application services.
- Keep secrets out of Git and source code.
- Document the owner, purpose, permissions, and rotation/recovery process for each service identity.

## 9. Administrative separation and audit

- Restrict domain administration to designated IT personnel.
- Separate network administration from domain administration where practical.
- Keep DBA duties separate from business-record approval.
- Log account creation, disabling, group changes, privileged logons, and Group Policy changes.
- Review privileged access periodically.
- Access to evidence services must be granted through explicit groups and engagement assignments; general domain membership is insufficient.

## 10. Validation checklist

- [ ] Domain controller is installed and documented.
- [ ] DNS resolution works for the lab domain.
- [ ] Test workstation joins the domain.
- [ ] User accounts and groups follow the documented model.
- [ ] Group Policy applies to intended test systems.
- [ ] Standard users cannot perform unauthorized administration.
- [ ] Red Team Research Lab workstations receive the intended restricted policy.
- [ ] Evidence services are accessible only to approved roles.
- [ ] File and application permissions are tested with representative accounts.
- [ ] Relevant security events are collected.
- [ ] Backup and recovery procedures are tested.

## 11. Open decisions

Final server version, VM sizing, controller count, exact OU structure, naming standard, group nesting, GPO settings, and domain implementation steps remain open until the lab design and hardware capacity are confirmed.
