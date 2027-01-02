# ACME Corporation — Physical Office Layout

## 1. Purpose and status

This document defines the proposed physical arrangement of ACME Corporation's simulated headquarters in New York, USA. It is intended to guide the three office floor-plan backgrounds and the physical view in Cisco Packet Tracer. It is not a construction drawing and does not define final room dimensions, building code requirements, or cable routes.

The headquarters has **three floors** and **six departments**. The floor allocation totals 50 planned employees:

| Floor | Purpose | Department headcount |
|---|---|---:|
| Floor 1 | Administration | 13 |
| Floor 2 | IT and Blue Team operations | 25 |
| Floor 3 | Red Team operations and research | 12 |
| **Total** | | **50** |

Floor 1 and Floor 2 have been supplied as visual floor-plan references. Floor 3 is specified below; its final floor-plan image remains to be produced.

## 2. Design principles

- Separate visitor/public areas from staff-only and restricted work areas.
- Place departments according to their operational needs and confidentiality requirements.
- Restrict physical access to server, network, research, and evidence-storage rooms.
- Keep the Blue Team SOC information away from visitor sightlines.
- Isolate Red Team research equipment from normal business systems.
- Maintain an evidence-handling process for physical and digital assessment material.
- Remember that room separation does not create network separation; logical segmentation must be implemented separately.

## 3. Floor 1 — Administration (13 employees)

The supplied Floor 1 image shows the Administration floor with the main entrance at the bottom, a central corridor, and a staircase marked UP.

| Area | Planned users / purpose | Seats / count |
|---|---|---:|
| Management offices | Director and management staff | 4 |
| HR office | HR staff; includes restricted records cabinets | 5 |
| Finance office | Finance staff | 4 |
| Reception | Main entrance, visitor check-in, reception desk | Shared |
| Meeting room | Internal meetings and client engagement briefings | Shared |
| Employee common area | Breaks and informal collaboration | Shared |
| Corridor and staircase | Circulation between rooms and floors | Not workstations |
| **Department workstations** | Management + HR + Finance | **13** |

### Floor 1 review notes

- The image's workstation labels match the approved department headcounts: MGT-01 to MGT-04, HR-01 to HR-05, and FIN-01 to FIN-04.
- HR records cabinets are appropriate for the personnel-record function; they should be locked and access-controlled.
- Reception is the visitor entry point. Visitors should not be able to walk directly into HR, Finance, or other restricted areas.
- The meeting room is shared space. Client visitors should be escorted and should not receive access to internal work areas by default.
- The employee common area is not a separate department or network segment by itself.

## 4. Floor 2 — IT and Blue Team (25 employees)

The supplied Floor 2 image shows the IT and Blue Team floor. It contains two staff areas, a restricted server room, a restricted network room, a central corridor, and an UP/DOWN stairwell.

| Area | Planned users / purpose | Seats / count |
|---|---|---:|
| IT & Infrastructure office | Network, systems, endpoint, database, and support staff | 9 |
| Blue Team / SOC | Monitoring, alert triage, investigation, and incident response | 16 |
| Server room | Restricted compute, storage, and service racks | No normal employee seating |
| Network room | Restricted firewall, router, switching, and cabling equipment | No normal employee seating |
| Corridor and stairs | Circulation between rooms and floors | Not workstations |
| **Department workstations** | IT + Blue Team | **25** |

### Server room equipment groups shown in the image

- Applications / Active Directory.
- Files / DNS.
- Database.
- DMZ web services.
- SIEM / logs.
- Backup.

These labels describe service or equipment groups, not automatically separate physical security zones. The services must still be separated logically through VLANs, routing, firewall policy, host controls, and access permissions. A DMZ service may be physically hosted in the same secured server room while remaining in a separate network zone.

### Network room equipment shown in the image

- Firewall.
- Edge router.
- Core switches.
- Management network connectivity.

**Diagram correction to consider:** “Management network” is a logical network, not a physical rack appliance. In a revised drawing, label the physical item as a management switch, management console, or management patching/rack equipment, and document the management network as a logical zone separately.

### Floor 2 review notes

- The image shows 16 Blue Team workstations and 9 IT workstations, matching the 25-person floor allocation.
- The Blue Team SOC wall should be positioned so visitors and people in the corridor cannot see incident details.
- The server room and network room should have restricted physical access and environmental controls appropriate to the lab.
- Keep rack labels readable and maintain a device inventory, power plan, and backup plan as the lab grows.

## 5. Floor 3 — Red Team (12 employees)

