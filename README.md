# Network Security & Firewall Configuration Lab

Simulated network with 22 end devices: 3 departments and a server segment.

**Tech:** Cisco Packet Tracer, pfSense, TCP/IP, VLANs, ACLs

## Policy
- IT can reach all segments
- HR and Finance cannot reach each other or start connections to IT
- HR and Finance can use only HTTP on the server

## Files
- `configs/`: switch and router commands
- `docs/build_guide.md`: Packet Tracer steps
- `docs/pfsense_guide.md`: pfSense steps
- `docs/test_cases.md`: 13 test cases
