# Experiment 7: Selective Repeat (SR) Sliding Window Protocol

## Problem We Are Solving
In Go-Back-N, losing one frame forces retransmission of the entire window. **Selective Repeat (SR)** solves this wasted bandwidth by giving the receiver its own window (`W = 2^(m-1)`) and buffer so out-of-order frames are saved and individually acknowledged, and **only the lost frame** is retransmitted.

## Files
- `Server_SR.java`
- `Client_SR.java`

## Important Parts of the Code
- **Configuration Handshake (`SR:CONFIG:<m>:<totalFrames>`):** `Client_SR` sends `m` and `totalFrames` to `Server_SR` on **TCP port `5000`**. Both sides set `seqSpace = 1 << m` and symmetric window size `W = 1 << (m - 1)` (`2^(m-1)`).
- **`Server_SR.java`:**
  - Maintains `rcvBase` and `boolean[] receivedBuffer` of size `totalFrames + 1`.
  - Uses `Random` to simulate **25% frame loss** and **15% individual ACK loss** after a `250 ms` delay.
  - When a frame arrives inside `[rcvBase, rcvBase + W - 1]`, it marks `receivedBuffer[frameNumber] = true` and sends an **individual ACK**: `SR:ACK:<seqNo>:<frameNumber>`.
  - When `frameNumber == rcvBase`, it delivers all contiguous buffered frames to the application layer and slides `rcvBase` forward.
- **`Client_SR.java`:** Tracks per-frame timers/ACKs and selectively retransmits only unacknowledged frames.

## How It Works
1. `Client_SR` sends `SR:CONFIG:<m>:<totalFrames>` and transmits frames within its window.
2. If Frame 2 is lost, Frame 3 and Frame 4 are still **buffered** by `Server_SR` and individually ACKed (`SR:ACK:...`).
3. `Client_SR` only retransmits Frame 2; once Frame 2 arrives, `Server_SR` delivers Frames 2, 3, and 4 together and slides `rcvBase` past them.

## How to Run
Open **two terminals** in `Experiment_7`:
```powershell
javac *.java

# Terminal 1 (Server first)
java Server_SR

# Terminal 2 (Client)
java Client_SR
```

## Inputs / Commands to Give
- Enter sequence bits `m` (e.g., `3` → `seqSpace = 8`, window size `W = 4`).
- Enter total number of frames (e.g., `10`).

## Wireshark (How to Show)
1. Capture on **Adapter for loopback traffic capture** (or **Wi-Fi / Ethernet**).
2. Display filter:
   ```text
   tcp.port == 5000
   ```
3. **What to show:** `SR:CONFIG:...`, individual `SR:ACK:<seq>:<frame>` messages, and selective retransmission of only missing frames in **Follow → TCP Stream**.
