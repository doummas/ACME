ACME Corporation — Physical Office Layout
1. Purpose and status
This document describes a proposed physical layout for the fictional ACME headquarters. It is a planning aid for the office floor-plan background and the physical topology view in Cisco Packet Tracer. It is not a construction drawing and does not define final room dimensions or cabling routes.

The initial design uses one headquarters building with two floors. Additional office locations are not part of the current baseline.
2. Design principles
- Place departments in practical areas based on work requirements and confidentiality.
- Keep visitor and meeting spaces separate from restricted technical areas.
- Restrict physical access to server and network rooms.
- Provide a suitable operational area for the Blue Team / SOC.
- Keep Red Team research equipment in a controlled lab area.
- Treat physical room separation and logical network segmentation as different controls.
3. Proposed floor allocation
Floor 1 — Administration and business operations
Area	Main users / purpose	Planned seats
Management offices	Director and management staff	4
HR office	HR staff	5
Finance office	Finance staff	4
Reception / waiting area	Visitors and contractors	Shared
Meeting / briefing room	Internal meetings and client engagement briefings	Shared
Employee common area	Breaks and informal collaboration	Shared
Department workstations		13
Floor 2 — Technical and security operations
Area	Main users / purpose	Planned seats
IT & Infrastructure office	Systems, network, support, and database staff	9
Red Team office / lab	Authorized assessment planning and lab work	12
Blue Team / SOC	Monitoring, alert triage, and incident response	16
Server room	Restricted server and storage equipment	No normal employee seating
Network room / rack area	Restricted network equipment and cabling termination	No normal employee seating
Department workstations		37
The workstation totals match the planned department headcounts: 13 on Floor 1 and 37 on Floor 2, for 50 employees overall.
4. Physical security considerations
- Visitors should enter through reception and be escorted into restricted areas.
- Server and network rooms should use restricted physical access.
- Equipment should be inventoried and assigned to owners.
- Red Team lab systems should be physically or logically controlled to prevent accidental connection to normal business systems.
- SOC screens and incident information should not be visible to unauthorized visitors.
- Protect paper records and removable media as well as digital systems.
5. Physical layout versus network segmentation
A separate office does not automatically create a separate network. Network separation must be implemented through switches, VLANs, routing, firewall rules, wireless configuration, and access-control policies.

For example, HR and Finance may occupy separate offices on the same floor, but their workstations must still be placed in the intended logical network segments. Conversely, members of one department may be in different rooms while remaining in the same approved network segment.
6. Packet Tracer representation
The physical floor-plan image can be used as a visual background if the Packet Tracer version supports background images. Place actual Packet Tracer devices and links over the relevant rooms. The image itself does not represent working switches, routers, access points, or cables.

Create separate diagrams where necessary:
- Physical floor plan.
- Logical network topology.
- Network rack / server-room layout.
7. Open decisions
- Exact room dimensions and building shape.
- Number and location of meeting rooms.
- Number of printers and wireless access points.
- Cable pathways and network outlets.
- Physical access-control mechanism.
- Whether a separate visitor or training area is required.
These decisions can be refined when the physical floor-plan background and device inventory are prepared.