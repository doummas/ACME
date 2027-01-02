# ACME Corporation — Company Overview

## 1. Purpose and status

This document is the source of truth for ACME's fictional business purpose, department structure, planned employee count, services, headquarters, and high-level operating model. Other project documents must use the same organizational baseline.

ACME is a simulated educational company, not a real service provider. All identities, client organizations, business records, engagements, and evidence used in the lab must be synthetic.

## 2. Company profile

| Property | Definition |
|---|---|
| Company name | ACME Corporation |
| Industry | Cybersecurity services |
| Planned workforce | 50 employees |
| Departments | Management, IT & Infrastructure, HR, Finance, Red Team, Blue Team / SOC |
| Headquarters | One simulated office in New York, USA |
| Building | Three floors |
| Services represented | Penetration testing, vulnerability assessment, red-team engagements, security monitoring, incident response, detection engineering, and security consulting |
| Environment | Local virtualized educational enterprise lab |
| Data | Synthetic data only |

## 3. Organizational structure and headcount

| Department | Employees | Core responsibility |
|---|---:|---|
| Management | 4 | Direction, business operations, approvals, and client-engagement oversight |
| IT & Infrastructure | 9 | Network, systems, databases, infrastructure, and technical support |
| HR | 5 | Employee records and employee lifecycle administration |
| Finance | 4 | Budgets, invoices, expenses, and accounting |
| Red Team | 12 | Authorized penetration testing, vulnerability research, and adversary simulation |
| Blue Team / SOC | 16 | Security monitoring, detection, investigation, incident response, and defensive improvement |
| **Total** | **50** | |

Client relationships, proposals, engagement coordination, written authorization records, schedules, and deliverable oversight are managed by Management. Finance is responsible for financial records and payment workflows.

## 4. Designated roles included in the 50-person plan

These roles are included in the department totals above; they do not increase the planned workforce beyond 50.

| Role | Department | Responsibility |
|---|---|---|
| Director | Management | Leads the company and approves designated business and engagement decisions |
| Network Administrator | IT & Infrastructure | Maintains network devices, addressing, routing, switching, firewall policy, DNS, and DHCP |
| Database Administrator | IT & Infrastructure | Operates database platforms, permissions, backups, recovery, and performance |
| HR Manager | HR | Oversees employee records and HR workflows |
| Finance Manager | Finance | Oversees financial operations, approvals, and reporting |
| Red Team Lead | Red Team | Plans approved assessments, assigns work, and reviews findings |
| Senior Security Consultant | Red Team | Leads assigned assessments and reviews technical findings and deliverables |
| Blue Team Lead | Blue Team / SOC | Oversees monitoring, detection, incident handling, and defensive priorities |

## 5. Department responsibilities

### Management — 4 employees
- Set company priorities and oversee operations.
- Maintain synthetic client organization and contact records.
- Coordinate proposals, assessment schedules, deliverables, and client communications.
- Approve written authorization, Rules of Engagement, target scope, test windows, and resource allocation.
- Review operational and engagement summaries without automatically receiving unrestricted technical evidence or administrator privileges.

### IT & Infrastructure — 9 employees
- Operate networks, switches, routers, firewalls, DNS, DHCP, servers, and endpoints.
- Administer Windows Server, Active Directory, file services, and infrastructure accounts.
- Provide helpdesk and endpoint support.
- Operate database platforms and backup/recovery services.
- Maintain asset inventory, configuration records, and change history.
- Keep technical administration separate from business-data ownership where practical.

### HR — 5 employees
- Maintain synthetic employee records and department assignments.
- Handle recruitment, onboarding, offboarding, and leave workflows.
- Control access to restricted personnel information.
- Coordinate account lifecycle requests with IT.

### Finance — 4 employees
- Maintain budgets, invoices, expenses, and accounting records.
- Process financial workflows and approvals according to role.
- Produce approved financial reports.
- Restrict financial records to authorized Finance roles and specifically approved Management roles.

### Red Team — 12 employees
- Conduct security assessments only with written authorization and a defined scope.
- Assess web applications, APIs, networks, and Active Directory in approved environments.
- Conduct controlled adversary simulations and vulnerability research.
- Record methods, evidence, impact, and remediation guidance.
- Use the isolated Floor 3 Research Lab for controlled testing.
- Protect assessment evidence in the restricted Evidence Store.

### Blue Team / SOC — 16 employees
- Monitor endpoint, identity, network, and application telemetry.
- Triage alerts and investigate suspected incidents.
- Coordinate containment and recovery with IT.
- Maintain detection logic, incident records, and remediation tracking.
- Improve security monitoring and defensive controls.

## 6. Headquarters and floor allocation

| Floor | Name | Departments and spaces | Employees |
|---|---|---|---:|
| Floor 1 | Administration | Management, HR, Finance, reception, meeting room, employee common area | 13 |
| Floor 2 | IT & Blue Team Operations | IT & Infrastructure, Blue Team / SOC, server room, network room | 25 |
| Floor 3 | Red Team & Research | Red Team office, isolated Research Lab, briefing room, restricted Evidence Store | 12 |
| **Total** | **Three floors** | **Six departments** | **50** |

Refer to [`Physical-Office-Layout.md`](Physical-Office-Layout.md) for the room-level design and review of the supplied floor-plan images.

## 7. Services represented in the lab

- Web application and API security assessment.
- Internal network and Active Directory assessment.
- Vulnerability assessment and remediation validation.
- Authorized red-team and adversary-emulation exercises.
- Security monitoring and incident response.
- Detection engineering and security consulting.

## 8. Required enterprise capabilities

- Segmented enterprise networking and controlled external access.
- Windows Server, Active Directory, DNS, DHCP, file services, and endpoint management.
- Employee and administrative web applications.
- Database services with separate application identities.
- Security telemetry, centralized logging, alerting, and incident workflows.
- Isolated research infrastructure and restricted evidence handling.
- Documented backup, restoration, and change-management processes.

## 9. Design principles

1. Least privilege and separation of duties.
2. Physical security and logical network segmentation are separate controls.
3. Sensitive employee, financial, client, engagement, and incident information requires explicit authorization.
4. Administrative activities must use controlled privileged accounts and be logged.
5. Vulnerable research systems remain isolated from the normal enterprise environment by default.
6. Evidence must be access-controlled and have documented custody.
7. Use synthetic information throughout the public educational repository.

## 10. Open decisions

- Final room dimensions, building services, and furniture details.
- Exact employee names and per-role assignments (use synthetic identities only).
- Final device models, server sizing, VLAN IDs, IP ranges, and routing design.
- Final identity-integration method for internal applications.
- Floor 3 visual floor-plan background.
