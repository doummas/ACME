ACME Corporation — Database Architecture
1. Purpose and status
This document defines the planned database architecture for ACME's internal applications. It is a design baseline; no database service should be considered deployed until installed, configured, secured, tested, and documented.
2. Data domains
The applications may store the following categories of synthetic data:
Data domain	Example records	Sensitivity
Employee	Synthetic employee profiles, departments, leave requests	High
Finance	Synthetic invoices, expenses, budgets	High
Client and engagement	Fictional clients, authorization references, scope, deliverable metadata	High
IT assets	Devices, software, assignments, maintenance	Medium
Helpdesk	Tickets, comments, assignments, status history	Medium to high
Security operations	Alerts, incident records, remediation references	High
Knowledge base	Published procedures and internal guides	Depends on content
Use synthetic records only. Do not import real client reports, personal information, credentials, or confidential business records.
3. Initial deployment approach
For the first lab implementation, one PostgreSQL server instance may host separate databases for individual applications. This keeps the deployment manageable while allowing permissions and data ownership to be separated.

Separate database servers or services can be considered later if isolation, resilience, performance, or operational requirements justify them.
4. Database access model
- Each application should use its own service account where practical.
- Application accounts receive only the database privileges they require.
- Applications must not connect using DBA or superuser credentials.
- Database administration is restricted to the Database Administrator and approved IT staff.
- Technical database access does not automatically grant routine access to HR, Finance, client, or security-record contents.
- Access to business data for troubleshooting must have a documented operational reason and approval where required.
5. Network placement
Database services belong in a restricted database network zone. Connections should be allowed only from approved application servers, management workstations, and backup/monitoring components as required.

Do not expose database ports to the public internet. The Database Administration Console, if implemented, belongs on a restricted administrative path and must not be a general employee application.
6. Data lifecycle and protection
- Define data ownership and retention for each application.
- Use synthetic records and minimum necessary fields.
- Back up database data and configuration.
- Encrypt backups where supported and protect access to them.
- Test restoration, not just backup creation.
- Log administrative changes and backup/restore operations.
- Avoid placing secrets in SQL scripts, source code, or Git history.
7. Database Administration Console
The planned console is for platform operations, not unrestricted browsing of all business data.

It may show:
- Database health and availability.
- Database accounts and permission configuration.
- Backup and restore status.
- Performance and capacity indicators.
- Maintenance records and administrative audit history.
Access is limited to the DBA and approved IT staff. Sensitive queries and data access should be logged according to policy.
8. Validation checklist
- [ ] Database service is installed and patched.
- [ ] Database network access is restricted.
- [ ] Separate application accounts are configured.
- [ ] Applications cannot use DBA credentials.
- [ ] Unauthorized application accounts cannot read other applications' databases.
- [ ] Backup and restore are tested.
- [ ] Administrative events are logged.
- [ ] Credentials and secrets are excluded from source control.