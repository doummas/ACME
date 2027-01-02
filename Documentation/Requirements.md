# ACME Corporation — Business and Technical Requirements

## 1. Purpose and status

This document records what ACME needs from its people, business processes, applications, office, and IT environment. It is a requirements baseline, not evidence that a feature has already been implemented. All identities and business records in the lab must be synthetic.

## 2. Organizational requirements

ACME has 50 planned employees across six departments:

| Department | Planned headcount | Primary requirement |
|---|---:|---|
| Management | 4 | Company oversight, client relationships, engagement approvals, and reporting |
| IT & Infrastructure | 9 | Secure operation of networks, servers, endpoints, databases, and support services |
| HR | 5 | Confidential employee records and employee lifecycle workflows |
| Finance | 4 | Controlled financial records, budgets, invoices, expenses, and approvals |
| Red Team | 12 | Authorized assessment planning, execution, research, evidence handling, and reporting |
| Blue Team / SOC | 16 | Monitoring, alert triage, incident investigation, and defensive improvement |
| **Total** | **50** | |

## 3. Department missions and requirements

### Management
- Review business and operational reports.
- Maintain client organization and contact records.
- Coordinate proposals, engagements, schedules, and deliverables.
- Approve written authorization, Rules of Engagement, target scope, test windows, and resource allocation.
- Review engagement status and approved summaries without unrestricted technical evidence or administrator rights by default.

### IT & Infrastructure
- Operate network devices, VLANs, routing, firewalls, DNS, and DHCP.
- Administer Windows Server, Active Directory, endpoints, and file services.
- Provide helpdesk and endpoint support.
- Operate database platforms, backups, and recovery.
- Manage infrastructure configuration and change records.
- Use separate privileged accounts and restrict access to business data according to role.

### HR
- Maintain employee records and department assignments.
- Manage recruitment, onboarding, offboarding, and leave requests.
- Control access to confidential personnel records.
- Coordinate account lifecycle requests with IT; HR approval does not itself perform technical account provisioning.

### Finance
- Maintain budgets, invoices, expenses, and accounting records.
- Submit and approve financial workflows according to assigned responsibility.
- Produce approved financial reports.
- Restrict financial records to authorized Finance staff and specifically approved Management roles.

### Red Team
- Receive written authorization and approved engagement scope before testing.
- Record targets, exclusions, test accounts, methods, dates, emergency contacts, and Rules of Engagement.
- Conduct web, API, network, and Active Directory assessments within approved scope.
- Use the isolated Floor 3 Research Lab for controlled testing.
- Store evidence in the restricted Evidence Store and limit access to assigned engagement personnel.
- Produce reproducible findings and remediation guidance.
- Avoid destructive activity and unnecessary access to real or unrelated data.

### Blue Team / SOC
- Monitor endpoint, identity, network, and application telemetry.
- Triage alerts and manage incidents.
- Maintain investigation notes and evidence references.
- Track vulnerabilities and remediation tasks.
- Develop and improve detection coverage.
- Access business information only when needed for an approved investigation.

## 4. Physical office requirements

The headquarters has three floors:

| Floor | Areas | Employees |
|---|---|---:|
| 1 — Administration | Management, HR, Finance, reception, meeting room, employee common area | 13 |
| 2 — IT and Blue Team | IT & Infrastructure, Blue Team / SOC, server room, network room | 25 |
| 3 — Red Team | Red Team office, isolated research lab, briefing room, secure evidence store | 12 |
| **Total** | | **50** |

Physical access requirements:
- Visitors enter through Floor 1 reception and are escorted into non-public areas.
- HR and Finance records are protected from unauthorized access.
- Server and network rooms on Floor 2 are restricted to approved IT staff.
- The Floor 2 SOC must protect screens and incident information from visitor visibility.
- Floor 3 access is restricted to Red Team staff and approved visitors.
- The Research Lab and Evidence Store require separate access controls.
- The Evidence Store requires access records and evidence custody procedures.

## 5. Application requirements

The planned application suite is described in `Internal-Applications.md`.

| Application | Main requirement | Primary users |
|---|---|---|
| Corporate Website | Public company information and contact details | External visitors in the simulation |
| Employee Portal | Employee dashboard, self-service, and internal links | All employees |
| IT Helpdesk | Tickets, support requests, and access requests | Employees and IT |
| Administrator Portal | Restricted application administration | Specifically authorized administrators |
| HR Management | Employee records and HR workflows | HR and permitted employees |
| Finance System | Financial records and workflows | Finance and approved Management |
| Client & Engagement Management | Client records, authorization, scope, schedules, and deliverables | Management and assigned engagement staff |
| IT Asset Management | Hardware, software, ownership, and maintenance inventory | IT and approved asset owners |
| Internal Knowledge Base | Procedures, guides, and policies | All employees; designated editors |
| Security Operations Portal | Alerts, incidents, investigations, and remediation | Blue Team and approved responders |
| Database Administration Console | Database platform operations and monitoring | DBA and approved IT staff |

The corporate website is the only application planned for public-facing access. Internal applications must remain private or use a separately designed and secured remote-access method.

## 6. Infrastructure requirements

### Network
- Document the physical three-floor and logical network designs separately.
- Provide departmental user segments and protected service zones.
- Control routing and inter-segment traffic.
- Provide DNS and DHCP services.
- Define firewall and ACL policies.
- Use a DMZ only for services requiring an explicitly designed public-facing path.
- Isolate the Red Team Research Lab from normal enterprise systems by default.
- Place evidence services in a restricted zone with controlled access.

### Windows and identity
- Windows Server and Active Directory Domain Services.
- Domain users, security groups, and Organizational Units.
- Group Policy and workstation configuration.
- Separate privileged accounts.
- Document account provisioning, changes, and deprovisioning.

### Applications and data
- Web application hosting.
- Relational database services.
- Application-specific service accounts.
- Backup and restore procedures.
- Internal name resolution and TLS for lab services when implemented.
- Evidence references, access logs, and retention rules for assessment materials.

### Security operations
- Relevant Windows and application event logs.
- Endpoint telemetry where appropriate.
- Centralized log collection and analysis.
- Alert and incident workflows.
- Vulnerability and remediation tracking.
- Evidence handling and chain-of-custody records.

## 7. Non-functional requirements

- **Security:** enforce authorization server-side and apply least privilege.
- **Privacy:** use synthetic employee, client, and financial data.
- **Auditability:** record important authentication, authorization, administrative, and business actions.
- **Reliability:** document backup and restoration for important services.
- **Maintainability:** keep architecture, configuration, and decisions documented.
- **Testability:** provide representative test accounts and repeatable verification steps.
- **Isolation:** prevent intentionally vulnerable research systems from reaching normal enterprise systems or public networks unintentionally.
- **Evidence integrity:** protect evidence from unauthorized modification and document who handled it.

## 8. Out of scope for the initial build

- A real public company network or production client environment.
- Real employee, customer, or client data.
- Public exposure of internal applications.
- Uncontrolled red-team activity outside the isolated lab.
- Final VLAN IDs, IP ranges, device models, and firewall rules before the networking study and Packet Tracer validation are complete.
