# Experiment 5: One-Bit Sliding Window Protocol (Stop-and-Wait ARQ)

## Problem We Are Solving
Reliable data transfer over an unreliable channel requires acknowledgments and timeouts. **One-Bit ARQ (Stop-and-Wait)** uses a 1-bit sequence number (`0` and `1`) so the sender transmits one frame at a time, waits for an `ACK` within a timeout window, and retransmits on timeout while the receiver detects and discards duplicates.

## Files
- `Server_ARQ.java`
- `Client_ARQ.java`

## Important Parts of the Code
- **`Client_ARQ.java`:**
  - Connects to `127.0.0.1:5000` and sets a **2-second receive timeout** via `socket.setSoTimeout(2000)`.
  - Formats each frame as `ARQ:FRAME:<sequenceBit>:<data>` (`sequenceBit` starts at `0`).
  - Loops `while (!acknowledged)`: sends the frame, waits on `in.readLine()` for `ARQ:ACK:<sequenceBit>`, and catches `SocketTimeoutException` to retransmit if no ACK arrives within 2 seconds.
  - Flips `sequenceBit = 1 - sequenceBit` after each ACK and sends `"END"` when `/stop` is entered.
- **`Server_ARQ.java`:**
  - Listens on **TCP port `5000`** with `expectedBit = 0`.
  - Parses `ARQ:FRAME:<sequenceBit>:<data>` using `message.split(":", 4)`.
  - If `sequenceBit == expectedBit`, delivers `data`, sends `ARQ:ACK:<sequenceBit>`, and toggles `expectedBit = 1 - expectedBit`.
  - If `sequenceBit != expectedBit`, discards the duplicate data and re-sends `ARQ:ACK:<sequenceBit>`.

## How It Works
1. `Server_ARQ` waits for a client on port `5000`.
2. `Client_ARQ` reads a line from the user, sends `ARQ:FRAME:0:<data>`, and starts waiting for `ARQ:ACK:0`.
3. `Server_ARQ` verifies `0 == expectedBit`, prints the data, replies `ARQ:ACK:0`, and switches `expectedBit` to `1`.
4. `Client_ARQ` receives `ARQ:ACK:0`, toggles `sequenceBit` to `1`, and prompts for the next message.

## How to Run
Open **two terminals** in `Experiment_5`:
```powershell
javac *.java

# Terminal 1 (Server first)
java Server_ARQ

# Terminal 2 (Client)
java Client_ARQ
```

## Inputs / Commands to Give
- Type any text at `Enter data:` (e.g., `hello`, `world`).
- Type `/stop` to send `"END"` and close both sides cleanly.

## Wireshark (How to Show)
1. Capture on **Adapter for loopback traffic capture** (or **Wi-Fi / Ethernet** for 2 PCs).
2. Display filter:
   ```text
   tcp.port == 5000
   ```
3. **What to show:** TCP 3-way handshake (`SYN`, `SYN-ACK`, `ACK`), alternating `ARQ:FRAME:0:...` / `ARQ:ACK:0` and `ARQ:FRAME:1:...` / `ARQ:ACK:1` payloads via **Follow → TCP Stream**.
