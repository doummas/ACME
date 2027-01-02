# ACME Repository Review — Floor Plan and Documentation Audit

## Review scope

This review is based on the live Markdown files that could be opened from the public GitHub repository and the two floor-plan images uploaded in the conversation. The third-floor floor-plan image was not supplied, so Floor 3 is reviewed against the written requirements provided by the project owner rather than a visual drawing.

## Verified office layout

| Floor | Departments / rooms | Staff total |
|---|---|---:|
| Floor 1 | Management (4), HR (5), Finance (4), reception, meeting room, common area | 13 |
| Floor 2 | IT & Infrastructure (9), Blue Team / SOC (16), server room, network room | 25 |
| Floor 3 | Red Team (12), Research Lab, briefing room, Evidence Store | 12 |
| **Total** | **Six departments, three floors** | **50** |

## Review of uploaded Floor 1 image

The image is titled `FLOOR 1 | ADMINISTRATION` and shows 13 employee workstations:
- Four Management desks labeled MGT-01 through MGT-04.
- Five HR desks labeled HR-01 through HR-05, plus records cabinets.
- Four Finance desks labeled FIN-01 through FIN-04.
- Shared reception with a main entrance, a meeting room, employee common area, corridor, and stair access.

The headcount and department labels match the agreed organization. Physical access to HR records and Finance work areas should be restricted. Reception should remain the controlled visitor entry point.

## Review of uploaded Floor 2 image

The image is titled `FLOOR 2 | IT AND BLUE TEAM` and shows 25 employee workstations:
- Sixteen Blue Team / SOC desks labeled BLUE-01 through BLUE-16, with a SOC display wall.
- Nine IT & Infrastructure desks labeled IT-01 through IT-09.
- A restricted server room with Apps/AD, Files/DNS, Database, DMZ Web, SIEM/Logs, and Backup equipment groups.
- A restricted network room showing a firewall, edge router, core switches, and management network label.
- A corridor and UP/DOWN stair access.

The headcount is correct. The server room equipment groups are useful, but physical rack separation alone does not create separate security zones. The DMZ must remain logically separated even if its server is physically in the same room. The label “Mgmt network” refers to a logical network; a revised floor-plan drawing should label the physical device as a management switch, console, or patching equipment.

## Floor 3 requirements supplied by the project owner

Floor 3 is assigned to the 12-person Red Team and must include:
- Red Team office with 12 employee workstations.
- Research Lab for isolated target systems and controlled testing.
- Briefing room for engagement kickoff, scope review, and report readouts.
- Restricted Evidence Store for physical and digital assessment evidence.

The research lab must be isolated from normal enterprise systems by default. Evidence access must be limited to assigned engagement personnel and evidence custodians, with audit and chain-of-custody records. The briefing room must not provide automatic access to the research lab or Evidence Store.

## Live repository inconsistencies found

1. The live root `README.md` still contains an outdated seven-department table and older headcount. This conflicts with the current six-department, 50-person organization in `Company-Overview.md` and `Requirements.md`.
2. The live `Physical-Office-Layout.md` still defines a two-floor headquarters and places Red Team on Floor 2. This conflicts with the three-floor arrangement and uploaded Floor 1/Floor 2 images.
3. The live `Requirements.md` is aligned to six departments and 50 staff; it should be retained but expanded with the current three-floor and Floor 3 requirements.
4. The live `Access-Control.md`, `Internal-Applications.md`, `Network-Architecture.md`, `Active-Directory-Design.md`, `Database-Architecture.md`, `Security-Policies.md`, `Incident-Response-Plan.md`, and `Roadmap.md` have useful content. They need floor-aware updates where relevant, not wholesale replacement with unrelated designs.
5. The live `Network/README.md` describes the Packet Tracer workflow and correctly explains that backgrounds are decorative only. It should be updated to list three floor backgrounds and the separate Red Team Research and Evidence zones.
6. A raw file for `Documentation/Documentation-Index.md` and a raw file for `Network/Backgrounds/README.md` could not be retrieved during this review. The replacement files are provided as new files; verify the folder listing before assuming they already exist in GitHub.
7. The two floor-plan images were provided in this conversation. I could not verify that these exact image files are committed in the GitHub repository. Suggested repository filenames are `Floor-1-Administration.png` and `Floor-2-IT-Blue-Team.png`; the Floor 3 image remains to be created.

## Design issues and recommendations

- Keep physical floors separate from logical VLANs and security zones.
- Keep Floor 3 Red Team research targets isolated from normal enterprise networks.
- Create a distinct logical Evidence zone; physical proximity to the Red Team office is not enough.
- Restrict server room and network room access on Floor 2.
- Keep SOC displays private from corridors and visitors.
- Treat the DMZ as a logical security boundary, not simply a rack label.
- Treat the management network as a logical zone, not a physical rack appliance.
- Maintain separate physical floor plans and logical network diagrams.
- Do not finalize VLAN IDs, IP addresses, routing protocols, or firewall rules until the relevant networking topics have been studied and tested.

## Files updated in this review package

The package contains replacement versions of the README, Company Overview, Requirements, Access Control, Internal Applications, Physical Office Layout, Network Architecture, Security Policies, Roadmap, Changelog, Network README, and new documentation/background indexes. Existing Active Directory, Database Architecture, Incident Response, and Web Applications documents should be reviewed for the specified integration points before replacement; they are not copied into this package unless a floor-aware change is required.
