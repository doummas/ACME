# ACME Network Lab

This directory stores the physical floor-plan backgrounds, Cisco Packet Tracer projects, device configurations, screenshots, and logical diagrams for ACME Corporation.

## Headquarters floor allocation

| Floor | Areas | Employees |
|---|---|---:|
| Floor 1 | Management, HR, Finance, reception, meeting room, employee common area | 13 |
| Floor 2 | IT & Infrastructure, Blue Team / SOC, server room, network room | 25 |
| Floor 3 | Red Team office, isolated Research Lab, briefing room, restricted Evidence Store | 12 |
| **Total** | **Three floors and six departments** | **50** |

## Directory structure

```text
Network/
├── README.md
├── Packet-Tracer/
├── Configurations/
├── Screenshots/
├── Diagrams/
└── backgrounds/
    ├── floor1/Floor-1-Administration.png.png
    ├── floor2/Floor-2-IT-Blue-Team.png.png
    ├── floor3/Floor-3-Red-Team.png.png
    ├── headquarter.png
    ├── departements.png
    └── README.md
```

## Current learning stage

- Introductory Getting Started with Cisco Packet Tracer certificate completed on 31 December 2026.
- Cisco Packet Tracer and networking fundamentals are currently being studied.
- A further Cisco networking course is planned after the current Packet Tracer learning stage.
- Study time is approximately one hour per day, with school responsibilities taking priority.

## Recommended workflow

1. Study one networking concept.
2. Reproduce it in a small Packet Tracer topology.
3. Test connectivity and expected behavior.
4. Save the `.pkt` file in `Packet-Tracer/`.
5. Export or record relevant device configurations in `Configurations/`.
6. Save screenshots in `Screenshots/`.
7. Save physical office backgrounds in `backgrounds/`.
8. Save separate logical diagrams in `Diagrams/`.
9. Update `Documentation/Network-Architecture.md` only after a design decision has been studied and validated.

## First practical labs

1. Connect several PCs to one switch and test same-network connectivity.
2. Configure IPv4 addresses and default gateways.
3. Add a second switch and practice switch-to-switch connectivity.
4. Create VLANs for sample departments.
5. Configure trunking where needed.
6. Configure inter-VLAN routing.
7. Apply simple ACLs and test allowed and denied traffic.
8. Add a simulated server network and practice DNS/DHCP concepts where Packet Tracer supports them.
9. Expand the prototype toward the three-floor ACME design only after the smaller labs work.

Do not start by adding all 50 employees. Build and verify a small topology first.

## Physical versus logical diagrams

Floor-plan backgrounds are visual references only. They do not create Packet Tracer devices, links, VLANs, cables, or connectivity. Place actual network devices over the relevant rooms and configure them in the `.pkt` project. Keep a separate logical topology diagram for VLANs, routing, gateways, and security boundaries.

The Floor 3 Research Lab and Evidence Store require distinct logical access controls even though they are on the same floor as the Red Team office.

## Naming examples

- `lab-01-basic-switching.pkt`
- `lab-02-ipv4-subnetting.pkt`
- `lab-03-vlan-basics.pkt`
- `lab-04-inter-vlan-routing.pkt`
- `acme-floor1-administration-v01.pkt`
- `acme-floor2-it-blue-v01.pkt`
- `acme-floor3-redteam-v01.pkt`
- `acme-logical-topology-v01.png`

## Completion requirements

A lab is complete only when the topology is saved, expected connectivity has been tested, relevant configurations are recorded, and the result is documented. Keep VLAN IDs, IP ranges, device models, and routing choices synchronized with `Documentation/Network-Architecture.md`.
