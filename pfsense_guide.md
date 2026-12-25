# pfSense lab (separate from Packet Tracer, which cannot run pfSense)
1. In VirtualBox, install pfSense with adapter 1 = NAT (WAN) and adapters 2-4 = Internal Networks (HR, Finance, IT).
2. Give the interfaces 192.168.10.1/24, 192.168.20.1/24 and 192.168.30.1/24.
3. Attach one small client VM to each internal network with a static address.
4. Add rules (top to bottom):

| Interface | Action | Source | Destination |
|---|---|---|---|
| HR | Block | HR net | Finance net, IT net |
| HR | Pass | HR net | any |
| Finance | Block | Finance net | HR net, IT net |
| Finance | Pass | Finance net | any |
| IT | Pass | IT net | any |

Create one block rule per destination. pfSense is stateful, so replies to IT are allowed.
5. Test with ping and check the firewall logs. Add screenshots here.
