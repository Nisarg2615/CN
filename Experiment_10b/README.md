# Experiment 10(b): TCP Berkeley Sockets — Document & Text File Transfer

## Problem We Are Solving
Transfer document/text files reliably from a server to a client over a TCP socket while validating file types and handling missing or unsupported files cleanly.

## Files
- `ServerTCP.java`
- `ClientTCP.java`

## Important Parts of the Code
- **`ServerTCP.java`:**
  - Listens on **TCP port `3333`**.
  - **`isDocumentOrTextFile(filename)`:** Explicitly blocks media/binary extensions (`.mp3`, `.mp4`, `.jpg`, `.exe`, `.zip`, etc.) and allows only document/text formats (`.txt`, `.pdf`, `.docx`, `.doc`, `.rtf`, `.odt`, `.csv`, `.tsv`, `.md`, `.log`, `.json`, `.xml`, `.html`).
  - Sends status codes via `writeUTF`: `"UNSUPPORTED_TYPE"`, `"FILE_NOT_FOUND"`, or `"FILE_FOUND"` followed by `writeLong(fileSize)` and raw file bytes in **4096-byte** chunks.
- **`ClientTCP.java`:**
  - Connects to `127.0.0.1:3333`, sends requested filename, checks the status response, and saves incoming bytes locally if `"FILE_FOUND"`.

## How It Works
1. `ClientTCP` sends a filename to `ServerTCP` (or `"stop"` to quit).
2. `ServerTCP` checks `isDocumentOrTextFile()` and `file.exists()`.
3. If valid, `ServerTCP` sends `"FILE_FOUND"`, the file length, and streams the file in 4 KB chunks.
4. `ClientTCP` reads the exact byte count and writes the file to disk.

## How to Run
Open **two terminals** in `Experiment_10b`:
```powershell
javac *.java

# Terminal 1 (Server first)
java ServerTCP

# Terminal 2 (Client)
java ClientTCP
```

## Inputs / Commands to Give
- Place a test file (e.g., `test.txt`) in `Experiment_10b` and enter `test.txt` in `ClientTCP`.
- Try entering an `.mp3` or `.jpg` to verify `UNSUPPORTED_TYPE` rejection, or `stop` to exit.

## Wireshark (How to Show)
1. Capture on **Adapter for loopback traffic capture** (or **Wi-Fi / Ethernet**).
2. Display filter: `tcp.port == 3333`
3. **What to show:** Control strings (`FILE_FOUND`) + file data segments in **Follow → TCP Stream**.
