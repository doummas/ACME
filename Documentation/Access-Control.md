# ACME Corporation — Access Control Model

## 1. Purpose and status

This document defines the initial role-based access-control (RBAC) model for ACME's internal infrastructure and applications. It is a design baseline; permissions must be implemented and tested at the application and infrastructure layers.

Department membership alone does not grant access to every resource belonging to that department. Authorization depends on job responsibility, assigned records, approval, and operational need.

## 2. Permission terminology

| Term | Meaning |
|---|---|
| Full | Manage the resource's business records and normal workflows within the role's responsibility |
| Limited | Access only specified fields, records, or functions |
| Own | Access the user's own profile, submissions, and assigned information |
| Read-only | View permitted information without changing it |
| Technical | Maintain the platform or service; does not automatically grant access to business-record contents |
| Request | Submit a request that must be reviewed and approved by the resource owner |
| Assigned | Access only records, tickets, or engagements assigned to the user |
| Approved scope | Access only assets, accounts, evidence, and dates explicitly authorized for an assessment |
| Incident need | Access only information required for an approved security investigation |
| None | No routine access |

## 3. General principles

- Apply least privilege and separation of duties.
- Employees normally view their own profile and their own tickets or requests.
- Use separate privileged accounts for administrative tasks where practical.
- Grant access through managed groups and application roles rather than ad hoc exceptions wherever possible.
- Enforce authorization on the server, not merely by hiding user-interface controls.
- Record privileged actions, permission changes, approvals, and access to sensitive records.
- Review access when an employee changes role or leaves the company.
- Protect HR, Finance, client, engagement, and security data with explicit controls.
- Red Team access is limited by written Rules of Engagement, target scope, approved test accounts, and engagement dates.
- Blue Team access to business information is limited to an approved incident need.
- IT or DBA technical privileges do not automatically grant permission to read application data.

## 4. Role definitions

| Role | Access responsibility |
|---|---|
| Employee | Uses employee services, views own profile, submits and tracks own tickets, and reads published internal documentation |
| Director | Reviews company-level reports and approves designated business or engagement decisions; no automatic infrastructure administrator rights |
| Management staff | Performs approved operational oversight and accesses assigned business reports |
| IT Administrator / Systems Staff | Administers assigned servers, identity services, endpoints, and applications using privileged accounts |
| Network Administrator | Administers network devices, addressing, VLANs, routing, firewall policies, DNS, and DHCP |
| Database Administrator | Operates database services, users, permissions, backups, recovery, and performance; business-data access requires an approved operational need |
| IT Technician | Handles assigned support tickets and approved endpoint-support tasks |
| HR Manager / HR Staff | Manages employee records and HR workflows according to assigned responsibility |
| Finance Manager / Finance Staff | Manages financial records, invoices, budgets, expenses, and approvals according to responsibility |
| Red Team Lead | Plans approved assessments, assigns engagement work, and reviews findings |
| Senior Security Consultant | Leads assigned assessments and reviews technical findings and deliverables |
| Red Team Member | Accesses only approved targets, test accounts, engagement records, and evidence |
| Blue Team Lead | Oversees monitoring, detection, incident handling, and defensive priorities |
| Blue Team Member | Accesses security telemetry, alerts, investigations, and remediation tasks required for defensive duties |

## 5. Initial application access matrix

This matrix expresses default access intent. Detailed permissions must be defined inside each application. `Assigned` and `Approved scope` require explicit assignment or approval.

| Resource | Employee | Management | IT | HR | Finance | Red Team | Blue Team |
|---|---|---|---|---|---|---|---|
| Employee Portal | Own | Limited / reports | Technical support | HR functions | Own | Own | Own |
| Employee Records | Own profile | Approved summaries / need | Technical only | Full within HR duties | None | Approved scope only | Incident need only |
| Finance System | None | Reports / approvals | Technical only | None | Full within Finance duties | None | None |
| Helpdesk | Submit / own | Oversight / own | Manage IT queue | Submit / own | Submit / own | Submit / assigned | Submit / assigned security tickets |
| Client & Engagements | None | Full oversight | Technical only | None | Approved billing fields | Assigned engagements | Incident context only |
| IT Assets | Assigned assets | Approved summary | Full technical management | Own assigned assets | Approved financial fields only | Approved test assets | Approved monitoring assets |
| Knowledge Base | Read published content | Read / approve designated content | Maintain IT content | Maintain HR content | Maintain Finance content | Read approved procedures | Maintain security procedures |
| Security Operations | Report an issue | Approved summary | Technical support as needed | None | None | Submit assigned findings only | Full operational access |
| Database Administration | None | None | Approved technical role | None | None | None | Monitoring metadata only when approved |
| Administrator Portal | None by default | Business approvals only | Assigned admin functions | HR application administration only | Finance application administration only | None by default | Security application administration only |

## 6. Infrastructure access principles

### Active Directory
- Use security groups aligned to job functions and resource access.
- Separate ordinary user accounts from privileged administrative accounts.
- Avoid placing departmental users in broad privileged groups.
- Apply Group Policy according to workstation and server roles.
- Review group membership and privileged access periodically.

### Network administration
- Restrict device-management interfaces to the designated management network and authorized administrators.
- Separate network administration from ordinary employee access.
- Record configuration changes and maintain backups of approved configurations.

### Database administration
- Limit DBA access to platform operations and approved maintenance.
- Use application service accounts with narrowly scoped database permissions.
- Do not use DBA credentials in web applications.
- Log administrative changes and backup/restore operations.

## 7. Approval workflows

Requests for access to sensitive resources must identify the requester, business reason, resource, required permission, duration, and approving owner.

Examples:
- HR record access: approval by the HR Manager or designated data owner.
- Finance record access: approval by the Finance Manager or designated data owner.
- Client engagement access: approval by the engagement owner and engagement lead.
- Infrastructure privilege: approval by the IT owner and documented administrative need.
- Red Team scope: written authorization, defined targets, methods, dates, and emergency contacts before testing begins.

Temporary access should expire automatically or be reviewed at the end of the approved period. Submitting a ticket must not automatically grant the requested access.

## 8. Audit requirements

Log at least:
- Login, logout, and authentication failures.
- Account creation, disabling, and role changes.
- Privilege and group membership changes.
- Access approvals and revocations.
- HR, Finance, client, and engagement record changes.
- Helpdesk assignment and status changes.
- Administrative actions and configuration changes.
- Security incident and investigation updates.
- Database administration actions.

Logs should record actor, action, target, timestamp, outcome, and relevant request or correlation ID. Do not log passwords, session tokens, or unnecessary sensitive record contents.

## 9. Implementation and testing status

This is an initial policy design. Refine it as department workflows, network architecture, Active Directory, and application data models are implemented. Test the rules with representative accounts for each role and verify both permitted and denied actions.
