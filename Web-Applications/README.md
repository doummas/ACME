# ACME Web Applications

This directory will contain the source code for ACME's simulated corporate website and internal applications. Applications are planned and must not be described as implemented until code, tests, deployment notes, and documentation exist.

## Current state

`Corporate-Website/` contains a static HTML/CSS prototype. It has no backend: the login and contact forms do not work and must not receive real data. The other applications are planned.

## Planned applications

- `Corporate-Website/` — simulated public company website.
- `Employee-Portal/` — internal employee dashboard and self-service.
- `Helpdesk/` — tickets and service requests.
- `Admin-Portal/` — restricted application administration.
- `HR-System/` — employee records and HR workflows.
- `Finance-System/` — financial operations.
- `Client-Engagement-Management/` — clients, authorized engagements, scope, and deliverables.
- `Asset-Management/` — hardware and software inventory.
- `Knowledge-Base/` — internal guides and procedures.
- `Security-Operations-Portal/` — alerts, incidents, investigations, and remediation.

The Database Administration Console is a restricted administrative interface and may be maintained outside this directory depending on the final architecture. The digital evidence repository is a restricted storage service, not a general employee file-sharing site.

## Development approach

The first implementation may be a single Django project with separate apps/modules and shared authentication, authorization, auditing, and common UI components. Keep the design modular, but do not split it into separate services until there is a clear technical or operational reason.

## Shared requirements

- Use synthetic employee, client, and business data.
- Enforce authorization on the server.
- Keep internal applications private.
- Log privileged and security-sensitive actions.
- Protect engagement evidence with explicit assignment, integrity controls, and custody records.
- Do not put credentials, tokens, or private keys in source control.
- Add tests and documentation for each application.
- Keep intentionally vulnerable research copies isolated from the normal enterprise lab.

See [Internal Applications](../Documentation/Internal-Applications.md), [Access Control](../Documentation/Access-Control.md), and [Network Architecture](../Documentation/Network-Architecture.md) for requirements.
