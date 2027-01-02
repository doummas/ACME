# ACME Web Applications

This directory will contain the source code for ACME's corporate website and internal applications.

## Planned applications

- `Corporate-Website/` — simulated public company website.
- `Employee-Portal/` — internal employee dashboard and self-service.
- `Helpdesk/` — tickets and service requests.
- `Admin-Portal/` — restricted application administration.
- `HR-System/` — employee records and HR workflows.
- `Finance-System/` — financial operations.
- `Client-Engagement-Management/` — clients, authorized assessment engagements, scopes, and deliverables.
- `Asset-Management/` — hardware and software inventory.
- `Knowledge-Base/` — internal guides and procedures.
- `Security-Operations-Portal/` — alerts, incidents, investigations, and remediation.

The Database Administration Console is planned as a restricted administrative interface and may be maintained outside this directory depending on the final architecture.

## Development approach

The first implementation may be a single Django project with separate apps/modules and shared authentication and authorization components. Keep the design modular, but do not split the system into separate services until there is a clear reason.

## Requirements

- Use synthetic employee and client data.
- Enforce authorization on the server.
- Keep sensitive applications internal.
- Log privileged and security-sensitive actions.
- Do not put credentials, tokens, or private keys in source control.
- Add tests and documentation for each application.
- Keep intentionally vulnerable research copies isolated from the normal enterprise lab.

See [Internal Applications](../Documentation/Internal-Applications.md) and [Access Control](../Documentation/Access-Control.md) for the requirements.

No application in this directory should be considered implemented until its code, tests, and documentation exist.
