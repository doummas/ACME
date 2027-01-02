# ACME Corporation — Access Control Model

## 1. Purpose and status

This document defines the proposed role-based access-control model for ACME's internal infrastructure and applications. It is a design baseline; permissions must be implemented and tested at the application, identity, host, and network layers.

Department membership does not automatically grant access to every resource associated with that department. Authorization depends on job responsibility, record ownership, assignment, approval, and operational need.

## 2. Permission terminology

| Term | Meaning |
|---|---|
| Full | Manage the resource's business records and normal workflows within the role's responsibility |
| Limited | Access specified records, fields, or functions only |
| Own | Access the user's own profile, submissions, or assigned information |
| Read-only | View permitted information without changing it |
| Technical | Maintain a platform or service; does not automatically grant access to business-record contents |
| Request | Submit a request that must be reviewed and approved by the resource owner |
| Assigned | Access only records, tickets, or engagements assigned to the user |
| Approved scope | Access only assets, accounts, evidence, and dates explicitly authorized for an assessment |
| Incident need | Access only information required for an approved security investigation |
| None | No routine access |

## 3. General principles

- Apply least privilege and separation of duties.
- Employees normally view their own profile, tickets, and requests.
- Use separate privileged accounts for administrative work where practical.
- Grant access through managed groups and application roles rather than ad hoc exceptions.
- Enforce authorization on the server, not merely by hiding interface controls.
- Record privileged actions, permission changes, approvals, and access to sensitive records.
- Review access when an employee changes role or leaves the company.
- Protect HR, Finance, client, engagement, incident, and evidence data with explicit controls.
- Red Team access is limited by written authorization, Rules of Engagement, target scope, approved test accounts, and engagement dates.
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
| Evidence Custodian | Controls evidence intake, storage, transfer, access logs, retention, and disposal; this is a designated duty, not automatic access for all Red Team members |

## 5. Application access intent

The following is a high-level default. Each application must define its own detailed permission rules.

| Resource | Employee | Management | IT | HR | Finance | Red Team | Blue Team |
|---|---|---|---|---|---|---|---|
| Employee Portal | Own | Limited / reports | Technical support | HR functions | Own | Own | Own |
| Employee records | Own profile | Approved summary | Technical / limited | Full, role-based | None | None by default | Incident need only |
| Finance system | None | Approved reports | Technical support | None | Full, role-based | None | None by default |
| Helpdesk | Submit / own | Submit / approved reporting | Manage assigned queues | Submit / assigned HR tickets | Submit / assigned finance tickets | Submit / assigned lab tickets | Security tickets / assigned incidents |
| Client & engagement records | None | Manage and approve | Technical support only | None | Financial fields only as required | Assigned engagements | Incident need only |
| Asset inventory | Own assigned assets | Approved reports | Manage technical inventory | Own assigned assets where needed | None | Assigned test assets | View assets needed for incident response |
| Security Operations Portal | Report an issue | Approved summaries | Technical support by assignment | None | None | Exercise context only when approved | Full operational access by role |
| Research Lab | None | No routine access | Approved technical support | None | None | Approved scope | Monitoring access only where configured |
| Evidence Store | None | Approved business summary only | Storage maintenance without routine content access | None | None | Assigned evidence only | Incident-approved evidence access |
| Database administration | None | No routine access | DBA / approved IT operations | None | None | None | Approved incident support only |
| Knowledge Base | Read published content | Read / approve designated content | Maintain IT content | Maintain HR content | Maintain Finance content | Read approved procedures | Maintain security procedures |
| Administrator Portal | None | Business approvals only | Assigned admin functions | HR application admin only | Finance application admin only | None by default | Security application admin only |

The Employee column is the baseline for every staff member; department columns add role-based access.

## 6. Physical access model

| Area | Expected access |
|---|---|
| Reception / common area | Employees and visitors; visitor check-in applies |
| Management offices | Management and approved visitors |
| HR office | Authorized HR staff and approved support personnel |
| Finance office | Authorized Finance staff and approved support personnel |
| IT office | IT staff and approved personnel |
| Blue Team / SOC | Blue Team and explicitly approved support personnel |
| Server room | Designated IT administrators and approved escorts |
| Network room | Network Administrator and designated IT personnel |
| Red Team office | Red Team members and approved visitors |
| Research Lab | Assigned Red Team personnel and explicitly approved lab support |
| Briefing room | Participants for the scheduled meeting |
| Evidence Store | Assigned engagement personnel and designated Evidence Custodian |

Access to the Red Team office does not automatically grant access to the Research Lab or Evidence Store.

## 7. Evidence access and chain of custody

For each evidence item, record:
- Unique evidence identifier.
- Related engagement and approved scope.
- Collector and collection timestamp.
- Source system or media description.
- Cryptographic hash where applicable.
- Storage location and classification.
- Every access, copy, transfer, and integrity check.
- Retention deadline and approved disposal record.

Preserve originals where appropriate and conduct analysis on controlled copies. Do not store real client evidence in this educational repository.

The Evidence Custodian must not be the person who collected the item.

Open decisions: name the custodian and a backup (department to be chosen), and decide where Blue Team incident evidence is stored.

## 8. Administrative access controls

- Use separate standard and privileged accounts.
- Do not use Domain Admin accounts for routine work or application services.
- Keep network administration, domain administration, database administration, and business approval separate where practical.
- Require approval for sensitive role or permission changes.
- Log administrator actions and regularly review privileged group membership.

## 9. Review and testing

Test each application with representative accounts from different departments. Verify both allowed and denied actions, including object-level access, administrative functions, exports, attachments, and workflow approvals. A permission is not complete until its expected behavior has been tested and documented.
