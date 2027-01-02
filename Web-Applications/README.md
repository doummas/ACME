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

The Database Administration Console is a restricted administrative interface and may be maintained outside this directory depending on the final architecture. The digital evidence repository is a restricted storage service, not a general employee file-sharing site.

## Development approach

The first implementation may be a single Django project with separate apps/modules and shared authentication, authorization, and audit components. Keep the design modular, but do not split the system into separate services until there is a clear reason.

## Requirements

- Use synthetic employee and client data.
- Enforce authorization on the server.
- Keep internal applications private.
- Log privileged and security-sensitive actions.
- Protect engagement evidence with explicit assignment, encryption where supported, and chain-of-custody records.
- Do not put credentials, tokens, or private keys in source control.
- Add tests and documentation for each application.
- Keep intentionally vulnerable research copies isolated from the normal enterprise lab.

See [Internal Applications](../Documentation/Internal-Applications.md), [Access Control](../Documentation/Access-Control.md), and [Network Architecture](../Documentation/Network-Architecture.md) for requirements.

No application in this directory should be considered implemented until its code, tests, deployment notes, and documentation exist.
