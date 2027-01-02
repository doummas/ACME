ACME Corporation — Business and Technical Requirements
1. Purpose and status
This document records what the simulated company needs from its people, business processes, applications, and IT environment. It is a requirements baseline, not evidence that a feature has already been implemented.

All records and identities in the lab must be synthetic.
2. Organizational requirements
ACME has 50 planned employees across six departments:
Department	Planned headcount	Primary requirement
Management	4	Company oversight, client relationships, engagement approvals, and reporting
IT & Infrastructure	9	Reliable and secure operation of networks, servers, endpoints, databases, and support services
HR	5	Confidential employee records and employee lifecycle workflows
Finance	4	Controlled financial records, budgets, invoices, expenses, and approvals
Red Team	12	Authorized assessment planning, execution records, evidence handling, and reporting
Blue Team / SOC	16	Security monitoring, alert triage, incident investigation, and defensive improvement
Total	50	
3. Department missions and requirements
Management
Primary focus: company governance and client engagement oversight.

Requirements:
- Review business and operational reports.
- Maintain client organization and contact records.
- Coordinate proposals, engagements, schedules, and deliverables.
- Approve written authorization, Rules of Engagement, target scope, test windows, and resource allocation.
- Review engagement status and approved summaries without automatically receiving unrestricted technical evidence or administrator rights.
IT & Infrastructure
Primary focus: reliable enterprise technology operations.

Requirements:
- Operate network devices, VLANs, routing, firewalls, DNS, and DHCP.
- Administer Windows Server, Active Directory, endpoints, and file services.
- Provide helpdesk and endpoint support.
- Operate database platforms, backups, and recovery.
- Manage infrastructure configuration and change records.
- Use separate privileged accounts and restrict access to business data according to role.
HR
Primary focus: employee management.

Requirements:
- Maintain employee records and department assignments.
- Manage recruitment, onboarding, offboarding, and leave requests.
- Control access to confidential personnel records.
- Coordinate account lifecycle requests with IT; HR approval alone does not replace technical account provisioning controls.
Finance
Primary focus: financial operations.

Requirements:
- Maintain budgets, invoices, expenses, and accounting records.
- Submit and approve financial workflows according to assigned responsibility.
- Produce approved financial reports.
- Restrict financial records to authorized Finance staff and specifically approved management roles.
Red Team
Primary focus: authorized offensive security assessments.

Requirements:
- Receive written authorization and approved engagement scope before testing.
- Record targets, exclusions, test accounts, methods, dates, emergency contacts, and rules of engagement.
- Conduct web, API, network, and Active Directory assessments within approved scope.
- Store evidence securely and limit it to assigned engagement personnel.
- Produce reproducible findings and remediation guidance.
- Avoid destructive activity and unnecessary access to real or unrelated data.
Blue Team / SOC
Primary focus: defensive engineering and security operations.

Requirements:
- Monitor endpoint, identity, network, and application telemetry.
- Triage alerts and manage incidents.
- Maintain investigation notes and evidence references.
- Track vulnerabilities and remediation tasks.
- Develop and improve detection coverage.
- Access business information only when needed for an approved investigation.
4. Application requirements
The planned application suite is described in detail in Internal-Applications.md.
Application	Main requirement	Primary users
Corporate Website	Public company information and contact details	External visitors in the simulation
Employee Portal	Employee dashboard, self-service, and internal links	All employees
IT Helpdesk	Tickets, support requests, and access requests	Employees and IT
Administrator Portal	Restricted application administration	Specifically authorized administrators
HR Management	Employee records and HR workflows	HR and permitted employees
Finance System	Financial records and workflows	Finance and approved management
Client & Engagement Management	Client records, authorization, scope, schedules, and deliverables	Management and assigned engagement staff
IT Asset Management	Hardware, software, ownership, and maintenance inventory	IT and approved asset owners
Internal Knowledge Base	Procedures, guides, and policies	All employees; designated editors
Security Operations Portal	Alerts, incidents, investigations, and remediation	Blue Team and approved responders
Database Administration Console	Database platform operations and monitoring	DBA and approved IT staff
The corporate website is the only application planned for public-facing access. Internal applications must remain private or use a separately designed and secured remote-access method.
5. Infrastructure requirements
Network
- A documented physical and logical network design.
- Departmental user segments and protected service zones.
- Routing and controlled inter-segment traffic.
- DNS and DHCP services.
- Firewall and ACL policies.
- A DMZ only for services that need an explicitly designed public-facing path.
- An isolated research network for intentionally vulnerable systems.
Windows and identity
- Windows Server and Active Directory Domain Services.
- Domain users, security groups, and Organizational Units.
- Group Policy and workstation configuration.
- Separate privileged accounts.
- Documented account provisioning, changes, and deprovisioning.
Applications and data
- Web application hosting.
- Relational database services.
- Application-specific service accounts.
- Backup and restore procedures.
- Internal name resolution and TLS for lab services when implemented.
Security operations
- Relevant Windows and application event logs.
- Endpoint telemetry where appropriate.
- Centralized log collection and analysis.
- Alert and incident workflows.
- Vulnerability and remediation tracking.
6. Non-functional requirements
- Security: enforce authorization on the server side and apply least privilege.
- Privacy: use synthetic employee, client, and financial data.
- Auditability: record important authentication, authorization, administrative, and business actions.
- Reliability: document backup and restoration for important services.
- Maintainability: keep architecture, configuration, and decisions documented.
- Testability: provide representative test accounts and repeatable verification steps.
- Isolation: prevent intentionally vulnerable research systems from reaching normal enterprise systems or public networks unintentionally.
- Sustainability: develop incrementally around the project owner's school schedule and approximately one hour per day of available study time.
7. Acceptance and completion rules
A requirement is not complete merely because it appears in documentation. Mark it complete only when:
1. The component has been implemented.
2. Its intended function has been tested.
3. Access permissions have been checked with representative accounts.
4. Relevant logs or evidence have been reviewed.
5. Configuration and results have been documented.
8. Open decisions
The following remain undecided until the relevant design and learning work is complete:
- Final number of physical floors and room dimensions.
- Final network devices and device models.
- VLAN IDs, IP subnets, DHCP scopes, and gateway addresses.
- Firewall platform and exact traffic rules.
- Hypervisor and virtual machine resource allocation.
- Final application deployment architecture.
- SIEM/log-analysis platform.
Do not invent these values before the design work supports them.