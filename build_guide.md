# Build in Cisco Packet Tracer
1. Add one 2911 router (R1), one 2960 switch (SW1), 21 PCs and 1 server.
2. Cable R1 g0/0 to SW1 g0/1. Connect PCs to fa0/1-21 and the server to fa0/22.
3. Set static addresses (mask 255.255.255.0):

| Department | Ports | PC addresses | Gateway |
|---|---|---|---|
| HR (VLAN 10) | fa0/1-7 | 192.168.10.11-17 | 192.168.10.1 |
| Finance (VLAN 20) | fa0/8-14 | 192.168.20.11-17 | 192.168.20.1 |
| IT (VLAN 30) | fa0/15-21 | 192.168.30.11-17 | 192.168.30.1 |
| Server (VLAN 40) | fa0/22 | 192.168.40.10 | 192.168.40.1 |

4. In each device's CLI type `enable`, `configure terminal`, then paste its file from `configs/`.
5. Run `copy running-config startup-config` on both.
6. Run every case in `test_cases.md`, then save the file as `network-lab.pkt`.
