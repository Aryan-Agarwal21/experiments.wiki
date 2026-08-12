# SPI Flash Memory — CH341A, NeoProgrammer & Python

## Objective

To perform erase, write, and read-back cycles on an SPI NOR flash chip (marked `Winbond 25Q32JVSTQ2518`) two ways — first with NeoProgrammer via a CH341A USB-SPI programmer, then with a self-written Python driver that talks to the CH341A directly through its DLL — and along the way, investigate why the chip's own JEDEC ID doesn't match what its silkscreen marking says it should be.

Three phases:

```
Phase 1 — NeoProgrammer baseline           (GUI tool, full-chip erase/write, CRC32)
Phase 2 — Python identification investigation (0x9F / 0x90 / 0x5A SFDP)
Phase 3 — Python read / erase / program / verify driver
```

### Resources

- [`ch341_flash.py`](https://github.com/Aryan-Agarwal21/experiments/blob/main/spi-flash/ch341_flash.py) — the Phase 3 read/erase/program/verify driver
- [`capture.sal`](https://github.com/Aryan-Agarwal21/experiments/raw/main/spi-flash/capture.sal) — raw Logic 2 capture session, open in [Saleae Logic 2](https://www.saleae.com/downloads/) to inspect decoded transactions directly

---

## 1. Hardware

- **CH341A** USB-to-SPI programmer
- Flash marked **`WINBOND 25Q32JVSTQ2518`**, nominally a W25Q32JV (32 Mbit / 4 MiB, 3.3V SPI NOR)
- **8-channel 24 MHz Logic Analyzer** (Saleae Logic 2)

Flash and CH341A are both 3.3V — do not apply 5V to the flash.

### CH341A SPI4 pin mapping

```
CH341A pin    Function       Flash pin
D3            SCLK           CLK
D5            MOSI           DI / IO0
D7            MISO           DO / IO1
D0 / D1 / D2  Chip-select    CS#   (D0/CS0 used here)
GND           —              GND
3.3V          —              VCC
```

*(These are CH341A's own internal pin labels for its `CH341StreamSPI4` API, separate from the Logic Analyzer's probe channel numbers below — don't conflate the two "D0–D7" namespaces.)*

*(Pin connection diagram + physical setup photo go here.)*

![Physical setup](physical_setup.jpeg)

---

## 2. Phase 1 — NeoProgrammer Baseline

### Device Detection

| Field | Value |
|---|---|
| Device | W25Q32JV [3.3V] |
| Type | SPI NOR 25xx |
| Manufacturer | WINBOND |
| Bit size | 32 Mbits |
| Total size | 4,194,304 bytes |
| Page size | 256 bytes |

### Erase / Write / Read / CRC32

1. Full chip erase issued via NeoProgrammer
2. 4,194,304-byte buffer written to main memory
3. Full memory read back
4. CRC32 verification:

```
Reading memory... Main Memory
Success
Execution time: 00:00:38.792
CRC32 = 0x1360BF5F
```

CRC32 of the read-back matched the originally written buffer — no corruption across erase → write → read.

### Logic Analyzer channels (this capture only)

CH1 = D0 (MISO), CH2 = D1 (MOSI), CH4 = CLK, shared GND. This channel assignment applies to this NeoProgrammer capture specifically — see Phase 3 for a separate capture with a different probe layout.

---

## 3. Phase 2 — Python Identification Investigation

Before writing the erase/program driver, a separate exploratory script (`test_ch341(2).py`) was used to work out what the flash's SPI identification commands actually return, because the chip's behavior turned out not to match its own marking.

### Setup

- Python 64-bit, loading `C:\Windows\System32\CH341DLLA64.DLL` via `ctypes`
- `CH341OpenDevice(0)` confirmed the USB link (handle 476)
- `CH341SetStream(0, 0x80)` → MSB-first, lowest SPI clock
- Confirmed early: **`CH341StreamSPI4()` caps a transaction at 32 bytes** — every command below is chunked around that limit

### JEDEC ID (`0x9F`)

Sent `9F 00 00 00`, repeated 5 times, consistently returned:

```
FE 20 40 16
```

Meaningful bytes (dropping the leading response byte): `20 40 16`

Expected for a genuine Winbond W25Q32JV: `EF 40 16` (`EF` = Winbond manufacturer ID, `40` = memory type, `16` = capacity). The manufacturer byte doesn't match.

### Manufacturer/Device ID (`0x90`)

Sent `90 00 00 00 00 00`, returned:

```
FF FF FF FE 20 15
```

Meaningful bytes: `20 15` — again inconsistent with a standard Winbond response, and again starting with `20`.

### SFDP (`0x5A`)

First attempt tried to read 256 bytes in a single `CH341StreamSPI4()` call — invalid, since the API caps transactions at ~32 bytes. Corrected to read in chunks of `5` header/address bytes + `27` data bytes = 32 bytes per transaction (command + 24-bit address + dummy byte + data).

Read 256 bytes total. First 4 bytes came back as `53 46 44 50` — ASCII `"SFDP"`, the standard signature, confirming the flash implements JEDEC SFDP discovery:

```
0000: 53 46 44 50 00 01 01 FF 00 00 01 09 30 00 00 FF
0010: 20 00 01 04 60 00 00 FF FF FF FF FF FF FF FF FF
0020: FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF FF
0030: E5 20 F1 FF FF FF FF 01 44 EB 08 6B 08 3B 04 BB
0040: FE FF FF FF FF FF 00 FF FF FF 42 EB 0C 20 0F 52
0050: 10 D8 00 FF FF FF FF FF FF FF FF FF FF FF FF FF
0060: 00 36 00 23 9F F9 77 64 00 F8 FF FF FF FF FF FF
0070–00F0: FF (unused)
```

**Header interpretation** (`53 46 44 50 00 01 01 FF`): signature `SFDP`, revision 1.0, 2 parameter tables.

**Parameter header 1** (`00 00 01 09 30 00 00 FF`): Parameter ID `0xFF00`, revision 1.0, table length 9 DWORDs (36 bytes), table address `0x000030`.

**Parameter header 2** (`20 00 01 04 60 00 00 FF`): Parameter ID `0xFF20`, revision 1.0, table length 4 DWORDs (16 bytes), table address `0x000060`.

**Basic parameter table at `0x30`** (36 bytes, `E5 20 F1 FF ... 10 D8 00 FF`) decodes to a density of 33,554,432 bits = 4.00 MiB — consistent with a W25Q32-class device.

### Conclusion of the identification investigation

| Check | Result |
|---|---|
| Physical marking | `Winbond 25Q32JVSTQ2518` |
| `0x9F` JEDEC ID | `20 40 16` (expected `EF 40 16`) |
| `0x90` Manufacturer/Device ID | `20 15` (non-standard) |
| `0x5A` SFDP signature | `SFDP` ✅, decodes to a 4 MiB device |
| NeoProgrammer auto-detect | Offered **M45PE32 / XM25QH32B / XM25QE32B** — did not auto-select W25Q32JV |
| Manual W25Q32JV selection in NeoProgrammer | Programming ✅, verification ✅ |

**Don't conclude "this is definitely an XMC chip"** just from `20 40 16`. The marking says Winbond, and manually selecting the W25Q32JV profile in NeoProgrammer programs and verifies successfully — so the chip is at least electrically/functionally compatible with that programming algorithm even though its ID bytes don't match standard Winbond values. Plausible explanations: a re-marked/re-badged part, a compatible clone die, or otherwise unusual ID behavior. The exact silicon identity was not conclusively established — this is documented as an open anomaly, not a solved mystery.

---

## 4. Phase 3 — Python Read / Erase / Program / Verify Driver

Once identification was understood, a cleaner driver ([`ch341_flash.py`](https://github.com/Aryan-Agarwal21/experiments/blob/main/spi-flash/ch341_flash.py)) was written implementing the actual memory operations.

### Architecture

```
Python application
        │
        ▼
     ctypes
        │
        ▼
 CH341DLLA64.DLL
        │
        ▼
      CH341A
        │
        ▼
        SPI
        │
        ▼
    SPI Flash
```

Two classes:

```
CH341                          SPIFlash
 ├── _load_dll()                ├── read_status()
 ├── open() / close()           ├── wait_until_ready()
 └── transfer()                 ├── write_enable()
                                 ├── read_jedec_id()
                                 ├── read()
                                 ├── sector_erase()
                                 ├── program_page()
                                 ├── write()
                                 └── verify()
```

`CH341` wraps `CH341OpenDevice` / `CH341SetStream` / `CH341StreamSPI4`. `SPIFlash` builds flash commands on top of it, chunking every read/program transaction to `CH341_MAX_TRANSFER - 4 = 28` bytes of payload (4 bytes reserved for command + 24-bit address).

### Commands used in this driver

| Command | Function | Used |
|---|---|---|
| `0x9F` | Read JEDEC ID | ✅ |
| `0x03` | Read Data | ✅ |
| `0x05` | Read Status Register-1 | ✅ |
| `0x06` | Write Enable | ✅ |
| `0x20` | 4 KiB Sector Erase | ✅ |
| `0x02` | Page Program | ✅ |

*(`0x90` and `0x5A` were used only in the Phase 2 identification investigation, not in this driver.)*

### Logic Analyzer channels (this capture only)

This is a separate capture from Phase 1's, with its own probe layout: **D0 = SPI-MOSI, D1 = SPI-MISO, D4 = SPI-Clock**. Shows a `0x03` READ (command + 3-byte address on MOSI, data returned on MISO) followed by a `0x05` READ STATUS poll. Gaps between bursts correspond to internal erase/program time while the driver polls the status register for the BUSY bit to clear.

![LA capture](LA_waveform_Screenshot.png)

Raw capture session: [`capture.sal`](https://github.com/Aryan-Agarwal21/experiments/raw/main/spi-flash/capture.sal) — open in Logic 2 to step through every transaction and decoded byte directly, rather than relying on the screenshot alone.

*(Confirm exact decoded byte values directly in Logic 2 before finalizing any byte-by-byte walkthrough here.)*

### Test run

```
JEDEC ID: 20 40 16

Reading original data at 0x000000...
000000  00 00 00 02 00 01 02 03 08 09 08 03 04 05 0C 07
000010  00 10 10 13 10 11 04 11 10 08 12 0B 00 00 12 02

Erasing sector at 0x000000...
Sector erased at 0x000000

Programming test pattern...
Programmed 32 bytes at 0x000000

Reading back programmed data...
000000  00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F
000010  10 11 12 13 14 15 16 17 18 19 1A 1B 1C 1D 1E 1F

✓ Verification PASSED
```

Test pattern was `00..1F` (32 sequential bytes) written to sector 0, verified byte-for-byte on read-back.

![Python output](python_output_screenshot.png)

---

## 5. NeoProgrammer vs Python

| Operation | NeoProgrammer | Python |
|---|:---:|:---:|
| Read JEDEC/ID | ✅ | ✅ (plus 0x90 + SFDP investigation) |
| Read | ✅ | ✅ |
| Sector erase | — (full-chip only) | ✅ (4 KiB granularity) |
| Page program | ✅ | ✅ |
| Read-back | ✅ | ✅ |
| Verify | ✅ (CRC32) | ✅ (byte compare) |

---

## 6. Known Limitations

- `SPIFlash.write()` currently assumes the target region has already been erased — it doesn't erase automatically before programming.
- No CLI/`.bin` file input yet — addresses and data are hardcoded in `main()`.
- No full-chip backup/read routine.
- The chip's exact silicon identity (vs. its Winbond marking) remains unresolved — see Phase 2.

### Future Work

- Accept a `.bin` file for programming, with automatic sector-range calculation
- Full-chip read/backup mode
- Progress reporting for larger writes
- CRC32 verification to match the NeoProgrammer workflow
- Combined write = erase + program + verify in one call

---

## Conclusion

Phase 1 confirms the chip and wiring work correctly under a known-good GUI tool. Phase 2 dug into why the chip's own JEDEC/SFDP responses don't match its Winbond marking — an open identification anomaly, not fully resolved, but well characterized (`0x9F`→`20 40 16`, `0x90`→`20 15`, valid `SFDP` signature decoding to a 4 MiB part). Phase 3 reimplements the actual read/erase/program/verify cycle directly against the CH341A's SPI stream interface in Python, working within its 32-byte transaction limit, and a 32-byte erase→program→read→verify round trip passed exactly.
