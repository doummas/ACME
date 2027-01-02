# ACME Corporation — Enterprise Infrastructure & Cybersecurity Lab

![Project status](https://img.shields.io/badge/status-planning%20%26%20learning-orange)
![Project type](https://img.shields.io/badge/type-enterprise%20homelab-blue)
![Focus](https://img.shields.io/badge/focus-cybersecurity%20%7C%20infrastructure-red)

ACME Corporation is a fictional **cybersecurity services company** that is being designed and built as a hands-on enterprise infrastructure and security lab.

The project will simulate the internal IT environment of a 50-person cybersecurity company. It will include enterprise networking, Windows Server, Active Directory, employee workstations, internal web applications, databases, file services, and security monitoring. Once the environment is understood and secured, isolated research copies will be used for authorized penetration testing, vulnerability research, red-team simulation, and blue-team detection exercises.

The purpose is to learn by building: understand each system, how it communicates, which identities can access it, what data it handles, and how its security controls work.

> **Project status:** Planning and foundational networking study. The network architecture has not yet been finalized or deployed.

## Project at a glance

| Item | Plan |
|---|---|
| Organization | ACME Corporation |
| Business | Cybersecurity services and consulting |
| Planned workforce | 50 people |
| Departments | Management, IT, HR, Finance, Red Team, Blue Team |
| Environment | Local, virtualized enterprise lab |
| Main learning areas | Networking, Windows/AD, web development, databases, security operations, penetration testing |
| Main repository purpose | Architecture, implementation notes, source code, test evidence, and reports |

## Organization

| Department | Planned headcount | Main responsibility |
|---|---:|---|
| Management | 4 | Company direction, approvals, operations, and client-engagement oversight |
| IT | 9 | Network, systems, databases, infrastructure, and user support |
| HR | 5 | Employee records, recruitment, onboarding, offboarding, and leave administration |
| Finance | 4 | Accounting, budgets, invoices, expenses, and financial operations |
| Red Team | 12 | Authorized penetration tests, vulnerability assessments, and adversary simulation |
| Blue Team | 16 | Monitoring, detection, incident response, and defensive improvement |
| **Total** | **50** | |

Client relationships, engagement planning, authorization records, and deliverables are coordinated by Management through the Client & Engagement Management application. Finance handles billing and financial records. See [Company Overview](Documentation/Company-Overview.md).

## Planned enterprise capabilities

- **Networking:** routers, managed switches, VLANs, routing, firewalling, ACLs, DNS, DHCP, NAT, and a DMZ.
- **Windows and identity:** Windows Server, Active Directory Domain Services, domain users and groups, Organizational Units, Group Policy, and file services.
- **Applications:** corporate website, employee portal, helpdesk, administrator portal, HR, Finance, client/engagement management, asset management, knowledge base, and security operations portal.
- **Data:** PostgreSQL or another selected database platform, application data, access controls, backup, and recovery.
- **Security operations:** endpoint telemetry, Windows event logging, centralized log collection, alert triage, incident handling, and remediation tracking.

These are planned capabilities, not claims that the systems have already been deployed.

## Internal applications

| Application | Purpose | Intended users |
|---|---|---|
| Corporate Website | Public company information and contact details | External visitors |
| Employee Portal | Internal landing page, announcements, profile, and application links | All employees |
| IT Helpdesk | Support tickets and service requests | Employees and IT |
| Administrator Portal | Restricted application and account administration | Specifically authorized administrators |
| HR Management | Employee records and HR workflows | HR and permitted employee self-service |
| Finance System | Expenses, invoices, budgets, and financial records | Finance and approved management |
| Client & Engagement Management | Client records, scope, schedules, consultants, deliverables | Management and assigned engagement staff |
| IT Asset Management | Hardware, software, assignments, maintenance | IT and approved asset owners |
| Knowledge Base | Internal policies, guides, and procedures | All employees, with controlled editing |
| Security Operations Portal | Alerts, incidents, investigations, remediation | Blue Team and approved responders |
| Database Administration Console | Database health, users, backups, and maintenance | DBA and approved IT staff |

See [Internal Applications](Documentation/Internal-Applications.md).

## Documentation

- [Company Overview](Documentation/Company-Overview.md) — company profile, staffing, departments, services, and requirements.
- [Access Control](Documentation/Access-Control.md) — roles, permission definitions, and initial access matrix.
- [Internal Applications](Documentation/Internal-Applications.md) — applications, users, workflows, and security requirements.
- [Network Architecture](Documentation/Network-Architecture.md) — design requirements and proposed logical zones; final addressing and topology remain to be completed.
- [Roadmap](Documentation/Roadmap.md) — staged learning and implementation plan.

## Planned repository layout

```text
ACME/
├── README.md
├── Documentation/
│   ├── Company-Overview.md
│   ├── Access-Control.md
│   ├── Internal-Applications.md
│   ├── Network-Architecture.md
│   └── Roadmap.md
├── Network/
├── Windows-Server/
├── Active-Directory/
├── Web-Applications/
│   ├── Corporate-Website/
│   ├── Employee-Portal/
│   ├── Helpdesk/
│   ├── Admin-Portal/
│   ├── HR-System/
│   ├── Finance-System/
│   ├── Client-Engagement-Management/
│   ├── Asset-Management/
│   ├── Knowledge-Base/
│   └── Security-Operations-Portal/
├── Database/
├── Security/
├── Monitoring/
└── Reports/
```

Folders may be added when implementation begins. Do not create empty folders just to make the tree look complete; add them when there is content to maintain.

## Development methodology

1. Define business requirements and department responsibilities.
2. Learn networking and design the logical and physical network.
3. Validate the topology in Cisco Packet Tracer.
4. Build the virtualized environment.
5. Deploy Windows Server and Active Directory.
6. Develop the internal applications and database layer.
7. Integrate identity, access control, and audit logging.
8. Add monitoring and defensive capabilities.
9. Document and secure the baseline environment.
10. Create isolated, intentionally vulnerable research copies.
11. Conduct authorized assessments and record reproducible findings.
12. Remediate weaknesses and retest.

## Current learning status

The introductory **Getting Started with Cisco Packet Tracer** certificate was completed on 31 December 2026. Networking study and Packet Tracer practice are the current focus. The next planned step is a structured Cisco networking course after the current Packet Tracer learning is complete.

The project is intentionally paced around approximately one hour of study per day, alongside school responsibilities. Progress is measured by understanding and tested milestones, not by rushing through the roadmap.

## Safety and data handling

- Test only systems owned by this project or explicitly authorized for testing.
- Use synthetic employee, client, and financial data.
- Keep intentionally vulnerable systems on isolated virtual networks.
- Do not expose vulnerable lab services to the public internet.
- Define written scope and rules of engagement before each assessment.
- Use snapshots and backups before making risky lab changes.
- Record sensitive administrative activity and remove test artifacts after exercises.

## Author

**Doummas** — learning and building in enterprise networking, infrastructure, web application security, red teaming, blue teaming, and vulnerability research.

---

*ACME Corporation is an educational, personal engineering project. All company employees, clients, and business records are simulated.*
