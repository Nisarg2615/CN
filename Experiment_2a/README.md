# Experiment 2(a): Setting Up Small Computer Networks & Hands-on Networking Commands

## Problem We Are Solving
To build a small wired/wireless LAN (2–4 devices) and use OS-level diagnostic commands to verify IP configuration, Layer-2 MAC resolution, routing tables, open ports, and end-to-end reachability.

## Files
- `Commands.txt`

## Important Commands & What They Do
- **`ping 127.0.0.1` / `ping <IP>` / `ping google.com`:** Sends ICMP Echo Request packets to verify the local TCP/IP stack, LAN neighbor reachability, and DNS + internet connectivity.
- **`tracert google.com` / `pathping google.com`:** Traces each router hop to a destination (`tracert`) and measures per-hop latency/packet loss (`pathping`).
- **`ipconfig /all`:** Displays IPv4/IPv6 addresses, subnet mask, default gateway, MAC (physical) address, DHCP status, and DNS servers.
- **`arp -a`:** Prints the ARP cache mapping IP addresses to Layer-2 MAC addresses on the local subnet.
- **`netstat -an` / `-r` / `-s`:** Lists active TCP/UDP connections and listening ports (`-an`), the kernel routing table (`-r`), and per-protocol packet statistics (`-s`).
- **`nbtstat -n`:** Displays local NetBIOS over TCP/IP names.
- **`nslookup google.com`:** Queries the configured DNS server to resolve a domain name to its IP address(es).
- **`route print`:** Displays the Windows IPv4/IPv6 routing table.
- **`nmap -p 1-100 <IP>`:** Scans TCP ports `1`–`100` on a target host to identify open services.

## How to Run (Windows CMD / PowerShell)
Run any of the commands above directly in PowerShell or Command Prompt.

## Wireshark (How to Show)
1. Capture on **Wi-Fi** or **Ethernet**.
2. Use display filters while running the commands:
   - `icmp` — during `ping` / `tracert` (shows Echo Request/Reply & Time Exceeded).
   - `arp` — when pinging a LAN device for the first time (shows ARP broadcast `Who has` and `Is at`).
   - `dns` — during `nslookup google.com` (shows UDP port `53` query and response).