Floor 3 is reserved for the Red Team and its controlled assessment work. It must contain the following distinct spaces:

| Area | Purpose | Planned seats / count |
|---|---|---:|
| Red Team office / workstation area | Daily work for Red Team members, including the Red Team Lead and Senior Security Consultant | 12 |
| Research lab | Isolated test systems, lab workstations, virtual targets, and controlled equipment | Shared lab space; not additional headcount |
| Briefing room | Engagement kickoff, scope review, internal briefings, and report readouts | Shared meeting space |
| Evidence store | Restricted physical storage for approved media and assessment evidence | No normal employee seating |
| Corridor / stair access | Circulation to the floor | Not workstations |
| **Department workstations** | Red Team | **12** |

### 5.1 Red Team office

- Provide 12 assigned employee workstations.
- Label devices consistently, for example `RED-01` through `RED-12`.
- Include secure storage for work equipment where appropriate.
- Keep ordinary office workstations distinct from isolated research targets.

### 5.2 Research lab

- Provide controlled lab benches or equipment positions for test systems.
- Use dedicated virtualization hosts or lab devices as hardware capacity allows.
- Keep lab targets and intentionally vulnerable systems on a separate, isolated research network.
- Do not bridge research targets directly to the production or normal corporate network.
- Default to no route from the research environment to production networks or the public internet. Any exception must be explicit, time-limited, and controlled through an approved gateway/firewall policy.
- Restore snapshots or rebuild test systems after exercises.

### 5.3 Briefing room

Use the room for:
- Engagement kickoff and scope confirmation.
- Rules of Engagement review.
- Internal test planning.
- Technical finding and report readouts.
- Lessons-learned meetings.

Client or external visitors must be escorted. The briefing room must not provide direct physical access to the research lab or evidence store.

### 5.4 Evidence store

The Evidence Store is a restricted physical room for approved assessment material. It may contain locked cabinets or safes for removable media and paper records, plus a controlled digital evidence repository hosted on the appropriate restricted infrastructure.

Requirements:
- Access only for assigned engagement personnel and designated evidence custodians.
- Record who accessed or handled evidence, when, why, and what was transferred.
- Use encrypted storage for digital evidence where supported.
- Keep a chain-of-custody record for collected items.
- Use synthetic evidence in the learning lab unless real data is explicitly authorized and properly protected.
- Do not place credentials, private keys, or unrestricted client data in public GitHub files.
- Retain evidence only for the documented period, then securely dispose of test copies according to the lab procedure.

## 6. Physical access and safety controls

- Reception is the normal visitor entry point.
- Visitors should be escorted beyond public/meeting areas.
- HR and Finance records areas require department-based access controls.
- Server and network rooms require restricted IT access.
- Floor 3 should have restricted access for Red Team personnel and explicitly approved visitors.
- The Research Lab and Evidence Store should have separate access permissions; access to the Red Team office does not automatically grant access to either room.
- Blue Team SOC displays and security incident information should not be visible to unauthorized visitors.
- Protect paper files and removable media as well as digital systems.

## 7. Physical layout versus logical network segmentation

Physical floor placement and logical network segmentation are separate design concerns.

Examples:
- HR and Finance are on Floor 1 but should have separate access policies and may use separate VLANs.
- IT and Blue Team are on Floor 2 but should not automatically share unrestricted network access.
- Red Team is on Floor 3, but its office, research lab, and evidence store need distinct logical access controls.
- A server rack located on Floor 2 may host services in several logically separated network zones.

VLANs, routing, firewall rules, host controls, identity permissions, and application authorization enforce the logical boundaries. A floor plan alone does not.

## 8. Cisco Packet Tracer representation

Maintain three separate physical floor-plan backgrounds:

- `Floor-1-Administration.png`
- `Floor-2-IT-Blue-Team.png`
- `Floor-3-Red-Team.png`

Place actual Packet Tracer devices and links over the floor-plan backgrounds where the Packet Tracer version supports it. The images are visual guides only: they do not create real routers, switches, servers, wireless access points, cables, VLANs, or connectivity.

Also maintain a separate logical network topology diagram. Do not use the floor-plan image as a substitute for the logical network diagram.

## 9. Open decisions

- Exact room dimensions and scale.
- Final Floor 3 room proportions and workstation placement.
- Number and location of printers and wireless access points.
- Cable pathways, patch panels, and network outlets.
- Physical access-control method for restricted rooms.
- Environmental, UPS, and cooling requirements for server and network rooms.
- Final device inventory and rack layout.

These decisions should be completed as the Packet Tracer and infrastructure design develops.
