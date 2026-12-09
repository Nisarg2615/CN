# Experiment 19: Multithreaded UDP Chat Application

## Problem We Are Solving
Build a multi-client chat server over **connectionless UDP** (`DatagramSocket`), where the server has no persistent `Socket` per client and must track clients by their `SocketAddress` (`IP:port`) while processing incoming datagrams concurrently in threads.

## Files
- `Server.java`
- `Client.java`

## Important Parts of the Code
- **`Server.java` (`PORT = 5001`):**
  - Binds `DatagramSocket(5001)` and maintains `Map<SocketAddress, String> clients = new LinkedHashMap<>()`.
  - Main loop receives each `DatagramPacket`, copies its bytes, and spawns a new `Thread` calling `processMessage(serverSocket, sender, message)` inside `synchronized (clients)`:
    - `HELLO|<name>`: Registers `clients.put(sender, name)` and replies `WELCOME|<name>`.
    - `EXIT|`: Removes `sender` from `clients`.
    - `MSG|<seq>|<text>`: Looks up sender's username and forwards `MSG|<name>|<text>` via `send(...)` to every other `SocketAddress` in `clients`.
- **`Client.java`:** Binds an ephemeral UDP port, sends `HELLO|<name>` to port `5001`, listens for incoming datagrams in a background thread, and sends `MSG|`/`EXIT|` datagrams from user input.

## How It Works
1. Each client sends a `HELLO|<name>` datagram to UDP port `5001`.
2. `Server` records the client's `SocketAddress` in `clients` and replies `WELCOME|<name>`.
3. Any `MSG|` datagram from a registered client is forwarded by `Server` to all other registered `SocketAddress` entries without any TCP connection overhead.

## How to Run
Open **three (or more) terminals** in `Experiment_19`:
```powershell
javac *.java

# Terminal 1 (Server first)
java Server

# Terminal 2 (Client 1)
java Client

# Terminal 3 (Client 2)
java Client
```

## Inputs / Commands to Give
1. Enter a username in each `Client` terminal.
2. Type chat messages and press Enter to broadcast to other clients.

## Wireshark (How to Show)
1. Capture on **Adapter for loopback traffic capture** (or **Wi-Fi / Ethernet**).
2. Display filter: `udp.port == 5001`
3. **What to show:** Connectionless `UDP` datagrams (no `SYN`/`ACK`) from each client's ephemeral port to `5001` and server datagrams fanned out to other clients; use **Follow → UDP Stream** to inspect `HELLO|`, `WELCOME|`, and `MSG|` payloads.
