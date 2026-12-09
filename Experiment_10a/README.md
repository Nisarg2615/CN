# Experiment 10(a): TCP Berkeley Sockets — Hello Message

## Problem We Are Solving
Demonstrate basic reliable, connection-oriented two-way message exchange between a client and server over TCP Berkeley sockets.

## Files
- `ServerTCP.java`
- `ClientTCP.java`

## Important Parts of the Code
- **`ServerTCP.java`:**
  - `ServerSocket ss = new ServerSocket(3333)` binds to **TCP port `3333`** and `ss.accept()` waits for a client.
  - `DataInputStream` (`readUTF()`) and `DataOutputStream` (`writeUTF()`) read/write length-prefixed UTF strings.
  - `BufferedReader br` reads the server operator's reply from `System.in`.
- **`ClientTCP.java`:**
  - `Socket s = new Socket("127.0.0.1", 3333)` initiates the TCP connection.
  - Loops reading user input, sending it via `writeUTF()`, and printing the server's `readUTF()` reply until `"stop"` is entered.

## How It Works
1. `ServerTCP` listens on port `3333`.
2. `ClientTCP` connects, completing the TCP 3-way handshake.
3. Client sends a message → Server prints `"client says: ..."` and reads a reply from keyboard → Client prints the reply.
4. Typing `"stop"` ends the `while (!str.equals("stop"))` loop and closes streams/sockets.

## How to Run
Open **two terminals** in `Experiment_10a`:
```powershell
javac *.java

# Terminal 1 (Server first)
java ServerTCP

# Terminal 2 (Client)
java ClientTCP
```

## Inputs / Commands to Give
1. Type `Hello` in `ClientTCP`, press Enter.
2. Type `Hi there!` in `ServerTCP`, press Enter.
3. Type `stop` to exit.

## Wireshark (How to Show)
1. Capture on **Adapter for loopback traffic capture** (or **Wi-Fi / Ethernet**).
2. Display filter: `tcp.port == 3333`
3. **What to show:** `SYN` / `SYN-ACK` / `ACK` handshake, `PSH, ACK` packets carrying the UTF strings, and **Follow → TCP Stream** showing the conversation.
