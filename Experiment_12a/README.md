# Experiment 12(a): TCP Socket Programming — Audio File Transfer

## Problem We Are Solving
Transfer binary audio files reliably over TCP sockets by sending file metadata (name and size) ahead of the raw byte stream and validating media formats on the receiver.

## Files
- `Sender.java`
- `Receiver.java`

## Important Parts of the Code
- **`Sender.java`:**
  - Prompts for a file path, verifies `file.exists() && file.isFile()`, and connects to `localhost:5000`.
  - Sends metadata first: `dataOut.writeUTF(file.getName())` and `dataOut.writeLong(file.length())`.
  - Streams file bytes in a **4096-byte (`4 KB`)** buffer via `FileInputStream`.
- **`Receiver.java`:**
  - Listens on **TCP port `5000`**, reads `fileName` and `fileSize`.
  - Validates extension (`isAudio`: `.mp3`, `.wav`, `.aac`; `isVideo`: `.mp4`, `.mkv`, `.avi`, `.mov`) and rejects unsupported files.
  - Saves the file as `"received_" + fileName` so local testing in the same folder does not overwrite the source file.

## How It Works
1. `Receiver` waits on port `5000`.
2. `Sender` sends `fileName` + `fileSize`, then streams the binary audio payload.
3. `Receiver` validates the extension, reads `fileSize` bytes, and writes `received_<fileName>`.

## How to Run
Open **two terminals** in `Experiment_12a`:
```powershell
javac *.java

# Terminal 1 (Receiver first)
java Receiver

# Terminal 2 (Sender)
java Sender
```

## Inputs / Commands to Give
- Enter the path/name of an `.mp3`, `.wav`, or `.aac` file when prompted by `Sender`.

## Wireshark (How to Show)
1. Capture on **Adapter for loopback traffic capture** (or **Wi-Fi / Ethernet**).
2. Display filter: `tcp.port == 5000`
3. **What to show:** TCP 3-way handshake followed by bulk TCP data segments (`Len=...`) and ACKs; check **Statistics → Conversations → TCP** for total bytes transferred.
