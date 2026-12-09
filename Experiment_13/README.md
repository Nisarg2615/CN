# Experiment 13: UDP Berkeley Sockets — File Transfer (Script, Text, Audio, Video)

## Problem We Are Solving
UDP (`DatagramSocket`) is connectionless and does not guarantee packet delivery or ordering. To transfer Script, Text, Audio, and Video files over UDP without corruption, this experiment builds **application-layer Stop-and-Wait reliability** (chunk indexing, timeouts, retries, and ACKs) on top of UDP datagrams.

## Files
- `ServerUDP.java`
- `ClientUDP.java`

## Important Parts of the Code
- **`ServerUDP.java` (UDP Port `9876`, `CHUNK_SIZE = 1024`, `TIMEOUT_MS = 1500`, `MAX_RETRIES = 5`):**
  - Waits for `REQ:FILE:<filename>` (or `EXIT`/`STOP`).
  - **`handleFileTransfer(...)`:**
    - Identifies file category (`SCRIPT`, `TEXT`, `AUDIO`, `VIDEO`) and computes `totalChunks`.
    - Sends `RESP:FOUND:<CATEGORY>:<FILE_SIZE>:<TOTAL_CHUNKS>:<FILE_NAME>` and waits for `ACK:READY`.
    - Packs each chunk using `ByteBuffer`: **`[4 bytes chunkIndex] + [2 bytes dataLength] + [N bytes data]`**.
    - Sends each `DatagramPacket` and waits up to `1500 ms` for `ACK:<chunkIndex>`, retrying up to `5` times on timeout.
- **`ClientUDP.java` (`DEFAULT_PORT = 9876`, `TIMEOUT_MS = 3000`):**
  - Prompts for Server IP (default `127.0.0.1`) and port (default `9876`).
  - Sends `REQ:FILE:<filename>`, receives metadata, replies `ACK:READY`, unpacks each chunk's `chunkIndex` and `dataLength`, sends `ACK:<chunkIndex>`, and reassembles the file.

## How It Works
1. `ClientUDP` sends `REQ:FILE:<filename>` to `ServerUDP` on UDP port `9876`.
2. `ServerUDP` replies with `RESP:FOUND:...` metadata; `ClientUDP` replies `ACK:READY`.
3. `ServerUDP` transmits `1 KB` binary chunks one by one, waiting for `ACK:<chunkIndex>` before advancing.

## How to Run
Open **two terminals** in `Experiment_13`:
```powershell
javac *.java

# Terminal 1 (Server first)
java ServerUDP

# Terminal 2 (Client)
java ClientUDP
```

## Inputs / Commands to Give
1. Press Enter for default IP `127.0.0.1` and default port `9876`.
2. Enter a Script (`.py`/`.js`/`.bat`), Text (`.txt`/`.md`), Audio (`.mp3`/`.wav`), or Video (`.mp4`/`.mkv`) filename present on the server.

## Wireshark (How to Show)
1. Capture on **Adapter for loopback traffic capture** (or **Wi-Fi / Ethernet**).
2. Display filter: `udp.port == 9876`
3. **What to show:** No TCP handshake; `REQ:FILE:...`, `RESP:FOUND:...`, `1 KB` UDP data datagrams, and `ACK:<chunkIndex>` datagrams.
