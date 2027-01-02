ACME Network Lab
This directory stores the network design and Cisco Packet Tracer work for ACME Corporation.

The network is still in the learning and design stage. Do not treat proposed zones as final VLANs or assign IP ranges until subnetting, routing, and segmentation have been studied and validated.
Directory structure
Network/
├── README.md
├── Packet-Tracer/
│   └── .pkt files
├── Configurations/
│   └── documented device configuration exports
├── Screenshots/
├── Diagrams/
└── Backgrounds/
    └── Packet Tracer workspace background images
Current learning stage
- Introductory Getting Started with Cisco Packet Tracer certificate completed on 31 December 2026.
- Currently studying Cisco Packet Tracer and networking fundamentals.
- The planned next step is a Cisco networking course after the current Packet Tracer learning is complete.
- Study time is approximately one hour per day, with school responsibilities taking priority.
Recommended workflow
1. Study one networking concept.
2. Reproduce it in a small Packet Tracer topology.
3. Test connectivity and expected behavior.
4. Save the .pkt file in Packet-Tracer/.
5. Export or record relevant configurations in Configurations/.
6. Save screenshots in Screenshots/.
7. Update the related notes and design in Documentation/Network-Architecture.md.
8. Record errors, troubleshooting steps, and lessons learned.
First practical labs
1. Connect a few PCs to one switch and test same-network connectivity.
2. Configure IPv4 addresses and default gateways.
3. Add a second switch and practice switch-to-switch connectivity.
4. Create VLANs for three sample departments.
5. Configure trunking where required.
6. Configure inter-VLAN routing.
7. Apply simple ACLs and test permitted and denied traffic.
8. Add a simulated server network and practice DNS/DHCP concepts where Packet Tracer supports them.
Do not start with all 50 employees. Build and verify a small topology first, then expand it.
Background images
Place workspace background images in Backgrounds/. A background is decorative only: it does not create Packet Tracer devices, links, VLANs, cables, or working network connectivity. Add real devices and configure them in the .pkt file.
Naming convention
Use descriptive filenames, for example:
- lab-01-basic-switching.pkt
- lab-02-vlan-basics.pkt
- lab-03-inter-vlan-routing.pkt
- acme-network-prototype-v01.pkt
For configuration exports, include the device name and date or version in the filename.
Completion requirements
A lab is complete only when the topology is saved, the expected connectivity has been tested, relevant configurations are recorded, and the result is documented. Keep final VLAN IDs, IP ranges, device models, and routing choices in sync with Documentation/Network-Architecture.md.