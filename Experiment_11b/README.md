# Experiment 11(b): TCP Socket Programming — Trigonometric Calculator

## Problem We Are Solving
Extend the TCP client–server calculator to evaluate trigonometric functions (`sin`, `cos`, `tan`, `cot`, `sec`, `cosec`) in degrees or radians, including handling undefined asymptotes (like `tan 90°`).

## Files
- `ServerTCP.java`
- `ClientTCP.java`

## Important Parts of the Code
- **`ServerTCP.java`:**
  - Listens on **TCP port `3333`**.
  - **`calculateTrig(String input)`:**
    - Normalizes formats like `"sin 30"`, `"sin(30)"`, `"tan 60 deg"`, `"sin 1.57 rad"`.
    - Defaults to degrees (`Math.toRadians(angle)`) unless `"rad"` is specified.
    - Guards against asymptotes (`tan`/`sec` at `90°`/`270°`, `cot`/`cosec` at `0°`/`180°`/`360°`).
    - Rounds tiny floating-point noise (`< 1e-12`) to `0.0`, `1.0`, or `-1.0` and formats to 6 decimal places.
- **`ClientTCP.java`:** Connects to `127.0.0.1:3333`, sends user queries, and prints results until `"stop"`.

## How It Works
1. `ClientTCP` sends a trig query (e.g., `sin 30`).
2. `ServerTCP.calculateTrig()` converts `30°` to radians, computes `Math.sin(...)`, cleans floating-point precision, and returns `"0.500000"`.

## How to Run
Open **two terminals** in `Experiment_11b`:
```powershell
javac *.java

# Terminal 1 (Server first)
java ServerTCP

# Terminal 2 (Client)
java ClientTCP
```

## Inputs / Commands to Give
- Enter queries like `sin 30`, `cos 45`, `tan 90`, `sin 1.57 rad`, `cosec 30`.
- Enter `stop` to exit.

## Wireshark (How to Show)
1. Capture on **Adapter for loopback traffic capture** (or **Wi-Fi / Ethernet**).
2. Display filter: `tcp.port == 3333`
3. **What to show:** **Follow → TCP Stream** showing the trig request strings and server responses.
