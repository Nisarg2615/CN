# Experiment 11(a): TCP Socket Programming — Arithmetic Calculator

## Problem We Are Solving
Build a client–server RPC-style application over TCP sockets where the client sends arithmetic expressions and the server parses, computes, and returns the result.

## Files
- `ServerTCP.java`
- `ClientTCP.java`

## Important Parts of the Code
- **`ServerTCP.java`:**
  - Listens on **TCP port `3333`**, reads expressions via `din.readUTF()`, and sends answers via `dout.writeUTF()`.
  - **`calculate(String expr)`:** Scans for the operator (`+`, `-`, `*`, `/`, `%`, `^`) after index `0` (supporting both `10 + 5` and `10+5`), parses `num1` and `num2` as `double`, checks division/modulo by zero, and formats whole-number results without `.0`.
- **`ClientTCP.java`:**
  - Connects to `127.0.0.1:3333`, reads expressions from the user, sends them to the server, and prints the returned result until `"stop"`.

## How It Works
1. `ClientTCP` sends an expression string (e.g., `"2 ^ 8"`).
2. `ServerTCP.calculate()` splits around the operator, evaluates `Math.pow(2, 8)`, and returns `"256"`.
3. Loop continues until `"stop"` is sent.

## How to Run
Open **two terminals** in `Experiment_11a`:
```powershell
javac *.java

# Terminal 1 (Server first)
java ServerTCP

# Terminal 2 (Client)
java ClientTCP
```

## Inputs / Commands to Give
- Enter expressions like `10 + 5`, `20 / 4`, `15 % 4`, `2 ^ 8`.
- Enter `stop` to exit.

## Wireshark (How to Show)
1. Capture on **Adapter for loopback traffic capture** (or **Wi-Fi / Ethernet**).
2. Display filter: `tcp.port == 3333`
3. **What to show:** **Follow → TCP Stream** displaying each expression sent by the client and the computed result returned by the server.
