# Experiment 12(b): TCP Socket Programming — Video File Transfer

## Problem We Are Solving
Transfer larger binary video files reliably over TCP sockets using buffered chunk streaming, metadata framing, and format validation.

## Files
- `Sender.java`
- `Receiver.java`

## Important Parts of the Code
- **`Sender.java`:** Connects to `localhost:5000`, sends `file.getName()` (`writeUTF`) and `file.length()` (`writeLong`), and streams the video file in **4096-byte** chunks.
- **`Receiver.java`:** Listens on **TCP port `5000`**, validates `.mp4`, `.mkv`, `.avi`, `.mov` (or audio formats), and writes the incoming byte stream to `received_<fileName>`.

## How It Works
1. `Receiver` accepts the TCP connection on port `5000`.
2. `Sender` transmits metadata followed by 4 KB binary chunks until EOF.
3. `Receiver` reads the exact `fileSize` bytes and flushes `received_<fileName>` to disk.

## How to Run
Open **two terminals** in `Experiment_12b`:
```powershell
javac *.java

# Terminal 1 (Receiver first)
java Receiver

# Terminal 2 (Sender)
java Sender
```

## Inputs / Commands to Give
- Enter the path/name of an `.mp4`, `.mkv`, `.avi`, or `.mov` file when prompted by `Sender`.

## Wireshark (How to Show)
1. Capture on **Adapter for loopback traffic capture** (or **Wi-Fi / Ethernet**).
2. Display filter: `tcp.port == 5000`
3. **What to show:** Continuous TCP segments, TCP flow-control window (`Win=...`), and throughput via **Statistics → I/O Graphs** or **Conversations → TCP**.
