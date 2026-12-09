# Experiment 3: Error Detection and Correction Using Hamming Code

## Problem We Are Solving
Bits transmitted over a noisy channel can flip (`0 ↔ 1`). Hamming Code solves **single-bit error detection and automatic correction** by embedding redundant parity bits at power-of-2 positions (`1, 2, 4, 8, ...`) so the receiver can compute the exact corrupted bit position and flip it back.

## Files
- `HammingCode.cpp`

## Important Parts of the Code
- **`parity(first, second, third, fourth)`:** Computes even parity (XOR of 4 bit characters) and returns `'0'` or `'1'`.
- **`hammingEncode(data)`:**
  - For **4-bit data**, computes 3 parity bits (`p1`, `p2`, `p4`) and returns a **7-bit** Hamming codeword.
  - For **7-bit data**, computes 4 parity bits (`p1`, `p2`, `p4`, `p8`) and returns an **11-bit** Hamming codeword.
- **`findErrorPosition(code)`:** Iterates over each parity position (`1, 2, 4, 8, ...`), XORs all bit positions where `(position & parityPosition) != 0`, and accumulates `error += parityValue * parityPosition`. The resulting integer is `0` if valid, or the **1-based index** of the flipped bit.
- **`hammingDecode(code)`:** Calls `findErrorPosition(code)`. If `errorPosition != 0`, it flips `code[errorPosition - 1]` to correct the error.
- **`extractData(code)`:** Skips power-of-2 parity positions (`(position & (position - 1)) != 0`) to recover the original data bits.
- **`isBinary(value)`:** Validates that the input contains only `'0'` and `'1'`.

## How It Works
1. `main()` reads a 4-bit or 7-bit binary string and encodes it via `hammingEncode(data)`.
2. It prints the encoded Hamming codeword (Sender side).
3. You enter a received codeword (either identical or with 1 bit flipped).
4. `hammingDecode(received)` detects the error position, corrects the bit, and `extractData(corrected)` prints the recovered original data.

## How to Run
```powershell
cd Experiment_3
g++ HammingCode.cpp -o HammingCode.exe
.\HammingCode.exe
```

## Inputs / Commands to Give
1. Enter 4-bit or 7-bit binary data (e.g., `1011`).
2. Enter the received codeword (e.g., flip 1 bit from the printed Hamming code to test correction).

## Note on Wireshark
The current `HammingCode.cpp` runs as a single local console program (`cin`/`cout`) without socket networking, so it does not generate network packets for Wireshark on its own. (To demonstrate Wireshark traces in peer-to-peer mode, a Client/Server socket wrapper is needed to send the encoded codeword over TCP/UDP.)
