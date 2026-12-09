# Experiment 18: Multithreaded TCP Chat Application

## Problem We Are Solving
A single-threaded server can only talk to one client at a time. To support a multi-user chat room over TCP, the server must handle multiple concurrent client sockets using threads and synchronize shared state safely.

## Files
- `Server.java`
- `Client.java`

## Important Parts of the Code
- **`Server.java` (`PORT = 5000`, `ACK_DELAY_MS = 10000`):**
  - Maintains `clients = Collections.synchronizedList(new ArrayList<>())` and spawns `new Thread(new ClientHandler(socket)).start()` for each connecting client.
  - **`ClientHandler.run()`:**
    - Expects `HELLO|<name>`, adds the client to `clients`, and replies `WELCOME|<name>`.
    - Parses incoming `MSG|<sequence>|<message>`.
    - Uses `synchronized (globalLock)` and `boolean messagePending`: if another message is currently awaiting its 10-second ACK, replies `BUSY|<sequence>` and rejects; otherwise sets `messagePending = true`, calls `broadcast("MSG|" + name + "|" + message, this)` to all other clients, sleeps `10000 ms`, sends `ACK|<sequence>` to the sender, and releases `messagePending = false` in `finally`.
- **`Client.java`:** Connects to `127.0.0.1:5000`, sends `HELLO|<name>`, and runs a listener thread for incoming `MSG|`/`ACK|`/`BUSY|` lines while reading user input.

## How It Works
1. Multiple clients connect on TCP port `5000` and register with `HELLO|<name>`.
2. When a client sends `MSG|<seq>|<text>`, `Server` broadcasts it to all other clients and holds `globalLock` for `10` seconds before sending `ACK|<seq>` back to the sender (returning `BUSY|<seq>` if another client tries to send during that window).

## How to Run
Open **three (or more) terminals** in `Experiment_18`:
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
2. Type messages in one client and observe them appear on the other client(s) (and see `BUSY` if another client sends within the 10-second ACK window).

## Wireshark (How to Show)
1. Capture on **Adapter for loopback traffic capture** (or **Wi-Fi / Ethernet**).
2. Display filter: `tcp.port == 5000`
3. **What to show:** Multiple concurrent TCP streams (distinct ephemeral client ports talking to port `5000`), and **Follow → TCP Stream** showing `HELLO|`, `WELCOME|`, `MSG|`, `ACK|`, and `BUSY|`.
