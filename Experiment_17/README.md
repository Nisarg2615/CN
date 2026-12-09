# Experiment 17: Wireshark Hex Packet Format Analyzer

## Problem We Are Solving
To understand how network protocols are laid out byte-by-byte inside a raw captured frame. This program takes a raw hexadecimal packet dump (from Wireshark) and manually decodes the **Ethernet II**, **IPv4 / IPv6**, and **TCP / UDP** headers using bitwise shifts and masks.

## Files
- `PacketAnalyzer.java`

## Important Parts of the Code
- **`main(String[] args)`:** Strips spaces/colons from `args[0]` (or uses a built-in default UDP loopback hex frame if no argument is passed), converts hex to `byte[]` via `hexStringToByteArray()`, and calls `parsePacket()`.
- **`parsePacket(byte[] packet)`:** Reads the 14-byte **Ethernet II** header (Dest MAC at `0..5`, Src MAC at `6..11`, EtherType at `12..13`), handles `0x8100` 802.1Q VLAN tags if present, and dispatches `0x0800` to `parseIPv4()` or `0x86DD` to `parseIPv6()`.
- **`parseIPv4(byte[] packet, int offset)`:** Extracts IP version, `ipHeaderLength` (`(byte & 0x0F) * 4`), total length, TTL, protocol (`6` = TCP, `17` = UDP), and Src/Dst IPv4 addresses, then jumps `offset + ipHeaderLength` to `parseTransportLayer()`.
- **`parseIPv6(byte[] packet, int offset)`:** Extracts version, payload length, next header, hop limit, and 128-bit Src/Dst IPv6 addresses, jumping `offset + 40` to `parseTransportLayer()`.
- **`parseTransportLayer(...)`:**
  - For **UDP (`17`)**: Decodes Src Port, Dst Port, and UDP Length.
  - For **TCP (`6`)**: Decodes Src Port, Dst Port, 32-bit Sequence Number, 32-bit Ack Number, and TCP Header Length.

## How It Works
1. Converts a hex string into a raw byte array.
2. Walks the byte array using protocol header offsets (Ethernet → IP → TCP/UDP) and prints each decoded header field.

## How to Run
```powershell
cd Experiment_17
javac PacketAnalyzer.java

# Option 1: Built-in sample packet
java PacketAnalyzer

# Option 2: Live packet copied from Wireshark
java PacketAnalyzer <hex_stream>
```

## Inputs / Commands to Give
- To test a real captured packet: in Wireshark, right-click any Ethernet/IPv4/IPv6 TCP or UDP packet → **Copy → ...as a Hex Stream**, and pass it as `args[0]`.

## Wireshark (How to Show)
Compare Wireshark's **Packet Details** pane for the copied packet side-by-side with `PacketAnalyzer`'s terminal output to verify MACs, EtherType, IP version/protocol/addresses, and TCP/UDP ports/seq/ack match.
