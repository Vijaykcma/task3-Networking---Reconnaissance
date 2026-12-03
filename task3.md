Task 3: Networking & Reconnaissance Basics

1. What is Reconnaissance?

Reconnaissance is the initial phase of ethical hacking and penetration testing. It involves systematically gathering publicly available and network-level information about a target system, domain, or organization before attempting any vulnerability scanning or exploitation. Effective reconnaissance maps out the target's attack surface, IP infrastructure, domain records, and active services.

2. Fundamental Networking Concepts

IP Address (Internet Protocol Address): A unique numerical identifier assigned to every device on a network for routing and communication—available in 32-bit IPv4 (e.g., 93.184.216.34) and 128-bit IPv6 formats.

Domain Name System (DNS): The internet's directory system that translates human-readable domain names (such as example.com) into machine-readable IP addresses via Forward Lookup and maps IP addresses back to domain names via Reverse Lookup.

DNS Resolution Flow: When querying a domain, the request checks the local/ISP cache first; if uncached, it queries Root Servers (13 global clusters), which direct the query to Top-Level Domain (TLD) servers (e.g., .com), and finally to the domain's Authoritative Name Server to retrieve the exact IP address.

Common DNS Record Types:

A Record: Maps a hostname to a 32-bit IPv4 address.

AAAA Record: Maps a hostname to a 128-bit IPv6 address.

MX (Mail Exchange) Record: Identifies the mail servers responsible for receiving email for the domain.

NS (Name Server) Record: Lists the authoritative DNS servers managing the domain's zone records.

CNAME (Canonical Name) Record: Maps an alias domain name to its true canonical domain.

Ports: Logical endpoints (numbered 0 to 65535) used by operating systems to distinguish specific network services and applications—such as Port 22 (SSH), Port 53 (DNS), Port 80 (HTTP), and Port 443 (HTTPS).

Protocols: Standardized sets of rules governing how data is formatted, transmitted, and received across networks—such as TCP (connection-oriented), UDP (connectionless), ICMP (network diagnostics), and HTTP/HTTPS (web traffic).

3. Performing Basic Reconnaissance (Tools & Commands)

WHOIS Lookup (whois example.com): Queries public registration databases to retrieve domain ownership details, registrar information, creation/expiration dates, and authoritative name servers.

PING (ping -c 4 example.com): Sends ICMP Echo Request packets to verify whether a target host is online/reachable and measures round-trip latency.

TRACEROUTE / TRACERT (traceroute example.com): Traces the exact network path and intermediate routers (hops) packets travel across to reach the destination server.

DNS Lookup (nslookup): Queries DNS servers directly to enumerate IP addresses and specific DNS records using interactive commands (nslookup followed by set type=A, set type=AAAA, set type=MX, set type=NS, or set type=CNAME) or direct flags (nslookup -type=MX example.com).

4. Sample Reconnaissance Report (example.com)

Target Domain: example.com

Registrar: IANA (Internet Assigned Numbers Authority)

Creation Date: 1995-08-14

IPv4 Address (A Record): 93.184.216.34

IPv6 Address (AAAA Record): 2606:2800:220:1:248:1893:25c8:1946

Common Open Ports: 80 (HTTP), 443 (HTTPS)

Key Takeaway: Performing passive and basic active reconnaissance in authorized environments builds a clear network profile of the target while strictly adhering to legal and ethical boundaries.
