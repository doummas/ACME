# ACME Corporation — Database Architecture

## 1. Purpose and status

This document defines the planned database architecture for ACME's internal applications. It is a design baseline; no database service is deployed until installed, configured, secured, tested, and documented.

## 2. Data domains

| Data domain | Example synthetic records | Sensitivity |
|---|---|---|
| Employee | Employee profiles, departments, leave requests | High |
| Finance | Invoices, expenses, budgets | High |
| Client and engagement | Fictional clients, authorization references, scope, deliverable metadata | High |
| IT assets | Devices, software, assignments, maintenance | Medium |
| Helpdesk | Tickets, comments, assignments, status history | Medium to high |
| Security operations | Alerts, incident records, remediation references | High |
| Evidence metadata | Evidence IDs, engagement references, hashes, custody events, storage references | High |
| Knowledge base | Published procedures and internal guides | Depends on content |

Use synthetic records only. Do not import real personal information, client reports, credentials, or confidential business records.

## 3. Initial deployment approach

For the first lab implementation, one PostgreSQL server instance may host separate databases or schemas for individual applications. This keeps deployment manageable while allowing ownership and permissions to be separated. Separate database servers or services may be considered later if isolation, resilience, performance, or operational requirements justify them.

## 4. Data ownership and relationships

The logical data model should include relationships such as:
- Employee belongs to a department and may have assigned assets and tickets.
- Client has one or more engagements.
- Engagement has authorization, scope, team assignments, findings, deliverables, and evidence references.
- Incident has related alerts, affected assets, investigation notes, evidence references, and remediation tasks.
- Asset has an owner, location, lifecycle status, and maintenance history.

Create a proper entity-relationship diagram before implementing the final schema.

## 5. Database access model

- Each application should use its own service account where practical.
- Application accounts receive only the database privileges they require.
- Applications must not connect using DBA or superuser credentials.
- Database administration is restricted to the Database Administrator and approved IT staff.
- Technical database access does not automatically grant routine access to HR, Finance, client, engagement, incident, or evidence contents.
- Troubleshooting access to business data must have a documented operational reason and approval where required.

## 6. Network placement

Database services belong in a restricted database network zone. Connections should be allowed only from approved application servers, management workstations, and backup/monitoring components as required.

Do not expose database ports to the public internet. The Database Administration Console belongs on a restricted administrative path and must not be a general employee application.

## 7. Evidence storage distinction

Store evidence file contents in a restricted evidence repository or storage service. The application database should store only necessary metadata and references, such as evidence ID, engagement ID, collector, timestamp, hash, classification, storage location, custody events, and retention status. This avoids treating the general business database as an unrestricted evidence file store.

## 8. Data lifecycle and protection

- Define data owner, classification, and retention for each application.
- Use synthetic records and minimum necessary fields.
- Back up database data and configuration.
- Encrypt backups where supported and protect backup access.
- Test restoration, not just backup creation.
- Log administrative changes and backup/restore operations.
- Avoid placing secrets in SQL scripts, source code, or Git history.
- Document secure disposal of expired lab data.

## 9. Database Administration Console

The planned console is for platform operations, not unrestricted browsing of all business data. It is restricted to the DBA and specifically approved technical staff, with privileged actions logged.
