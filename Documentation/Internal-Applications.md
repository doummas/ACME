# ACME Corporation — Internal Applications

## 1. Purpose and architecture

This document defines the web applications planned for ACME Corporation. They support employee services, IT operations, business administration, client engagements, and security operations.

The applications will be built progressively. The initial implementation may use one Django project with separate application modules and shared identity, authorization, and audit components. Split services only when a clear technical or operational reason exists.

The `.test` hostnames below are illustrative names for a private lab DNS zone. They are not public production domains.

## 2. Application inventory

| Application | Example lab hostname | Main users | Purpose |
|---|---|---|---|
| Corporate Website | `www.acme.test` | External visitors in the simulation | Public company information and contact details |
| Employee Portal | `portal.acme.test` | All employees | Internal landing page and employee self-service |
| IT Helpdesk | `helpdesk.acme.test` | Employees, IT, approved responders | Tickets and service requests |
| Administrator Portal | `admin.acme.test` | Specifically authorized administrators | Restricted application and account administration |
| HR Management | `hr.acme.test` | HR and employee self-service | Employee records and HR workflows |
| Finance System | `finance.acme.test` | Finance and approved management | Budgets, expenses, invoices, and reports |
| Client & Engagement Management | `engagements.acme.test` | Management and assigned engagement staff | Clients, assessment scope, schedules, and deliverables |
| IT Asset Management | `assets.acme.test` | IT and approved asset owners | Hardware, software, and assignments |
| Internal Knowledge Base | `wiki.acme.test` | All employees; designated editors | Internal guides, procedures, and policies |
| Security Operations Portal | `soc.acme.test` | Blue Team and approved responders | Alerts, incidents, investigations, and remediation |
| Database Administration Console | `db-admin.acme.test` | DBA and approved IT staff | Database operations, backups, and monitoring |

The Corporate Website is the only application planned for public-facing access. Internal applications should remain on the internal network or be available only through an explicitly designed secure remote-access path. The Database Administration Console must be restricted to the management network or an approved administrative workstation; it must not be exposed as a general employee website.

## 3. Employee Portal

The Employee Portal is the internal entry point for staff.

Planned functions:
- Employee dashboard and personal profile.
- Company announcements.
- Employee directory with privacy restrictions.
- Links to applications the employee is authorized to use.
- View and submit helpdesk requests.
- HR self-service such as leave requests and permitted profile updates.
- Access to published internal documentation.

Employees should only be able to update fields the business permits them to manage. Changes to sensitive identity or employment information require an approved workflow.

## 4. IT Helpdesk and Service-Request System

The Helpdesk allows employees to request support and track progress.

### Ticket categories
- Hardware problems.
- Software installation or troubleshooting.
- Account and access requests.
- Network connectivity issues.
- New employee equipment requests.
- Shared-folder or application access requests.
- Security incident reports.
- Infrastructure change requests.

### Ticket workflow
1. Employee submits a category, description, priority, and permitted attachments.
2. The system assigns a unique ticket number and records the creation time.
3. The ticket enters the appropriate queue.
4. An authorized technician or responder accepts or assigns the ticket.
5. The assignee records updates and may request additional information.
6. The resolution and relevant actions are documented.
7. The ticket is closed according to the workflow; the history is retained.

### Ticket data
A ticket should record its identifier, requester, department, category, description, priority, status, assigned team, assignee, timestamps, comments, activity history, permitted attachments, and resolution.

Employees normally see only their own tickets. IT staff manage tickets in their queue. Security incident tickets are restricted to approved responders. Access requests must be approved by the relevant resource owner; submitting a ticket must not automatically grant access.

## 5. Administrator Portal

The Administrator Portal is a restricted management interface, not a general-purpose superuser page.

Planned functions:
- Manage application accounts and role assignments within the administrator's responsibility.
- Enable, disable, and review application accounts.
- Manage approved department and application settings.
- Review access requests and approval status.
- View administrative audit events.
- Review application health information.

Administrators have scoped responsibilities. A Finance application administrator must not automatically gain HR access, and an IT platform administrator must not automatically read all business records. High-impact operations should be logged and may require reauthentication or approval.

## 6. HR Management System

Planned functions:
- Employee records and department assignments.
- Recruitment records.
- Onboarding and offboarding workflows.
- Leave requests and approvals.
- Employee document management.
- Employee self-service for approved fields.

HR information is sensitive. Access is restricted to HR roles and explicitly approved business functions.

## 7. Finance System

Planned functions:
- Budgets and financial records.
- Expense submissions and approvals.
- Invoices and payment tracking.
- Financial reports for authorized management.

Access is limited to Finance and specifically approved management roles. Technical maintenance access does not automatically authorize viewing business records.

## 8. Client & Engagement Management

ACME needs a controlled system for managing client organizations and authorized assessment engagements. Management coordinates client relationships, engagement planning, approvals, schedules, and deliverables.

Planned functions:
- Client organization and contact records.
- Engagement creation and status tracking.
- Written authorization and Rules of Engagement references.
- Target scope, exclusions, dates, and emergency contacts.
- Assigned consultants and engagement responsibilities.
- Deliverable, report, and evidence references.
- Remediation follow-up and retest tracking.

Client and assessment data is confidential. Access is restricted to Management and staff assigned to the relevant engagement. Red Team members may access only approved scope and evidence. Finance may access billing-related fields where needed, not full technical assessment evidence.

## 9. IT Asset Management

Planned functions:
- Inventory of computers, laptops, servers, network devices, and software.
- Asset assignment to employees or departments.
- Purchase, warranty, and lifecycle data.
- Maintenance and repair history.
- Asset status and ownership.

## 10. Internal Knowledge Base

Planned functions:
- Employee guides and company procedures.
- IT support and troubleshooting instructions.
- Network and system documentation.
- Security policies and incident procedures.
- Approved engagement templates and reporting standards.

All employees may read published general documentation. Editing rights are assigned to designated content owners.

## 11. Security Operations Portal

Planned functions:
- Security incident reporting.
- Alert and incident tracking.
- Investigation notes and evidence references.
- Vulnerability and remediation tracking.
- Incident status and ownership.
- Security metrics and reports.

Blue Team members manage operational alerts and investigations. Red Team members may submit findings from approved engagements but do not receive unrestricted access to defensive alert data. Management receives approved summaries rather than unrestricted investigation details.

## 12. Database Administration Console

This is a restricted administrative interface for database platform operations, not a business-data browsing application.

Planned functions:
- Database health and availability.
- Database account and permission administration.
- Backup and restore status.
- Performance and capacity monitoring.
- Maintenance records and audit history.

Only the Database Administrator and specifically approved IT staff may use it. Administrative access does not imply routine permission to view application records.

## 13. Shared technical and security requirements

- Enforce authentication and authorization server-side.
- Use application roles and resource-level checks; do not rely on hidden UI elements.
- Keep internal applications private.
- Use TLS for deployed lab services when configured.
- Validate inputs and handle errors safely.
- Use separate, least-privileged database service accounts.
- Log privileged and security-sensitive actions without recording secrets.
- Use synthetic employee, client, and financial data.
- Add automated tests for permissions and important workflows.
- Keep vulnerable research copies isolated from the normal enterprise environment.

## 14. Development approach and status

A sensible initial order is Corporate Website, Employee Portal, Helpdesk, and Administrator Portal, followed by HR, Asset Management, Knowledge Base, Finance, Client & Engagement Management, Security Operations, and the Database Administration Console.

The application list is a plan. No application should be marked implemented until its code, tests, deployment notes, and documentation exist.
