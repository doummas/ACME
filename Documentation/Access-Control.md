# ACME Corporation — Access Control Model

## 1. Purpose and status

This document defines the initial role-based access-control model for ACME's internal infrastructure, applications, physical rooms, and assessment evidence. It is a design baseline; permissions must be implemented and tested at the application, identity, network, and physical-access layers.

Department membership alone does not grant access to every resource belonging to that department. Authorization depends on job responsibility, assigned records, approval, engagement scope, and operational need.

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
| Evidence custodian | Authorized person responsible for evidence intake, storage, release, and custody records |
| None | No routine access |

## 3. General principles

- Apply least privilege and separation of duties.
- Employees normally view their own profile and their own tickets or requests.
- Use separate privileged accounts for administrative tasks where practical.
- Grant access through managed groups and application roles rather than ad hoc exceptions wherever possible.
- Enforce authorization on the server, not merely by hiding user-interface controls.
- Record privileged actions, permission changes, approvals, and access to sensitive records.
- Review access when an employee changes role or leaves the company.
- Protect HR, Finance, client, engagement, security, and evidence data with explicit controls.
- Red Team access is limited by written Rules of Engagement, target scope, approved test accounts, and engagement dates.
- Blue Team access to business information is limited to an approved incident need.
- IT or DBA technical privileges do not automatically grant permission to read application data.
- Physical access to Floor 3 does not automatically grant access to the Research Lab or Evidence Store.

## 4. Role definitions

| Role | Access responsibility |
|---|---|
| Employee | Uses employee services, views own profile, submits and tracks own tickets, and reads published internal documentation |
| Director | Reviews company-level reports and approves designated business or engagement decisions; no automatic infrastructure administrator rights |
| Management staff | Performs approved operational oversight and accesses assigned business reports |
| IT Administrator / Systems Staff | Administers assigned servers, identity services, endpoints, and applications using privileged accounts |
| Network Administrator | Administers network devices, addressing, VLANs, routing, firewall policies, DNS, and DHCP |
| Database Administrator | Operates database services, users, permissions, backup, recovery, and performance; business-data access requires approved operational need |
| IT Technician | Handles assigned support tickets and approved endpoint-support tasks |
| HR Manager / HR Staff | Manages employee records and HR workflows according to assigned responsibility |
| Finance Manager / Finance Staff | Manages financial records, invoices, budgets, expenses, and approvals according to responsibility |
| Red Team Lead | Plans approved assessments, assigns engagement work, approves internal evidence handling, and reviews findings |
| Senior Security Consultant | Leads assigned assessments and reviews technical findings and deliverables |
| Red Team Member | Accesses only approved targets, test accounts, engagement records, and evidence |
| Blue Team Lead | Oversees monitoring, detection, incident handling, and defensive priorities |
| Blue Team Member | Accesses security telemetry, alerts, investigations, and remediation tasks required for defensive duties |
| Evidence Custodian | Manages evidence intake, storage, release, retention, and custody records; access is formally assigned |

## 5. Initial application access matrix

This matrix expresses default access intent. Detailed permissions must be defined inside each application. `Assigned`, `Approved scope`, and `Incident need` always require an explicit assignment or approval.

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
| Evidence Store | None | Approved engagement oversight only | Storage platform maintenance without routine content access | None | None | Assigned engagement evidence only | Incident need and explicit approval only |
| Administrator Portal | None by default | Business approvals only | Assigned admin functions | HR application administration only | Finance application administration only | None by default | Security application administration only |

## 6. Physical access model

| Area | Normal access | Conditions |
|---|---|---|
| Floor 1 reception / common area | Employees and escorted visitors | Visitors check in; no automatic access beyond public areas |
| Management offices | Management and approved visitors | Visitors escorted where appropriate |
| HR office / records cabinets | HR staff and explicitly approved personnel | Personnel records remain restricted |
| Finance office | Finance staff and explicitly approved personnel | Financial records remain restricted |
| Floor 2 IT office | IT staff and approved support personnel | Administrative access is role-limited |
| Blue Team / SOC | Blue Team and approved responders | Screens and incident information protected from visitors |
| Server room | Designated IT administrators | Restricted physical access and access logging |
| Network room | Network Administrator and approved IT staff | Restricted physical access and configuration change records |
| Floor 3 Red Team office | Red Team staff and approved visitors | Visitor escort and engagement confidentiality |
| Red Team Research Lab | Assigned Red Team personnel | Separate access control; isolated lab rules apply |
| Evidence Store | Evidence Custodian and personnel assigned to the relevant engagement | Log every intake, access, movement, release, and disposal |
| Floor 3 briefing room | Red Team and invited participants | No automatic access to adjacent lab or evidence areas |

## 7. Infrastructure access principles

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

### Red Team research
- Access to research targets must be limited to approved engagements or lab exercises.
- Research Lab connectivity must be isolated by default.
- Temporary exceptions require documented scope, owner, time window, and cleanup.

### Evidence handling
- Store evidence in the restricted Evidence Store or approved digital repository.
- Maintain chain-of-custody records.
- Grant access only to assigned engagement personnel and the designated custodian.
- Log evidence viewing, copying, export, movement, and disposal.

## 8. Approval workflows

Requests for access to sensitive resources must identify the requester, business reason, resource, required permission, duration, and approving owner.

Examples:
- HR record access: HR Manager or designated data owner.
- Finance record access: Finance Manager or designated data owner.
- Client engagement access: engagement owner and engagement lead.
- Infrastructure privilege: IT owner and documented administrative need.
- Red Team scope: written authorization, defined targets, methods, dates, exclusions, and emergency contacts before testing begins.
- Evidence release: engagement owner and Evidence Custodian according to the evidence-handling procedure.

Temporary access should expire automatically or be reviewed at the end of the approved period. Submitting a ticket must not automatically grant the requested access.

## 9. Audit requirements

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
- Evidence intake, access, movement, export, release, and disposal.
- Physical access to restricted rooms where the chosen lab system supports it.

Logs should record actor, action, target, timestamp, outcome, and relevant request or correlation ID. Do not log passwords, session tokens, or unnecessary sensitive record contents.

## 10. Implementation and testing status

This is an initial policy design. Refine it as department workflows, floor controls, network architecture, Active Directory, and application data models are implemented. Test both permitted and denied actions using representative accounts for each role.
