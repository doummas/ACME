# ACME Corporation — Company Overview

## 1. Purpose

This document defines the fictional organization that the ACME lab will simulate. It is the source of truth for the company's business purpose, departments, planned headcount, services, and high-level IT requirements.

## 2. Company profile

ACME Corporation is a fictional **cybersecurity services company**. It provides authorized security services to clients and operates its own internal enterprise IT environment.

| Property | Definition |
|---|---|
| Company name | ACME Corporation |
| Industry | Cybersecurity services |
| Planned employees | 50 |
| Departments | Management, IT & Infrastructure, HR, Finance, Red Team, Blue Team / SOC |
| Services | Penetration testing, vulnerability assessment, red-team engagements, blue-team operations, monitoring, incident response, security consulting |
| Headquarters | One simulated office in New York, USA |
| Building | Three floors |
| Environment | Local virtualized educational enterprise lab |
| Business data | Synthetic data only |

ACME is a simulated company; it does not represent an operating service provider or real client engagements.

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

### 3.1 Additional roles included in the 50-person plan

These eight roles are included in the department allocations above, not additional to the 50-person total.

| Role | Department | Main responsibility |
|---|---|---|
| Director | Management | Leads the company and approves designated business decisions |
| Network Administrator | IT | Manages network infrastructure and network services |
| Database Administrator | IT | Operates database platforms, backups, recovery, and database permissions |
| HR Manager | HR | Oversees HR operations and employee-record workflows |
| Finance Manager | Finance | Oversees financial operations and approvals |
| Red Team Lead | Red Team | Plans and supervises approved security assessments |
| Senior Security Consultant | Red Team | Leads complex assessments and reviews technical findings |
| Blue Team Lead | Blue Team | Oversees monitoring, detection, and incident response |

## 4. Headquarters and floor allocation

The simulated headquarters has three floors:

| Floor | Areas | Employees |
|---|---|---:|
| Floor 1 — Administration | Management, HR, Finance, reception, meeting room, employee common area | 13 |
| Floor 2 — IT and Blue Team | IT & Infrastructure, Blue Team / SOC, restricted server room, restricted network room | 25 |
| Floor 3 — Red Team | Red Team office, isolated Research Lab, briefing room, secure Evidence Store | 12 |
| **Total** | **Three floors, six departments** | **50** |

The physical layout is described in `Physical-Office-Layout.md`. Floor-plan drawings are visual references; they do not define network segmentation.

## 5. Department responsibilities

### Management
- Set company priorities and approve business decisions.
- Review company-level performance and operational reports.
- Oversee client relationships and security engagements.
- Approve engagement authorization, scope, and resource allocation.

### IT & Infrastructure
- Operate networks, servers, endpoints, and internal services.
- Administer DNS, DHCP, routing, switching, and firewall configurations.
- Maintain Windows Server and Active Directory.
- Provide technical support through the helpdesk.
- Maintain database platforms and backup/recovery processes.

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
- Use the isolated Floor 3 Research Lab for controlled testing.
- Store assessment evidence in the restricted Evidence Store.

### Blue Team
- Monitor endpoint, identity, network, and application security events.
- Triage alerts and investigate suspected incidents.
- Coordinate incident response and remediation.
- Improve logging, detection coverage, and defensive controls.

## 6. Cybersecurity services represented in the simulation

- Web application and API security assessments.
- Internal network and Active Directory assessments.
- Vulnerability assessment and remediation validation.
- Authorized red-team and adversary-emulation exercises.
- Security monitoring and incident response.
- Detection engineering and security consulting.

Client administration, engagement planning, authorization records, schedules, deliverables, and follow-up are coordinated by Management through the Client & Engagement Management application. Finance maintains billing and financial records.

## 7. Required enterprise systems

### Network and infrastructure
- Routers, managed switches, VLANs, routing, ACLs, and firewalling.
- DNS and DHCP services.
- Internal network segments and a DMZ for approved public-facing services.
- Virtualization hosts and virtual machines.

### Windows and identity
- Windows Server.
- Active Directory Domain Services.
- Domain users, security groups, Organizational Units, and Group Policy.
- Employee workstations and file services.
- Separate privileged accounts for administrative work where practical.

### Applications and data
- Corporate website and internal employee applications.
- Application APIs and database services.
- Client and engagement records.
- IT asset inventory and internal knowledge base.
- Helpdesk and service-request workflows.
- Restricted assessment evidence storage.

### Security operations
- Windows event logging and endpoint telemetry.
- Centralized log collection and analysis.
- Security alert and incident tracking.
- Vulnerability and remediation records.
- Evidence handling and custody records.

## 8. Design principles

1. **Least privilege:** users receive only the access necessary for their role.
2. **Separation of duties:** approval, administration, security testing, and business-data ownership should not be unnecessarily combined.
3. **Segmentation:** user, server, management, security-monitoring, DMZ, database, evidence, and research environments should have defined boundaries.
4. **Accountability:** privileged and security-sensitive actions should be logged.
5. **Privacy:** use synthetic records and limit access to HR, Finance, client, and security data.
6. **Resilience:** document backup, restoration, and recovery procedures.
7. **Safe research:** intentionally vulnerable copies remain isolated and are assessed only within written scope.
8. **Evidence integrity:** assessment evidence is access-controlled and handled with documented custody.

## 9. Project objectives

- Design and build the three-floor enterprise network.
- Learn and deploy virtualization, Windows Server, and Active Directory.
- Develop internal business applications and APIs.
- Integrate identity, authentication, and application authorization.
- Implement database operations and data protection.
- Build security monitoring and incident workflows.
- Perform controlled web, infrastructure, and enterprise security assessments.
- Document findings, remediate weaknesses, and retest.

## 10. Assumptions and items to finalize

- The company has one primary office in the simulated environment.
- The initial deployment is local and virtualized.
- Employee and client information is synthetic.
- The three-floor employee allocation is 13 / 25 / 12.
- VLAN IDs, subnets, firewall rules, server sizing, cabling, and device models will be set in the Network Architecture and implementation documents after the relevant learning and lab work.
- The final identity-integration approach will be selected after the Active Directory environment is operational.
- The Floor 3 drawing and final room dimensions remain to be completed.
