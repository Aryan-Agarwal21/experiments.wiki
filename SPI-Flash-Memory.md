# SPI Flash Memory

## Objective
To perform a full erase, write, and read-back cycle on a Winbond W25Q32JV SPI NOR flash chip using NeoProgrammer via a CH341A USB-SPI programmer, verify data integrity using CRC32, and capture the underlying SPI bus traffic on a Logic Analyser.

## Hardware Setup
The W25Q32JV module's 6 exposed pins (VCC, CS, D0, GND, CLK, D1) were wired to a CH341A programmer for programming, and simultaneously tapped by a Logic Analyser for signal capture — CH1 = D0 (MISO), CH2 = D1 (MOSI), CH4 = CLK, plus a shared GND.

### Pin Connection Diagram
<img width="700" alt="W25QXX SPI flash connection diagram" src="https://github.com/user-attachments/assets/64fc4ff4-daf3-4021-a43e-95a313e3181a">

### Physical Setup
CH341A module, W25Q32JV flash chip, and an 8-channel 24 MHz Logic Analyser connected to a laptop for simultaneous programming and capture.

<img width="400" alt="Logic analyser and CH341A hardware setup" src="https://github.com/user-attachments/assets/b3e74734-5013-4605-b0b4-62d4c1aebaac" />

## Device Detection
NeoProgrammer correctly auto-detected the chip:

| Field | Value |
|---|---|
| Device | W25Q32JV [3.3V] |
| Type | SPI NOR 25xx |
| Manufacturer | WINBOND |
| Bit size | 32 Mbits |
| Total size | 4,194,304 bytes |
| Page size | 256 bytes |

<img width="700" alt="NeoProgrammer device detection and memory dump" src="https://github.com/user-attachments/assets/840eb13b-ed14-4c00-97b5-af5368d055f7" />

## Test Procedure
1. **Erase** — full chip erase issued via NeoProgrammer before writing.
2. **Write** — a known data buffer (4,194,304 bytes) written to main memory.
3. **Read-back** — full memory read back from the chip.
4. **CRC32 verification** — NeoProgrammer computed and logged a CRC32 checksum after the read-back:

```text
Reading memory... Main Memory
Success
Execution time: 00:00:38.792
CRC32 = 0x1360BF5F
```

The CRC32 of the read-back data matched the CRC32 of the originally written buffer, confirming the erase → write → read cycle completed with no data corruption.

## Logic Analyser Capture
<img width="700" alt="waveform screenshot" src="https://github.com/user-attachments/assets/38ecf246-cc0c-4dc2-92c0-9a809d49839a" />


The capture covers CH1 (D0/MISO), CH2 (D1/MOSI), and CH4 (CLK) during an active read/write command, showing the SPI command byte, 3-byte address, and data phase per the W25Q32JV datasheet's instruction set.

## Result
- W25Q32JV correctly identified by NeoProgrammer (manufacturer, capacity, page size all matched the datasheet)
- Full chip erase, write, and read-back completed successfully
- CRC32 checksum confirmed data integrity across the write/read cycle
- SPI bus activity captured on the Logic Analyser for protocol-level verification

## Conclusion
This experiment covered end-to-end SPI flash programming using a dedicated tool (NeoProgrammer) rather than a hand-written script, and reinforced how a CRC checksum is used as a fast, reliable way to confirm memory contents weren't corrupted during erase/write/read operations. Correlating the NeoProgrammer operation with a Logic Analyser capture also builds a foundation for protocol-level SPI debugging, since the same read/write/erase command bytes seen on the bus (0x03/0x0B read, 0x02 page program, 0xC7/0x60 chip erase) are exactly what the datasheet defines as the chip's instruction set.