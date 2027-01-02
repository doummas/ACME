# ACME Corporation — Internal Applications

## 1. Purpose and architecture

This document defines the applications planned for ACME. They support employee services, IT operations, management, finance, client engagements, and security operations.

The applications will be built progressively. The first implementation may use one Django project with separate application modules and shared identity, authorization, audit, and common UI components. Do not split them into microservices until there is a clear technical or operational reason.

The `.test` hostnames below are illustrative names for a private lab DNS zone. They are not public production domains.

## 2. Application inventory

| Application | Example lab hostname | Main users | Purpose |
|---|---|---|---|
| Corporate Website | `www.acme.test` | External visitors in the simulation | Public company information and contact details |
| Employee Portal | `portal.acme.test` | All employees | Internal landing page and employee self-service |
| IT Helpdesk | `helpdesk.acme.test` | Employees, IT, approved responders | Tickets and service requests |
| Administrator Portal | `admin.acme.test` | Specifically authorized administrators | Restricted application and account administration |
| HR Management | `hr.acme.test` | HR and employee self-service | Employee records and HR workflows |
| Finance System | `finance.acme.test` | Finance and approved Management | Budgets, expenses, invoices, and reports |
| Client & Engagement Management | `engagements.acme.test` | Management and assigned engagement staff | Clients, authorization, scope, schedules, and deliverables |
| IT Asset Management | `assets.acme.test` | IT and approved asset owners | Hardware, software, assignment, and maintenance |
| Internal Knowledge Base | `wiki.acme.test` | All employees; designated editors | Internal guides, procedures, and policies |
| Security Operations Portal | `soc.acme.test` | Blue Team and approved responders | Alerts, incidents, investigations, and remediation |
| Database Administration Console | `db-admin.acme.test` | DBA and approved IT staff | Database operations, backups, and monitoring |

The Corporate Website is the only application planned for public-facing access. It must not host or link to the employee login; sign-in belongs to the internal Employee Portal. Internal applications remain on the internal network or use a separately designed secure remote-access path. The Database Administration Console must be restricted to a management network or approved administrative workstation.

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

Employees may update only the fields they are authorized to manage. Sensitive employment or identity changes require an approved workflow.

## 4. IT Helpdesk and service requests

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
6. Resolution and relevant actions are documented.
7. The ticket is closed according to workflow; history is retained.

Employees normally see only their own tickets. IT staff manage tickets in their queue. Security incident tickets are restricted to approved responders. Access requests must be approved by the relevant resource owner; submitting a ticket must not automatically grant access.

## 5. Administrator Portal

The Administrator Portal is restricted to specifically authorized personnel.

Planned functions:
- Application user and role management.
- Account status and lifecycle administration.
- Permission and group mapping review.
- Configuration management for approved application settings.
- Administrative audit history.
- Access review workflows.

It must not become a universal superuser interface. Separate roles should be used for application administration, identity administration, network administration, and database operations.

## 6. HR Management

Planned functions:
- Synthetic employee records.
- Department and job-role assignments.
- Recruitment and onboarding records.
- Offboarding and account lifecycle requests.
- Leave requests and approvals.
- Restricted employee document references.

HR staff manage HR workflows. IT implements technical account provisioning and deprovisioning through an approved process.

## 7. Finance System

Planned functions:
- Synthetic budgets and cost centers.
- Invoices and expenses.
- Approval workflows.
- Financial reports.
- Engagement billing references where required.

Financial records are limited to authorized Finance roles and specifically approved Management access. Technical administrators do not receive automatic business-data access.

## 8. Client & Engagement Management

This application supports the cybersecurity services workflow. It is managed by Management and used by assigned engagement staff.

Planned records:
- Fictional client organizations and contacts.
- Written authorization references.
- Rules of Engagement.
- Approved targets, exclusions, test accounts, dates, and test windows.
- Assigned team members.
- Engagement status and milestones.
- Findings and remediation status.
- Report and deliverable references.

Red Team members can access only their assigned engagements. Management can approve the business and authorization process without automatically receiving unrestricted technical evidence.

## 9. IT Asset Management

Planned functions:
- Hardware and network-device inventory.
- Software and license inventory.
- Device ownership and assignment.
- Maintenance and lifecycle records.
- Location and floor references.
- Asset criticality and support status.

## 10. Internal Knowledge Base

Planned functions:
- Employee guides.
- IT procedures.
- Network and system documentation.
- Security policies.
- Troubleshooting instructions.
- Approved lessons learned.

Only designated editors may publish or modify official procedures.

## 11. Security Operations Portal

Planned functions:
- Security alert tracking.
- Incident records and timelines.
- Investigation assignments.
- Evidence references.
- Containment and remediation tasks.
- Detection notes and lessons learned.

Blue Team access is based on operational role. Access to business records or Evidence Store contents requires a documented incident need and approval where required.

## 12. Database Administration Console

The console is a restricted technical interface for the Database Administrator and approved IT staff. It supports database health, users, permissions, backups, restoration, and performance. It must not provide unrestricted browsing of all business records by default.

## 13. Authentication, authorization, and audit

- Begin with application-level authentication during early development.
- Integrate with Active Directory or an appropriate identity provider after the directory environment is operational.
- Enforce authorization server-side for every sensitive operation.
- Use role-based access plus record ownership, assignment, approval, and scope checks.
- Protect sessions and use TLS for deployed lab services.
- Log sensitive actions without recording passwords, tokens, or unnecessary personal data.
- Test with accounts from different departments and verify both allowed and denied behavior.

## 14. Evidence and file handling

Raw assessment evidence should reside in a restricted evidence repository or storage service, not a general employee file share. The applications may store evidence metadata and references: engagement ID, evidence ID, collector, time, hash, classification, location, and custody events.

## 15. Development order

1. Corporate Website.
2. Employee Portal.
3. IT Helpdesk.
4. Administrator Portal.
5. HR Management.
6. Finance System.
7. Client & Engagement Management.
8. IT Asset Management.
9. Internal Knowledge Base.
10. Security Operations Portal.
11. Database Administration Console.

No application should be marked implemented until code, tests, deployment notes, and documentation exist.
