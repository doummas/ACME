# ACME Corporation — Enterprise Infrastructure & Cybersecurity Lab

![Status](https://img.shields.io/badge/Status-Planning%20%26%20Learning-orange)
![Company](https://img.shields.io/badge/Company-Cybersecurity%20Services-blue)
![Employees](https://img.shields.io/badge/Planned%20Employees-50-success)

## Project overview

ACME Corporation is a fictional cybersecurity services company and an educational enterprise lab. The project is being designed and built from the ground up to help its owner understand how a real organization operates: its people, offices, networks, servers, identity systems, applications, databases, and security operations.

The lab will be developed progressively. The first goal is to build a well-documented enterprise environment; later, isolated copies will be used for authorized penetration testing, vulnerability research, red-team simulation, blue-team detection, and remediation exercises.

**ACME is a simulated company. It does not represent a real service provider or real client engagements. Use synthetic data only.**

## Company profile

| Property | Definition |
|---|---|
| Company | ACME Corporation |
| Industry | Cybersecurity services |
| Planned employees | 50 |
| Departments | Management, IT & Infrastructure, HR, Finance, Red Team, Blue Team / SOC |
| Headquarters | One simulated office in New York, USA |
| Building | Three floors |
| Initial deployment | Local, virtualized educational lab |
| Services represented | Penetration testing, vulnerability assessment, red-team engagements, blue-team operations, monitoring, incident response, and security consulting |

## Organizational structure

| Department | Employees | Main responsibility |
|---|---:|---|
| Management | 4 | Company direction, business operations, client relationships, engagement approvals, and oversight |
| IT & Infrastructure | 9 | Networks, servers, Active Directory, databases, endpoints, and technical support |
| HR | 5 | Employee records and employee lifecycle workflows |
| Finance | 4 | Budgets, invoices, expenses, and accounting |
| Red Team | 12 | Authorized security assessments, vulnerability research, and controlled adversary simulation |
| Blue Team / SOC | 16 | Security monitoring, detection, investigation, incident response, and defensive improvement |
| **Total** | **50** | |

Client relationships and engagement coordination are handled by Management.

## Headquarters floor allocation

| Floor | Areas | Employees |
|---|---|---:|
| Floor 1 — Administration | Management, HR, Finance, reception, meeting room, employee common area | 13 |
| Floor 2 — IT & Blue Team | IT & Infrastructure, Blue Team / SOC, restricted server room, restricted network room | 25 |
| Floor 3 — Red Team | Red Team workspace, isolated research lab, briefing room, secure evidence store | 12 |
| **Total** | **Three floors, six departments** | **50** |

The Floor 1 and Floor 2 plans are available as visual references. The Floor 3 room arrangement is specified in `Documentation/Physical-Office-Layout.md`; its final drawing still needs to be created and reviewed.

## Planned enterprise systems

- Enterprise network with routers, managed switches, VLANs, routing, ACLs, firewalls, DNS, and DHCP.
- Windows Server and Active Directory Domain Services.
- Employee workstations, file services, and administrative workstations.
- Corporate website and internal business applications.
- PostgreSQL databases and controlled application service accounts.
- Centralized logging, endpoint telemetry, SIEM or log analysis, and incident tracking.
- Separate and isolated Red Team research environment.
- Restricted evidence storage and engagement records.

## Planned internal applications

| Application | Purpose |
|---|---|
| Corporate Website | Public company information and contact details in the simulation |
| Employee Portal | Employee dashboard, self-service, and internal application links |
| IT Helpdesk | Tickets, support requests, and access requests |
| Administrator Portal | Restricted application and account administration |
| HR Management | Employee records and HR workflows |
| Finance System | Financial records, expenses, invoices, and reports |
| Client & Engagement Management | Client records, written authorization, scope, schedules, and deliverables |
| IT Asset Management | Hardware, software, ownership, and maintenance inventory |
| Internal Knowledge Base | Internal procedures, guides, and policies |
| Security Operations Portal | Alerts, incidents, investigations, and remediation |
| Database Administration Console | Restricted database operations, backups, and monitoring |

The corporate website is the only application planned for public-facing access. Internal applications and administrative consoles remain private or use a separately designed secure remote-access path.

## Project methodology

1. Define the company and its requirements.
2. Design the physical office and logical network separately.
3. Learn networking and validate small Packet Tracer labs.
4. Build the virtualized network.
5. Deploy Windows Server and Active Directory.
6. Develop the web applications and database layer.
7. Integrate identity, authentication, authorization, and auditing.
8. Implement monitoring, backups, and security controls.
9. Create isolated research copies with controlled weaknesses.
10. Conduct authorized assessments, document findings, remediate, and retest.

## Current learning status

- Introductory **Getting Started with Cisco Packet Tracer** certificate completed on 31 December 2026.
- Currently studying Cisco Packet Tracer and networking fundamentals.
- The planned next learning step is a Cisco networking course after the current Packet Tracer study is complete.
- Study time is approximately one hour per day; high-school responsibilities take priority.

## Repository structure

```text
ACME/
├── README.md
├── Documentation/
│   ├── Company-Overview.md
│   ├── Requirements.md
│   ├── Access-Control.md
│   ├── Internal-Applications.md
│   ├── Physical-Office-Layout.md
│   ├── Network-Architecture.md
│   ├── Active-Directory-Design.md
│   ├── Database-Architecture.md
│   ├── Security-Policies.md
│   ├── Incident-Response-Plan.md
│   ├── Roadmap.md
│   ├── Documentation-Index.md
│   └── CHANGELOG.md
├── Network/
│   ├── README.md
│   ├── Packet-Tracer/
│   ├── Configurations/
│   ├── Screenshots/
│   ├── Diagrams/
│   └── Backgrounds/
├── Windows-Server/
├── Active-Directory/
├── Web-Applications/
├── Database/
├── Security/
├── Monitoring/
└── Reports/
```

## Safety and scope

All testing must be limited to systems owned by this lab or explicitly authorized for testing. Intentionally vulnerable research systems must remain isolated from the normal enterprise environment. Use synthetic users, clients, and business records. Do not store real credentials, tokens, private keys, or confidential client information in this public repository.

## Project status

**Current phase: networking fundamentals and physical/network design.** The company requirements and initial office layouts are being documented. VLAN IDs, IP ranges, final device models, port assignments, and firewall rules will be selected only after the relevant networking concepts have been studied and validated in Packet Tracer.

## Author

**Doummas** — cybersecurity learning, enterprise infrastructure design, and project development.

---

ACME is a long-term educational and portfolio project. Features must not be marked complete until they have been implemented, tested, and documented.
