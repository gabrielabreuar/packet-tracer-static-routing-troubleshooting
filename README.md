# Packet Tracer: Static Routing Troubleshooting

## Goal
PC1 (192.168.1.0/24) and PC2 (192.168.3.0/24) could not ping each other across three routers. Each router had one misconfiguration. The goal was to find and fix all three using the CLI.

## Topology
- R1 G0/1: 192.168.1.254, G0/0: 192.168.12.1
- R2 G0/0: 192.168.12.2, G0/1: 192.168.13.2
- R3 G0/0: 192.168.13.3, G0/1: 192.168.3.254

![Topology and failing ping](Cisco%20Packet%20Tracer/LinkedIn%20Post%20Cisco%20Lab%201.png)

## How I troubleshot it
I checked each router one at a time, starting at R1, using `show ip interface brief` and `show ip route` to see the interface addresses and routing table, then compared them to the topology diagram.

## Problems found and fixed

| Router | Problem | Fix |
|---|---|---|
| R1 | Static route to 192.168.3.0/24 pointed to the wrong next hop (192.168.12.3) | Replaced it with next hop 192.168.12.2 |
| R2 | Static route to 192.168.3.0/24 used the wrong exit interface (G0/0) | Replaced it with exit interface G0/1 |
| R3 | G0/0 had the wrong IP address (192.168.23.3) | Changed it to 192.168.13.3 with mask 255.255.255.0 |

![R1 fix](Cisco%20Packet%20Tracer/LinkedIn%20Post%20Cisco%20Lab%202.png)
![R2 fix](Cisco%20Packet%20Tracer/LinkedIn%20Post%20Cisco%20Lab%203.png)
![R3 fix](Cisco%20Packet%20Tracer/LinkedIn%20Post%20Cisco%20Lab%204.png)

## Result
After the fixes, PC1 could ping PC2 with 0% loss.

![Successful ping](Cisco%20Packet%20Tracer/LinkedIn%20Post%20Cisco%20Lab%205.png)

## What I learned
- A failed ping is a starting point. Checking interfaces and the routing table router by router shows where traffic stops.
- A static route needs the correct next hop or exit interface on every router in the path.
- Always compare each device's IP addresses against the topology diagram.

## Tools
Cisco Packet Tracer, Cisco IOS CLI
