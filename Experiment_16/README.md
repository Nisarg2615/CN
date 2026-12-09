# Experiment 16: DNS Lookup Program

## Problem We Are Solving
Applications use human-readable domain names (`google.com`), while networks route using IP addresses (`8.8.8.8`). This program uses Java's DNS resolver to perform both **Forward Lookup** (Domain → IP) and **Reverse Lookup** (IP → Hostname).

## Files
- `DnsLookup.java`

## Important Parts of the Code
- **`resolveDomainToIp(String domain)`:** Calls `InetAddress.getAllByName(domain)` to query DNS `A`/`AAAA` records and prints every IP address returned (`addr.getHostAddress()`).
- **`resolveIpToDomain(String ipStr)`:** Calls `InetAddress.getByName(ipStr)` followed by `addr.getHostName()` to perform a reverse PTR lookup. If `hostName.equals(ipStr)`, no reverse DNS record was found.
- **`main()`:** Provides an interactive menu (`1` Forward, `2` Reverse, `3` Exit).

## How It Works
1. Selecting `1` triggers a DNS query for the domain name and prints all resolved IPv4/IPv6 addresses.
2. Selecting `2` triggers a reverse DNS lookup (`in-addr.arpa`) for the given IP and prints the canonical hostname if registered.

## How to Run
```powershell
cd Experiment_16
javac DnsLookup.java
java DnsLookup
```

## Inputs / Commands to Give
1. Enter `1` → type `google.com`.
2. Enter `2` → type `8.8.8.8`.
3. Enter `3` (or `exit`) to quit.

## Wireshark (How to Show)
1. Capture on **Wi-Fi** or **Ethernet** (internet/DNS required).
2. Display filter: `dns`
3. **What to show:**
   - Forward lookup: `Standard query A` / `AAAA` over UDP port `53` and `Standard query response`.
   - Reverse lookup: `Standard query PTR 8.8.8.8.in-addr.arpa` and response (`dns.google`).
