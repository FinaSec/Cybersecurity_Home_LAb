# Network Discovery and Asset Inventory — Part 1

**Francisca Tupkeyi · Practice Labs · December 3, 2026**

I compared four tools on the authorized Practice Labs subnet `192.168.0.0/24` to document which addresses were active, identify a reachable service, and reconcile differences in the resulting inventory.

## Asset discovery

Advanced IP Scanner checked `192.168.0.1–192.168.0.254` and reported five addresses alive and 249 unknown. Nmap host discovery and MyLanViewer showed the same five active addresses. A separate ping to `192.168.0.1` received four replies with zero packet loss.

| IP address | Inventory observation |
| --- | --- |
| `192.168.0.1` | Advanced IP Scanner and MyLanViewer reported `PLABDC01`. SolarWinds omitted this address from its inventory. |
| `192.168.0.2` | MyLanViewer identified the scanning workstation as `PLABWIN701`. |
| `192.168.0.3` | `PLABKSRV01`, the target of the focused Nmap scans. |
| `192.168.0.4` | Nmap, MyLanViewer, and SolarWinds reported `PLABLINUX01`. Advanced IP Scanner displayed `PLABDC01`. The visible MAC address matched across Advanced IP Scanner, Nmap, and MyLanViewer. The hostname still needs host-side verification. |
| `192.168.0.250` | MyLanViewer labeled this address as the router. |

[Advanced IP Scanner results](evidence/advanced-ip-scanner.webp) · [Nmap host discovery](evidence/nmap-discovery.webp) · [MyLanViewer device list](evidence/mylanviewer.webp)

## Nmap commands and findings

| Purpose | Command used | Observed result |
| --- | --- | --- |
| Host discovery | `nmap -sn 192.168.0.0/24` | Five addresses were reported up. |
| TCP SYN | `nmap -sS 192.168.0.3` | `3389/tcp` open, 999 closed. |
| TCP Connect | `nmap -sT 192.168.0.3` | `3389/tcp` open, 999 filtered. |
| Service detection | `nmap -sV 192.168.0.3` | Microsoft Terminal Service (RDP) on `3389/tcp`. The result contained no exact software version. |
| TCP ACK | `nmap -sA 192.168.0.3` | All 1,000 tested ports were reported unfiltered for ACK probes. Open or closed status remained undetermined by this scan. |
| UDP | `nmap -sU 192.168.0.3` | 963 closed and 37 `open\|filtered` among 1,000 tested UDP ports. The run took about 24 minutes and 36 seconds. |

The FIN, NULL, and Xmas results each reported `3389/tcp` as `open|filtered`. The Intense profile reported no exact operating-system match. An idle scan attempt recorded zero targets, so it yielded no port findings.

![Nmap service detection showing Microsoft Terminal Service on TCP port 3389](evidence/nmap-service-detection.webp)

## Topology and interpretation

SolarWinds Network Topology Mapper displayed four ICMP nodes (`.2`, `.3`, `.4`, and `.250`) and one network segment. The difference between this inventory and the five-address discovery results shows why I record which tool produced each observation and compare findings before updating an asset inventory. For a defensive follow-up, I would verify the hostname on `.4` and check whether RDP on `.3` is expected for that host and restricted to approved sources.

![SolarWinds map showing four ICMP nodes on the lab subnet](evidence/solarwinds-topology.webp)

[SolarWinds inventory report](evidence/solarwinds-inventory.webp)
