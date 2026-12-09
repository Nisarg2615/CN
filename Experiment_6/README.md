# Experiment 6: Go-Back-N (GBN) Sliding Window Protocol

## Problem We Are Solving
Stop-and-Wait leaves the link idle while waiting for each ACK. **Go-Back-N (GBN)** improves throughput by allowing the sender to pipeline up to `N = 2^m - 1` unacknowledged frames, while the receiver keeps a window size of `1` (accepting only in-order frames and using cumulative ACKs).

## Files
- `Server_GBN.java`
- `Client_GBN.java`

## Important Parts of the Code
- **Configuration Handshake (`GBN:CONFIG:<m>:<totalFrames>`):** `Client_GBN` sends the sequence-bit width `m` and total frame count to `Server_GBN` on **TCP port `5000`**. Both sides compute `seqSpace = 1 << m` (`2^m`) and sender window size `N = seqSpace - 1`.
- **`Client_GBN.java`:** Sends frames formatted as `GBN:FRAME:<frameNumber>:<seqNo>` within the sliding window `[base, base + N - 1]` and retransmits all unacknowledged frames starting from `base` on timeout.
- **`Server_GBN.java`:**
  - Tracks `expectedFrame` (1-based) and `lastAckedFrame`.
  - Uses `Random` to simulate **25% frame loss** (`chance < 25`) and **15% ACK loss** (`ackChance < 15`) after a `300 ms` delay.
  - Accepts only `frameNumber == expectedFrame && seqNo == expectedSeq`; sends cumulative ACK `GBN:ACK:<nextExpectedSeq>:<lastAckedFrame>`.
  - Out-of-order frames are discarded and trigger a re-send of the last valid cumulative ACK.

## How It Works
1. `Client_GBN` sends `GBN:CONFIG:<m>:<totalFrames>` and then pipelines up to `N` frames.
2. `Server_GBN` accepts in-order frames and returns cumulative ACKs, or simulates loss by dropping a frame/ACK.
3. When a frame is dropped, subsequent out-of-order frames are discarded by `Server_GBN`, and `Client_GBN` times out and **goes back** to retransmit from the lost frame onward.

## How to Run
Open **two terminals** in `Experiment_6`:
```powershell
javac *.java

# Terminal 1 (Server first)
java Server_GBN

# Terminal 2 (Client)
java Client_GBN
```

## Inputs / Commands to Give
- Enter sequence bits `m` (e.g., `3` → `seqSpace = 8`, window size `N = 7`).
- Enter total number of frames to send (e.g., `10`).

## Wireshark (How to Show)
1. Capture on **Adapter for loopback traffic capture** (or **Wi-Fi / Ethernet**).
2. Display filter:
   ```text
   tcp.port == 5000
   ```
3. **What to show:** `GBN:CONFIG:...`, pipelined `GBN:FRAME:...` packets, cumulative `GBN:ACK:...` responses, and Go-Back-N retransmissions in **Follow → TCP Stream**.
