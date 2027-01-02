# ACME Documentation Index

This index is the entry point for the ACME project documentation.

## Company and planning
- [Company Overview](Company-Overview.md) — company purpose, six departments, headcount, services, and three-floor allocation.
- [Business and Technical Requirements](Requirements.md) — department, application, infrastructure, and non-functional requirements.
- [Physical Office Layout](Physical-Office-Layout.md) — Floor 1, Floor 2, Floor 3, room purposes, and physical security.
- [Repository Review](Repository-Review.md) — corrections made to the previous live documentation baseline.
- [Roadmap](Roadmap.md) — learning sequence, implementation phases, exit criteria, and study routine.
- [Changelog](CHANGELOG.md) — history of documentation changes.

## Architecture and security
- [Network Architecture](Network-Architecture.md) — physical-to-logical mapping, network zones, traffic requirements, and open design decisions.
- [Active Directory Design](Active-Directory-Design.md) — domain naming, OUs, accounts, groups, and Group Policy planning.
- [Database Architecture](Database-Architecture.md) — data domains, ownership, service accounts, storage, and evidence metadata.
- [Access Control](Access-Control.md) — role definitions, application permissions, physical access, and evidence custody.
- [Security Policies](Security-Policies.md) — identity, physical, network, application, data, logging, and testing policies.
- [Incident Response Plan](Incident-Response-Plan.md) — incident roles, workflow, evidence handling, and closure.

## Applications
- [Internal Applications](Internal-Applications.md) — planned application inventory, workflows, authentication, and authorization.
- [Web Applications README](../Web-Applications/README.md) — source-code structure and development approach.

## Network lab
- [Network README](../Network/README.md) — Cisco Packet Tracer files, configurations, screenshots, diagrams, and backgrounds.
- [Backgrounds README](../Network/Backgrounds/README.md) — floor-plan assets and usage guidance.

## Source of truth
- `Company-Overview.md` is the source of truth for departments, headcount, and company identity.
- `Physical-Office-Layout.md` is the source of truth for the three-floor room allocation.
- `Network-Architecture.md` is the source of truth for logical zones and network design decisions.
- `Access-Control.md` is the source of truth for role and resource access intent.
- `Roadmap.md` is the source of truth for learning and implementation status.

When a decision changes, update all affected documents and the changelog in the same commit.
