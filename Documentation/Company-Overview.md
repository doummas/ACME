# ACME Corporation — Company Overview

## 1. Purpose

This document is the source of truth for ACME's fictional business purpose, departments, planned headcount, services, and high-level IT requirements. Other project documents should follow this organization model.

## 2. Company profile

ACME Corporation is a fictional **cybersecurity services company**. It provides authorized security services to clients and operates its own internal enterprise IT environment.

The lab simulates the systems needed to run a 50-person cybersecurity company. It will be built progressively as a practical learning environment for networking, system administration, web development, identity management, security operations, and security assessment.

| Property | Definition |
|---|---|
| Company name | ACME Corporation |
| Industry | Cybersecurity services |
| Planned employees | 50 |
| Departments | Management, IT & Infrastructure, HR, Finance, Red Team, Blue Team / SOC |
| Services | Penetration testing, vulnerability assessment, red-team engagements, security monitoring, incident response, detection engineering, and security consulting |
| Environment | Local virtualized educational enterprise lab |
| Business data | Synthetic data only |

ACME is a simulated company. It does not represent an operating service provider or real client engagements.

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

Client relationships, proposals, engagement coordination, and authorization records are managed by Management. Finance maintains billing and financial records.

## 4. Key roles included in the 50-person plan

The initial department estimates accounted for 42 employees. The following eight key roles are included in the final departmental totals; they are not additional to the 50-person total.

| Role | Department | Main responsibility |
|---|---|---|
| Director | Management | Leads the company and approves designated business decisions |
| Network Administrator | IT & Infrastructure | Manages network devices, addressing, routing, switching, and network services |
| Database Administrator | IT & Infrastructure | Operates database platforms, permissions, backups, recovery, and performance |
| HR Manager | HR | Oversees HR operations and employee-record workflows |
| Finance Manager | Finance | Oversees financial operations, budgets, and approvals |
| Red Team Lead | Red Team | Plans and supervises authorized security assessments |
| Senior Security Consultant | Red Team | Leads assigned assessments and reviews technical findings and deliverables |
| Blue Team Lead | Blue Team / SOC | Oversees monitoring, detection, investigations, and incident response |

Other roles and individual employee names will be defined only when the lab needs representative accounts. Use synthetic identities.

## 5. Department responsibilities

### Management
- Set company priorities and approve business decisions.
- Review company-level performance and operational reports.
- Oversee client relationships and security engagements.
- Approve engagement authorization, scope, schedule, and resource allocation.
- Coordinate proposals and client communication through the Client & Engagement Management application.

### IT & Infrastructure
- Operate networks, servers, endpoints, and internal services.
- Administer DNS, DHCP, routing, switching, and firewall configurations.
- Maintain Windows Server and Active Directory.
- Provide technical support through the helpdesk.
- Maintain database platforms and backup/recovery processes.
- Separate technical platform administration from access to business-record contents.

### HR
- Maintain employee records and department information.
- Handle recruitment, onboarding, offboarding, and leave workflows.
- Restrict sensitive personnel information to authorized HR roles.

### Finance
- Maintain budgets, expense records, invoices, and financial reports.
- Process approved financial workflows.
- Protect financial information from unrelated technical and operational roles.

### Red Team
- Conduct penetration tests and vulnerability assessments only under written authorization.
- Perform controlled adversary simulations within approved scope and time windows.
- Record evidence, validate impact, and prepare technical findings.
- Keep client data and assessment evidence restricted to assigned engagement personnel.

### Blue Team / SOC
- Monitor endpoint, identity, network, and application security events.
- Triage alerts and investigate suspected incidents.
- Coordinate incident response and remediation.
- Improve logging, detection coverage, and defensive controls.

## 6. Cybersecurity services represented in the simulation

ACME's simulated business activities include:

- Web application and API security assessments.
- Internal network and Active Directory assessments.
- Vulnerability assessment and remediation validation.
- Authorized red-team and adversary-emulation exercises.
- Security monitoring and incident response.
- Detection engineering and security consulting.

Client administration, engagement planning, authorization records, schedules, deliverables, and follow-up are coordinated by Management. Finance handles approved billing information.

## 7. Required enterprise capabilities

- Network connectivity, segmentation, routing, and firewalling.
- Identity, authentication, authorization, and account lifecycle management.
- Employee and business applications.
- Database and file services.
- IT service requests and asset inventory.
- Security telemetry, incident workflows, and audit records.
- Backup, recovery, documentation, and controlled security testing.

## 8. Design principles

1. **Least privilege:** give users only the access needed for their responsibilities.
2. **Separation of duties:** separate approval, administration, security testing, and business-data ownership where practical.
3. **Segmentation:** define boundaries between user, server, management, monitoring, DMZ, and research environments.
4. **Accountability:** log privileged and security-sensitive actions.
5. **Privacy:** use synthetic records and restrict HR, Finance, client, and security data.
6. **Resilience:** document backup, restoration, and recovery procedures.
7. **Safe research:** keep intentionally vulnerable copies isolated and test them only within documented authorization.

## 9. Status

This is the planned company model. It becomes an implemented environment only as the network, systems, applications, and controls are built and tested.
