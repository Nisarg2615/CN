# Experiment 1: Line Coding Techniques

## Problem We Are Solving
Digital data (`0`s and `1`s) must be converted into electrical voltage levels (line codes) before transmission over a physical medium. Different line coding schemes solve problems like DC component buildup, baseline wander, and clock synchronization. This program simulates six standard line coding schemes as ASCII voltage waveforms (`+V`, `0`, `-V`).

## Files
- `LineCoding.cpp`

## Important Parts of the Code
- **Global state (`choice`, `inputbin`):** Stores the user's menu selection and input binary string.
- **`unipolarNRZ()`:** Uses only two levels (`+V` and `0V`). Prints `__` on the `+V` line for `'1'` and on the `0V` line for `'0'`.
- **`polarNRZL()` (Polar NRZ-Level):** Uses `+V` for `'1'` and `-V` for `'0'` (no `0V` level).
- **`polarNRZI()` (Polar NRZ-Inverted):** Tracks a `bool level` state (`true` = `+V`, `false` = `-V`). A `'0'` keeps the current voltage level; a `'1'` inverts `level` (`+V ↔ -V`).
- **`bipolar()` (Bipolar AMI):** Tracks `bool positive` to alternate `'1'` bits between `+V` and `-V`, while `'0'` always stays at `0V`.
- **`manchester()`:** Splits each bit into two half-bit intervals with a mandatory mid-bit transition: `'1'` is drawn high-to-low (`__  ` on `+V`, `  __` on `-V`), and `'0'` is drawn low-to-high (`  __` on `+V`, `__  ` on `-V`).
- **`diffmanchester()`:** Tracks `bool upperHalf`. For `'0'`, it toggles `upperHalf` at the **start** of the bit; for `'1'`, it does not. In both cases, it always toggles `upperHalf` in the **middle** of the bit for clock synchronization.
- **`main()`:** Runs a `while (choice != 7)` menu loop reading `choice` and `inputbin` and dispatching via `switch`.

## How It Works
1. The user selects one of the 6 line coding schemes from the menu and enters a binary bitstring (e.g., `1011001`).
2. The selected function iterates over each character in `inputbin` and prints the `+V`, `0`, and `-V` rows horizontally to form a readable waveform.

## How to Run
```powershell
cd Experiment_1
g++ LineCoding.cpp -o LineCoding.exe
.\LineCoding.exe
```

## Inputs / Commands to Give
1. Enter choice `1`–`6` (or `7` to exit).
2. Enter a binary string such as `1011001`.

## Wireshark
Not applicable (offline physical-layer waveform simulation).
