<<<<<<< HEAD
# ACME Corporation — Access Control Model

## 1. Purpose

This document defines the initial role-based access-control (RBAC) model for ACME's internal infrastructure and applications. It is a design baseline; permissions must be implemented and tested at the application and infrastructure layers.

ACME must not treat department membership as permission to access every resource belonging to that department. Authorization is based on job responsibility, assigned records, approval, and operational need.

## 2. Permission terminology

| Term | Meaning |
|---|---|
| Full | Manage the resource's business records and normal workflows within the role's responsibility |
| Limited | Access only specified fields, records, or functions |
| Own | Access the user's own profile, submissions, and assigned information |
| Read-only | View permitted information without changing it |
| Technical | Maintain the platform or service; does not grant automatic access to business-record contents |
| Request | Submit a request that must be reviewed and approved by the resource owner |
| Assigned | Access only records, tickets, or engagements assigned to the user |
| Approved scope | Access only the assets, accounts, evidence, and dates explicitly authorized for an assessment |
| Incident need | Access only information required for an approved security investigation |
| None | No routine access |

## 3. General principles

- Apply least privilege and separation of duties.
- Employees can normally view their own profile and their own tickets or requests.
- Use separate privileged accounts for administrative tasks where practical.
- Grant access through managed groups and application roles, not ad hoc individual exceptions wherever possible.
- Every sensitive operation must be authorized by the server, not merely hidden in the user interface.
- Record privileged actions, permission changes, approvals, and access to sensitive records.
- Review access when an employee changes role or leaves the company.
- HR, Finance, client, engagement, and security data require explicit access controls.
- Red Team access is limited by written rules of engagement, target scope, approved test accounts, and engagement dates.
- Blue Team access to business information is limited to an approved incident need.
- IT or DBA technical privileges do not automatically grant permission to read application data.

## 4. Role definitions

| Role | Access responsibility |
|---|---|
| Employee | Uses employee services, views own profile, submits and tracks own tickets, and reads published internal documentation |
| Director | Reviews company-level reports and approves designated business or engagement decisions; no automatic infrastructure administrator rights |
| Management staff | Performs approved operational oversight and accesses assigned business reports |
| IT Administrator / Systems Staff | Administers assigned servers, identity services, endpoints, and applications using privileged accounts |
| Network Administrator | Administers network devices, IP addressing, VLANs, routing, firewall policies, DNS, and DHCP |
| Database Administrator | Operates database services, users, permissions, backup, recovery, and performance; business-data access requires an approved operational need |
| IT Technician | Handles assigned support tickets and approved endpoint-support tasks |
| HR Manager / HR Staff | Manages employee records and HR workflows according to assigned responsibility |
| Finance Manager / Finance Staff | Manages financial records, invoices, budgets, expenses, and approvals according to responsibility |
| Red Team Lead | Plans approved assessments, assigns engagement work, and reviews findings |
| Senior Security Consultant | Leads assigned assessments and reviews technical findings and deliverables |
| Red Team Member | Accesses only approved targets, test accounts, engagement records, and evidence |
| Blue Team Lead | Oversees monitoring, detection, incident handling, and defensive priorities |
| Blue Team Member | Accesses security telemetry, alerts, investigations, and remediation tasks required for defensive duties |

## 5. Initial application access matrix

This matrix expresses default access intent. More detailed permissions must be defined inside each application. `Assigned` and `Approved scope` always require an explicit assignment or approval.

| Resource | Employee | Management | IT | HR | Finance | Red Team | Blue Team |
|---|---|---|---|---|---|---|---|
| Employee Portal | Own | Limited / reports | Technical support | HR functions | Own | Own | Own |
| Employee Records | Own profile | Approved summaries / need | Technical only | Full | None | Approved scope only | Incident need only |
| Finance System | None | Reports / approvals | Technical only | None | Full | None | None |
| Helpdesk | Submit / own | Oversight | Manage IT queue | Submit / own | Submit / own | Submit / assigned | Submit / assigned security tickets |
| Client & Engagements | None | Full oversight | Technical only | None | Approved billing fields | Assigned engagements | Incident context only |
| IT Assets | Assigned assets | Approved summary | Full technical management | Own assigned assets | None | Approved test assets | Approved monitoring assets |
| Knowledge Base | Read published content | Read / approve designated content | Maintain IT content | Maintain HR content | Maintain Finance content | Read approved procedures | Maintain security procedures |
| Security Operations | Report an issue | Summary / approved oversight | Technical support as needed | None | None | Submit assigned findings only | Full operational access |
| Database Administration | None | None | Approved technical role | None | None | None | Monitoring metadata only when approved |
| Administrator Portal | None | Business approvals only | Assigned admin functions | HR application admin only | Finance application admin only | None by default | Security application admin only |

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

Temporary access should expire automatically or be reviewed at the end of the approved period.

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

Logs should record actor, action, target, timestamp, outcome, and relevant request or correlation ID. Do not put passwords, session tokens, or unnecessary sensitive record contents in logs.

## 9. Review and implementation status

This is the initial policy design. It must be refined when the department workflows, network architecture, Active Directory structure, and application data models are implemented. All access rules must be tested with representative accounts for each role.
=======
## 🔐 Role-Based Access Control (RBAC) Matrix

| Resource | Management | HR | Finance | IT | Sales | Red Team | Blue Team |
|---|---|---|---|---|---|---|---|
| Employee records | Limited | Full | None | Limited | None | Request | Necessary |
| Financial system | Read | None | Full | Technical | None | None | None |
| Helpdesk | Submit | Submit | Submit | Full | Submit | Submit | Necessary |
| Customer system | Read | None | Limited | Technical | Limited | None | Necessary |

### Access Level Definitions
* **`Full`:** Complete read, write, administrative, and operational control over the resource.
* **`Limited`:** Restricted read/write access scoped strictly to job-specific records or fields.
* **`Technical`:** Backend infrastructure, maintenance, and integration access without business-data modification rights.
* **`Read`:** Read-only access to reports and records, with no changes.
* **`Submit`:** Ability to create and track standard user tickets or requests.
* **`Request`:** No standing access; requires formal, time-bound approval (e.g., JIT/PAM or scoped RoE authorization).
* **`Necessary`:** Read/audit access granted strictly on a need-to-know basis for active incident response or investigations.
* **`None`:** Explicitly denied access.
>>>>>>> 822b8d94ff95be9a26bb70d1d5484e1b72363908
