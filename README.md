# ACME Corporation — Enterprise Infrastructure & Cybersecurity Lab

![Status](https://img.shields.io/badge/status-in%20development-orange)
![Project](https://img.shields.io/badge/project-enterprise%20cybersecurity%20lab-blue)
![Focus](https://img.shields.io/badge/focus-networking%20%7C%20red%20team%20%7C%20blue%20team-informational)

## Project overview

ACME Corporation is a fictional cybersecurity services company used as a hands-on enterprise engineering and cybersecurity learning project. The environment is being designed and built from the ground up so its owner can understand how a real organization's network, systems, identities, applications, databases, and security operations fit together.

The project is a local educational lab. It uses synthetic employees, clients, assets, and business records. It does not represent an operating service provider or real client engagements.

The aim is to **design, build, understand, secure, assess, and improve** a complete simulated enterprise—not merely to run tools against prebuilt vulnerable machines.

## Company profile

| Property | Planned design |
|---|---|
| Company | ACME Corporation |
| Industry | Cybersecurity services |
| Planned workforce | 50 people |
| Departments | Management, IT & Infrastructure, HR, Finance, Red Team, Blue Team / SOC |
| Environment | Local virtualized educational enterprise lab |
| Data | Synthetic data only |
| Current learning stage | Cisco Packet Tracer and networking fundamentals |

## Organizational structure

| Department | Planned employees | Main responsibility |
|---|---:|---|
| Management | 4 | Direction, business operations, client relationships, engagement approvals |
| IT & Infrastructure | 9 | Networks, servers, identity services, databases, endpoints, and technical support |
| HR | 5 | Recruitment, employee records, onboarding, offboarding, and leave workflows |
| Finance | 4 | Budgets, invoices, expenses, accounting, and financial reporting |
| Red Team | 12 | Authorized penetration tests, vulnerability assessments, and adversary simulation |
| Blue Team / SOC | 16 | Monitoring, detection, investigation, incident response, and defensive improvement |
| **Total** | **50** | |

Client relationships and engagement coordination are handled by Management through the Client & Engagement Management application.

The eight key roles included in the 50-person allocation are documented in [Company Overview](Documentation/Company-Overview.md). They are already counted in the department totals, not additional employees.

## Planned enterprise systems

- Enterprise network with routers, managed switches, VLANs, routing, firewalling, and controlled network zones.
- Windows Server and Active Directory Domain Services.
- Internal DNS and DHCP services.
- Employee workstations and file services.
- Corporate website and internal web applications.
- Application and database services.
- IT asset inventory and helpdesk workflows.
- Security logging, monitoring, and incident management.
- Isolated research systems for authorized testing exercises.

## Internal applications

The planned application suite includes:

1. Corporate Website
2. Employee Portal
3. IT Helpdesk and Service Requests
4. Administrator Portal
5. HR Management
6. Finance System
7. Client & Engagement Management
8. IT Asset Management
9. Internal Knowledge Base
10. Security Operations Portal
11. Database Administration Console

See [Internal Applications](Documentation/Internal-Applications.md) for users, example lab hostnames, workflows, and access requirements. These applications are planned; they are not implemented merely because they appear in this list.

## Development methodology

1. Define the fictional company, departments, responsibilities, and requirements.
2. Study networking and design the logical and physical network.
3. Build and validate the network in Cisco Packet Tracer.
4. Select a suitable hypervisor and create isolated virtual networks.
5. Deploy Windows Server and build the Active Directory lab.
6. Develop the corporate and internal applications.
7. Add databases and integrate identity and authorization.
8. Implement logging, monitoring, backup, and security controls.
9. Preserve a secure baseline and create isolated research copies.
10. Conduct authorized assessments, document findings, remediate, and retest.

The guiding principle is **Build → Understand → Secure → Isolate a research copy → Assess → Remediate → Retest**.

## Current status

- [x] Public GitHub repository created.
- [x] Company defined as a cybersecurity services company.
- [x] Six departments and a 50-person plan established.
- [x] Initial company and application requirements documented.
- [x] Introductory *Getting Started with Cisco Packet Tracer* certificate completed on 31 December 2026.
- [ ] Complete the current Packet Tracer learning and practical exercises.
- [ ] Complete the planned Cisco networking course.
- [ ] Design and validate the first ACME network topology.
- [ ] Build the virtualized network and Windows / Active Directory environment.
- [ ] Develop and integrate the applications.
- [ ] Implement monitoring and conduct controlled security assessments.

Progress is milestone-based, not deadline-based. The project owner is in high school and normally has approximately one hour per day for this project; school responsibilities take priority.

## Repository structure

```text
ACME/
├── README.md
├── Documentation/
│   ├── Documentation-Index.md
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
│   └── CHANGELOG.md
├── Network/
│   ├── README.md
│   ├── Packet-Tracer/
│   ├── Configurations/
│   ├── Screenshots/
│   ├── Diagrams/
│   └── Backgrounds/
└── Web-Applications/
    └── README.md
```

Additional infrastructure, security, monitoring, database, and report directories can be added as those components are actually built.

## Safety and authorization

- Only test systems owned by this project or systems for which explicit authorization exists.
- Keep intentionally vulnerable research copies isolated from the normal enterprise lab and public networks.
- Use synthetic employee and client data.
- Record assessment scope, approvals, test windows, and cleanup steps.
- Do not store passwords, tokens, private keys, or real personal data in Git.
- Do not mark a planned feature as complete until it has been implemented and verified.

## Documentation

Start with the [Documentation Index](Documentation/Documentation-Index.md). It links to the company model, requirements, access control, applications, physical office plan, network architecture, identity design, database design, security policies, incident response, and roadmap.

## Author

**Doummas** — personal educational project focused on enterprise infrastructure, networking, web application security, vulnerability research, red teaming, and blue teaming.
