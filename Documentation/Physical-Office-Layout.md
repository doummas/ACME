# ACME Corporation — Physical Office Layout

## 1. Purpose and status

This document defines the current physical layout baseline for ACME's fictional headquarters in New York, USA. It is intended to guide the floor-plan backgrounds and the physical view in Cisco Packet Tracer. It is not a construction drawing and does not define building-code compliance, exact room dimensions, structural details, or final cable routes.

**The approved headquarters has three floors.** The department allocation is 13 employees on Floor 1, 25 on Floor 2, and 12 on Floor 3, for a total of 50 employees.

| Floor | Main function | Departments | Employees |
|---|---|---|---:|
| 1 | Administration | Management, HR, Finance | 13 |
| 2 | IT and defensive operations | IT & Infrastructure, Blue Team / SOC | 25 |
| 3 | Offensive security and research | Red Team | 12 |
| **Total** | | **Six departments** | **50** |

The Floor 1, Floor 2 and Floor 3 images are stored in `Network/backgrounds/`.

## 2. Design principles

- Separate public/visitor spaces from staff-only and restricted areas.
- Place teams according to operational needs and confidentiality.
- Restrict server, network, research, and evidence-storage areas.
- Prevent unauthorized visitors from seeing HR records, financial records, SOC displays, or engagement evidence.
- Keep the Red Team Research Lab isolated from normal business systems.
- Maintain documented ownership of equipment and physical access.
- Treat physical separation and logical network segmentation as different controls.

## 3. Floor 1 — Administration (13 employees)

The supplied Floor 1 image shows the main entrance at the bottom, a central corridor, and an upward staircase.

| Area | Purpose | Planned seats |
|---|---|---:|
| Management offices | Director and management staff | 4 |
| HR office | HR staff and restricted personnel records cabinets | 5 |
| Finance office | Finance staff | 4 |
| Reception | Main entrance, visitor check-in, reception desk | Shared |
| Meeting room | Internal meetings and client engagement briefings | Shared |
| Employee common area | Breaks and informal collaboration | Shared |
| Corridor and staircase | Circulation | Not workstations |
| **Department workstations** | Management + HR + Finance | **13** |

### Floor 1 review notes

- Management labels MGT-01 through MGT-04 represent four workstations.
- HR labels HR-01 through HR-05 represent five workstations; the records cabinets should be locked.
- Finance labels FIN-01 through FIN-04 represent four workstations.
- Reception is the visitor entry point. Visitors should not walk directly into restricted offices.
- External visitors should be escorted to the meeting room and should not receive default access to staff areas.
- The employee common area is shared space, not a separate department or network zone by itself.

## 4. Floor 2 — IT and Blue Team (25 employees)

The supplied Floor 2 image shows the Blue Team / SOC and IT offices, a restricted server room, a restricted network room, a central corridor, and stair access.

| Area | Purpose | Planned seats |
|---|---|---:|
| Blue Team / SOC | Monitoring, alert triage, investigation, incident response | 16 |
| IT & Infrastructure office | Network, systems, endpoint, database, and support staff | 9 |
| Server room | Restricted compute, storage, and service racks | No normal employee seating |
| Network room | Restricted firewall, router, switching, and cabling equipment | No normal employee seating |
| Corridor and stairs | Circulation | Not workstations |
| **Department workstations** | Blue Team + IT | **25** |

### Server room groups shown in the image

- Applications / Active Directory.
- Files / DNS.
- Database.
- DMZ Web.
- SIEM / Logs.
- Backup.

These are logical service or equipment groups. They are not automatically separate physical security zones. A DMZ service may be physically housed in the same secured room while remaining logically separated by network design and policy.

### Network room equipment shown in the image

- Firewall.
- Edge router.
- Core switches.
- Management-network infrastructure.

**Label clarification:** A management network is a logical network, not a physical device. In the floor-plan image, the physical item labelled “Mgmt network” would be more accurately called a management switch, management console, or management rack equipment. The management network should be described in the logical network documentation.

### Floor 2 review notes

- The image labels Blue Team workstations BLUE-01 through BLUE-16 and IT workstations IT-01 through IT-09; this matches the 25-person allocation.
- SOC displays should be positioned so visitors and corridor traffic cannot read incident details.
- Server and network rooms should have restricted physical access.
- Keep an equipment inventory, power plan, backup plan, and environmental monitoring notes as the lab grows.

## 5. Floor 3 — Red Team and research (12 employees)

Floor 3 is reserved for the Red Team. It must contain four distinct areas.

