# ACME Corporation — Enterprise Infrastructure & Cybersecurity Lab

![Project status](https://img.shields.io/badge/status-planning%20and%20learning-orange)
![Company](https://img.shields.io/badge/company-cybersecurity%20services-blue)
![Planned workforce](https://img.shields.io/badge/planned%20workforce-50-success)

## Project overview

ACME Corporation is a fictional cybersecurity services company used as a hands-on enterprise engineering and cybersecurity lab. The environment is being designed and built progressively from the ground up so the project owner can understand how a real organization operates: its people, physical offices, networks, servers, identity systems, applications, databases, evidence handling, and security operations.

The initial objective is to build a documented, secure enterprise baseline. Later, isolated research copies will support authorized penetration-testing exercises, vulnerability research, red-team simulations, blue-team detection, incident response, remediation, and retesting.

> **Educational project:** ACME is fictional. It is not an operating security provider and does not represent real clients or engagements. Use synthetic identities, records, and evidence in the lab.

## Company profile

| Property | Definition |
|---|---|
| Company | ACME Corporation |
| Industry | Cybersecurity services |
| Planned workforce | 50 employees |
| Departments | Management, IT & Infrastructure, HR, Finance, Red Team, Blue Team / SOC |
| Headquarters | One simulated headquarters in New York, USA |
| Building | Three floors |
| Initial deployment | Local virtualized educational lab |
| Services represented | Penetration testing, vulnerability assessment, red-team engagements, security monitoring, incident response, detection engineering, and security consulting |
| Data policy | Synthetic data only |

## Organizational structure

| Department | Employees | Main responsibility |
|---|---:|---|
| Management | 4 | Leadership, company operations, client relationships, engagement authorization and oversight |
| IT & Infrastructure | 9 | Networks, servers, identity services, databases, endpoints, and technical support |
| HR | 5 | Employee records and employee lifecycle workflows |
| Finance | 4 | Budgets, invoices, expenses, and accounting |
| Red Team | 12 | Authorized security assessments, vulnerability research, and controlled adversary simulation |
| Blue Team / SOC | 16 | Security monitoring, detection, investigation, incident response, and defensive improvement |
| **Total** | **50** | |

The eight designated leadership/specialist roles are included in these department totals: Director, Network Administrator, Database Administrator, HR Manager, Finance Manager, Red Team Lead, Senior Security Consultant, and Blue Team Lead. They are not additional to the 50-person workforce.

Client relationships, proposals, engagement coordination, authorization records, schedules, and deliverable oversight belong to Management. Finance owns the associated financial records and workflows.

## Headquarters: three-floor layout

| Floor | Purpose | Departments and areas | Employees |
|---|---|---|---:|
| Floor 1 | Administration | Management, HR, Finance, reception, meeting room, employee common area | 13 |
| Floor 2 | IT and defensive operations | IT & Infrastructure, Blue Team / SOC, restricted server room, restricted network room | 25 |
| Floor 3 | Offensive security and research | Red Team office, isolated Research Lab, briefing room, restricted Evidence Store | 12 |
| **Total** | **Three floors, six departments** | | **50** |

The Floor 1 and Floor 2 backgrounds are included under [`Network/Backgrounds/`](Network/Backgrounds/). Floor 3 is specified in [`Physical-Office-Layout.md`](Documentation/Physical-Office-Layout.md); its final drawing is still a planned artifact.

## Planned enterprise systems

- Enterprise networking: routers, managed switches, VLANs, routing, ACLs, firewalling, DNS, DHCP, wireless, and a DMZ where justified.
- Windows infrastructure: Windows Server, Active Directory Domain Services, users, groups, Group Policy, domain-joined workstations, and file services.
- Internal applications: employee services, helpdesk, HR, Finance, client engagement management, IT asset management, knowledge base, and security operations.
- Data services: PostgreSQL or another selected relational database, application service identities, backups, restoration, and restricted evidence storage.
- Security operations: endpoint telemetry, Windows event logging, centralized log collection, SIEM or log analysis, incident management, and remediation tracking.
- Research facilities: a controlled Red Team office, isolated research network, lab targets, briefing room, and restricted evidence store.

## Planned applications

| Application | Main purpose | Intended exposure |
|---|---|---|
| Corporate Website | Public company information and contact details in the simulation | Public-facing DMZ only |
| Employee Portal | Employee dashboard and self-service | Internal |
| IT Helpdesk | Tickets, support requests, and access requests | Internal |
| Administrator Portal | Restricted application and account administration | Restricted administrative path |
| HR Management | Employee records and HR workflows | Internal, role-restricted |
| Finance System | Financial records, invoices, expenses, and reports | Internal, role-restricted |
| Client & Engagement Management | Client records, written authorization, scope, schedules, and deliverables | Internal, assigned roles |
| IT Asset Management | Hardware, software, ownership, and maintenance inventory | Internal |
| Internal Knowledge Base | Internal procedures, guides, and policies | Internal |
| Security Operations Portal | Alerts, incidents, investigations, and remediation | Restricted Blue Team / responder access |
| Database Administration Console | Database operations, backups, and monitoring | Restricted DBA/admin path |

The Corporate Website is the only application planned for public-facing access. Internal systems must not be exposed directly to the internet. Remote access, if later required, must use a separately designed and secured access path.

## Project methodology

1. Define the company, departments, requirements, and physical office layout.
2. Learn networking and validate small Cisco Packet Tracer exercises.
3. Design the physical topology and logical network separately.
4. Build and test the virtualized network.
5. Deploy Windows Server and Active Directory.
6. Develop the corporate website and internal applications.
7. Add database services and integrate authentication, authorization, and audit logging.
8. Implement security controls, monitoring, backup, and incident workflows.
9. Create isolated research copies with controlled weaknesses.
10. Conduct authorized assessments, document findings, remediate, and retest.

## Current learning status

- The introductory **Getting Started with Cisco Packet Tracer** certificate was completed on 31 December 2026.
- Cisco Packet Tracer and networking fundamentals are currently being studied.
- A further Cisco networking course is planned after the current Packet Tracer learning stage.
- The available study time is approximately one hour per day; high-school responsibilities take priority.

## Repository structure

```text
ACME/
├── README.md
├── Documentation/
├── Network/
│   ├── Backgrounds/
│   ├── Packet-Tracer/
│   ├── Configurations/
│   ├── Screenshots/
│   └── Diagrams/
├── Windows-Server/
├── Active-Directory/
├── Web-Applications/
├── Database/
├── Security/
├── Monitoring/
└── Reports/
```

See [`Documentation/Documentation-Index.md`](Documentation/Documentation-Index.md) for the document map.

## Safety, scope, and data handling

- Test only systems owned by this lab or explicitly authorized for testing.
- Keep intentionally vulnerable research targets isolated from the normal enterprise network and public internet by default.
- Use synthetic identities, client records, financial records, and test evidence.
- Do not commit passwords, API tokens, private keys, real personal information, or confidential client data.
- Keep assessment scope, test windows, approvals, and emergency contacts documented.
- Preserve evidence integrity and record access to restricted assessment material.

## Project status

**Current phase: networking fundamentals and design.** Company requirements and the three-floor physical allocation are defined. The final VLAN IDs, IP ranges, routing choices, device models, port assignments, cabling plan, and firewall rules remain open until the relevant networking concepts have been studied and validated in Packet Tracer.

ACME is a long-term educational project. A feature must not be described as implemented or complete until it has been built, tested, and documented.
