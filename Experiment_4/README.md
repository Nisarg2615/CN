# Experiment 4: Error Detection Using CRC (Cyclic Redundancy Check)

## Problem We Are Solving
To detect burst and bit-level transmission errors in data frames using polynomial modulo-2 division (CRC). The sender appends a short CRC remainder to the data; the receiver divides the received frame by the same generator polynomial and checks whether the remainder is zero.

## Files
- `CRC.cpp`

## Important Parts of the Code
- **`XOR(data, generator, position)`:** Performs bit-by-bit XOR of `generator` against `data` starting at `position` (the core step of modulo-2 division).
- **`calculateCRC(data, generator)`:** Appends `generatorLength - 1` `'0'` bits to `data`, scans left-to-right calling `XOR` whenever `remainder[i] == '1'`, and returns the last `generatorLength - 1` bits as the CRC remainder.
- **`checkCRC(received, generator)`:** Runs the same modulo-2 division on `received` and checks the final `generatorLength - 1` bits. Returns `true` only if all remainder bits are `'0'`.
- **`isBinary(value)`:** Ensures inputs contain only `'0'` and `'1'`.

## How It Works
1. `main()` reads a binary `data` string and a binary `generator` (must start with `'1'` and have length ≥ 2).
2. `calculateCRC(data, generator)` computes the CRC bits and forms `transmitted = data + crc`.
3. You enter `received` at the Receiver prompt.
4. `checkCRC(received, generator)` prints `NO ERROR DETECTED` if the remainder is all zeros, or `ERROR DETECTED` otherwise.

## How to Run
```powershell
cd Experiment_4
g++ CRC.cpp -o CRC.exe
.\CRC.exe
```

## Inputs / Commands to Give
1. Enter binary data (e.g., `1101011011`).
2. Enter binary generator (e.g., `10011`).
3. Enter the received message (exact `Transmitted Data` for no error, or flip any bit to trigger `ERROR DETECTED`).

## Note on Wireshark
The current `CRC.cpp` runs as a single local console program (`cin`/`cout`) without socket networking, so it does not generate network packets for Wireshark on its own. (To demonstrate Wireshark traces in peer-to-peer mode, a Client/Server socket wrapper is needed to send the CRC frame over TCP/UDP.)