| Area | Purpose | Planned seats |
|---|---|---:|
| Red Team office | Daily work for Red Team members, including the Red Team Lead and Senior Security Consultant | 12 |
| Research Lab | Isolated test workstations, lab targets, virtualization hosts, and controlled equipment | Shared lab space; no additional headcount |
| Briefing room | Engagement kickoff, scope review, internal briefings, and report presentations | Shared |
| Evidence Store | Restricted physical storage for approved media and assessment evidence | No normal employee seating |
| Corridor / stairs | Circulation | Not workstations |
| **Department workstations** | Red Team | **12** |

### 5.1 Red Team office

- Provide 12 assigned employee workstations, labelled RED-01 through RED-12.
- Include the Red Team Lead and Senior Security Consultant within the 12-person count.
- Keep normal office workstations distinct from isolated lab target systems.
- Provide secure equipment storage and appropriate privacy for engagement work.

### 5.2 Research Lab

- Provide controlled lab benches or equipment positions for test systems.
- Use virtualization hosts or dedicated lab devices as hardware capacity allows.
- Place intentionally vulnerable targets on an isolated research network.
- Do not bridge research targets directly to the normal corporate network.
- Default to no route from vulnerable targets to production or public networks.
- Allow any required connectivity only through an explicit, approved, monitored, and time-limited path.
- Restore snapshots or rebuild target systems after exercises.

### 5.3 Briefing room

Use the room for:
- Engagement kickoff and scope confirmation.
- Rules of Engagement review.
- Internal assessment planning.
- Technical finding and report readouts.
- Lessons-learned meetings.

Visitors must be escorted. The briefing room must not provide uncontrolled physical access to the Research Lab or Evidence Store.

### 5.4 Evidence Store

The Evidence Store is a restricted physical area for approved assessment material. It may contain locked cabinets or safes for removable media and paper records, alongside a controlled digital evidence repository hosted on restricted infrastructure.

Requirements:
- Access only for assigned engagement personnel and designated evidence custodians.
- Record who accessed or handled evidence, when, why, and what was transferred.
- Use encrypted digital storage where supported.
- Maintain chain-of-custody records for collected items.
- Use synthetic evidence in the learning lab.
- Never commit credentials, private keys, or confidential evidence to the public repository.
- Define retention and secure disposal procedures.
- Keep evidence access distinct from general Red Team office access.

## 6. Physical access controls

| Area | Expected access |
|---|---|
| Reception and common area | Employees and visitors; visitor check-in applies |
| Management offices | Management and approved visitors |
| HR office | Authorized HR staff and approved support personnel |
| Finance office | Authorized Finance staff and approved support personnel |
| IT office | IT staff and approved personnel |
| SOC | Blue Team / SOC and explicitly approved support personnel |
| Server room | Designated IT administrators and approved escorts |
| Network room | Network Administrator and designated IT personnel |
| Red Team office | Red Team members and approved visitors |
| Research Lab | Assigned Red Team personnel and explicitly approved lab support |
| Briefing room | Participants for the scheduled meeting |
| Evidence Store | Assigned engagement personnel and designated evidence custodians |

## 7. Physical layout versus network segmentation

A floor, room, door, or desk does not create a network boundary. Logical separation must be implemented through switches, VLANs or equivalent segmentation, routing, firewall rules, wireless configuration, host controls, identity permissions, and application authorization.

Examples:
- HR and Finance share Floor 1 but must have appropriately restricted access to each other's data.
- IT and Blue Team share Floor 2 but should not have unrestricted access to each other's workstations or systems.
- Red Team office, Research Lab, and Evidence Store share Floor 3 but require different access policies and network paths.
- The server room can contain services from several logical zones if the network and host security controls enforce the separation.

## 8. Cisco Packet Tracer representation

Use separate physical backgrounds:
- `floor1/Floor-1-Administration.png.png`
- `floor2/Floor-2-IT-Blue-Team.png.png`
- `floor3/Floor-3-Red-Team.png.png`

Place actual Packet Tracer devices and links over the floor backgrounds. Maintain separate logical topology diagrams showing routing, VLANs, gateways, and security boundaries. The background image is visual only; it does not create working devices, cables, VLANs, or connectivity.

## 9. Open decisions

- Exact room dimensions.
- A badge-controlled door between Reception and the staff corridor and stairs (recommended; not yet in the Floor 1 drawing).
- Number and placement of access points, printers, and network outlets.
- Cable routes and floor distribution points.
- Physical access-control mechanism.
- Rack layout, power, and environmental controls.
- Whether the network room on Floor 2 acts as the main distribution frame for all floors.
