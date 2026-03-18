# IPv6 Basics

**Course:** COMP2150 — Network Administration  
**School:** Wentworth Institute of Technology  
**Tools:** Windows Server 2022 (×2), VMware Workstation Pro

---

## Overview

Extended the multi-subnet network from Lab 6 with full IPv6 support —
configuring static and autoconfigured IPv6 addresses, enabling Router
Advertisements and SLAAC (Stateless Address Autoconfiguration), updating
firewall rules for IPv6 traffic, and verifying dual-stack DNS resolution
across both IPv4 and IPv6.

---

## What I Did

**IPv6 Address Assignment on the Router**
- Assigned a static Unique Local Address (ULA) of `fd00:1::1/64` to the
  router VM's Server LAN interface, using the `fd00:1::/64` private prefix
  — the IPv6 equivalent of RFC 1918 private addressing
- Verified the interface also retained its automatically generated link-local
  address (`fe80::`) which IPv6 assigns to every interface by default

**Enabling Router Advertisements and SLAAC**
- Used `Set-NetIPInterface` to enable IPv6 Router Advertisement messages on
  the Server LAN interface — disabled by default in Windows Server 2022
- Used `Get-NetRoute | Format-List` to inspect the routing table and confirm
  the `fd00:1::/64` prefix was not yet being advertised
- Published the `fd00:1::/64` prefix into Router Advertisement messages using
  `New-NetRoute` with `-Publish Yes`, allowing connected hosts to
  autoconfigure their own IPv6 addresses without DHCPv6
- Worked around a Windows Server bug where `Set-NetRoute` changes don't
  persist across reboots by deleting and recreating the route entry with
  `Remove-NetRoute` followed by `New-NetRoute`, ensuring persistence in the
  permanent route database
- After publishing, the router VM itself received an additional autoconfigured
  `fd00:1::X` address using its randomly generated interface identifier —
  demonstrating that SLAAC applies to the advertising router as well

**Firewall — ICMPv6**
- Enabled the `File and Printer Sharing (Echo Request - ICMPv6-In)` inbound
  firewall rule on the router VM to allow IPv6 ping, mirroring the ICMPv4
  change made in Lab 6

**Server VM IPv6 Autoconfiguration**
- Powered on the server VM and verified it automatically received a global
  `fd00:1::Y` address via SLAAC from the router's advertisements — no
  manual configuration required on the server
- Assigned an additional fixed IPv6 address of `fd00:1::2` to the server
  using `New-NetIPAddress` for use as a stable DNS and service address

**IPv6 Connectivity Verification**
- From the server VM, successfully pinged all three IPv6 addresses on the
  router: the fixed `fd00:1::1`, the SLAAC-generated `fd00:1::X`, and the
  link-local `fe80::X` — confirming both global and link-local reachability
- From the router VM, successfully pinged the server's fixed address
  `fd00:1::2` — confirming bidirectional IPv6 routing

**Dual-Stack DNS**
- Added an AAAA record for `router.comp2150.private` pointing to `fd00:1::1`
  in the server VM's DNS forward zone
- Updated the Windows Firewall DNS inbound rule on the server VM to add
  `fd00:1::/64` to the permitted remote IP addresses, alongside the existing
  `192.168.100.0/24` — enabling DNS over both IPv4 and IPv6
- Configured the router VM's DNS client to use `fd00:1::2` as its DNS server
  via `Set-DnsClientServerAddress`
- Verified dual-stack DNS resolution with two `nslookup` queries from the
  router:
  - `router.comp2150.private` → resolved to `fd00:1::1` ✓
  - `server.comp2150.private` → resolved to three addresses: `fd00:1::2`,
    `fd00:1::Y` (SLAAC), and `192.168.100.3` (IPv4) ✓

---

## Key Concepts Demonstrated

- **IPv6 address types** — understanding global unicast (fd00::/8 ULA),
  link-local (fe80::/10), and the difference between fixed and
  autoconfigured addresses
- **SLAAC (Stateless Address Autoconfiguration)** — how hosts derive their
  own IPv6 addresses from router-advertised prefixes without DHCPv6
- **Router Advertisements and NDP** — how the Neighbor Discovery Protocol
  replaces ARP and enables routers to announce themselves and network
  prefixes to connected hosts
- **IPv6 routing table management** — using `Get-NetRoute`, `Set-NetRoute`,
  `Remove-NetRoute`, and `New-NetRoute` to inspect and configure the IPv6
  routing table via PowerShell
- **Dual-stack networking** — running IPv4 and IPv6 simultaneously on the
  same interfaces and verifying DNS returns both A and AAAA records for
  dual-stack hosts
- **IPv6 firewall rules** — updating scope restrictions and enabling ICMPv6
  rules to support IPv6 traffic alongside existing IPv4 policies
- **Link-local vs. global addressing** — pinging both address types and
  understanding that link-local addresses are non-routable and scoped to
  a single network segment

---

## Screenshots

| # | Description |
|---|-------------|
| [Screenshot 1](screenshots/screenshot1-router-ipv6-address.png) | Router Server LAN showing fixed `fd00:1::1` and link-local `fe80::` addresses |
| [Screenshot 2](screenshots/screenshot2-router-slaac-address.png) | Router Server LAN after prefix publishing — showing two `fd00:1::` addresses (fixed + SLAAC) |
| [Screenshot 3](screenshots/screenshot3-server-ipv6-autoconfigured.png) | Server VM `ipconfig` showing SLAAC-assigned `fd00:1::Y` global address |
| [Screenshot 4](screenshots/screenshot4-three-ipv6-pings.png) | Server VM pinging all three router IPv6 addresses — fixed, SLAAC, and link-local |
| [Screenshot 5](screenshots/screenshot5-ping-server-fixed-ipv6.png) | Router VM pinging server's fixed `fd00:1::2` address successfully |
| [Screenshot 6](screenshots/screenshot6-nslookup-ipv6-dns.png) | `nslookup` resolving both `router` and `server` over IPv6 DNS — dual-stack addresses returned |
