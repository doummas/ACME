ACME Web Applications
This directory will contain source code for ACME's corporate website and internal applications. The applications are planned and must not be described as implemented until their code, tests, and documentation exist.
Planned applications
- Corporate-Website/ — simulated public company website.
- Employee-Portal/ — internal employee dashboard and self-service.
- Helpdesk/ — tickets and service requests.
- Admin-Portal/ — restricted application administration.
- HR-System/ — employee records and HR workflows.
- Finance-System/ — financial operations.
- Client-Engagement-Management/ — clients, authorized assessment engagements, scopes, and deliverables.
- Asset-Management/ — hardware and software inventory.
- Knowledge-Base/ — internal guides and procedures.
- Security-Operations-Portal/ — alerts, incidents, investigations, and remediation.
The Database Administration Console is a restricted administrative interface. It may be maintained outside this directory depending on the final architecture.
Development approach
The first implementation may be a single Django project with separate application modules and shared authentication, authorization, audit, and common UI components. Keep the design modular, but do not split it into separate services until there is a clear technical or operational reason.
Shared requirements
- Use synthetic employee and client data.
- Enforce authorization on the server for every sensitive operation.
- Keep internal applications on the private lab network.
- Log privileged and security-sensitive actions without recording secrets.
- Use separate, least-privileged database service accounts.
- Do not put credentials, tokens, or private keys in source control.
- Add tests and documentation for each application.
- Keep intentionally vulnerable research copies isolated from the normal enterprise lab.
- Define data ownership and access rules before implementing workflows.
Recommended initial development order
1. Corporate Website.
2. Employee Portal.
3. Helpdesk and Service Requests.
4. Administrator Portal.
5. HR Management.
6. IT Asset Management.
7. Internal Knowledge Base.
8. Finance System.
9. Client & Engagement Management.
10. Security Operations Portal.
The Database Administration Console and identity integration should follow once the database and identity architecture are understood.

See [Internal Applications](../Documentation/Internal-Applications.md), [Access Control](../Documentation/Access-Control.md), and [Requirements](../Documentation/Requirements.md) for the specifications.