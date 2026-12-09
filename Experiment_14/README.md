# Experiment 14: Analysis of Ethernet, IP, TCP, and UDP Packet Formats

## Problem We Are Solving
Generate controlled TCP and UDP traffic to the same host so we can capture and compare **Ethernet/Link-layer, IPv4, TCP, and UDP** headers side-by-side in Wireshark.

## Files
- `TrafficServer.java`
- `TrafficClient.java`

## Important Parts of the Code
- **`TrafficServer.java` (`TCP_PORT = 65432`, `UDP_PORT = 65433`):**
  - Spawns two threads simultaneously:
    - `tcpEngine`: Binds `ServerSocket(65432)`, accepts one connection, reads one line, and closes.
    - `udpEngine`: Binds `DatagramSocket(65433)` and calls `udpSocket.receive(incomingPacket)`.
- **`TrafficClient.java` (`TARGET_HOST = "127.0.0.1"`):**
  - **Step A (TCP):** Connects to `127.0.0.1:65432`, sends `"ANALYSIS_OF_TCP_PACKET_FORMAT"`, and closes.
  - Sleeps `800 ms` to visually separate the two protocol flows in Wireshark.
  - **Step B (UDP):** Sends `"ANALYSIS_OF_UDP_PACKET_FORMAT"` in a `DatagramPacket` to `127.0.0.1:65433`.

## How It Works
1. `TrafficServer` opens both a TCP listening socket (`65432`) and a UDP socket (`65433`).
2. `TrafficClient` completes a full TCP session (handshake + data + teardown), pauses `800 ms`, and fires a single connectionless UDP datagram.

## How to Run
Open **two terminals** in `Experiment_14`:
```powershell
javac *.java

# Terminal 1 (Server first)
java TrafficServer

# Terminal 2 (Client)
java TrafficClient
```

## Inputs / Commands to Give
None — `TrafficClient` runs automatically and exits.

## Wireshark (How to Show)
1. Capture on **Adapter for loopback traffic capture** (or **Wi-Fi / Ethernet**).
2. Display filter:
   ```text
   tcp.port == 65432 || udp.port == 65433
   ```
3. **What to show:**
   - **Data Link:** Ethernet II MACs & EtherType `0x0800` (on LAN) or Loopback header (on `127.0.0.1`).
   - **IPv4:** Version `4`, IHL `20 bytes`, TTL, Protocol (`6` = TCP vs. `17` = UDP), Src/Dst IP.
   - **TCP vs. UDP:** TCP's 3-way handshake, Seq/Ack numbers, Flags, and Window vs. UDP's 8-byte header (Src/Dst Port, Length, Checksum).
