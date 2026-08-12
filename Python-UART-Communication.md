# Python UART Communication

## Objective
To transmit and receive serial data between two PCs by sending messages from a Python script (using `pyserial`) over UART and verifying reception on a YAT terminal, and vice versa — confirming full bidirectional communication between a script and a terminal application.

## Hardware Setup
Same physical setup as [UART Communication](https://github.com/Aryan-Agarwal21/experiments/wiki/UART-Communication): two USB-to-TTL UART adapters connected laptop-to-laptop, TX/RX crossed, common GND.

| PC 1 (Python) | PC 2 (YAT) |
|---|---|
| COM8 | COM7 / COM9 |
| TXD → | RXD |
| RXD ← | TXD |
| GND | GND |

### Two-Laptop Setup
<img width="700" alt="1000072058" src="https://github.com/user-attachments/assets/9a6da6a8-aa00-42cb-9a33-62d9e0965ede" />

## Python Script
`uart_tx.py` — opens a serial port with `pyserial`, sends user-typed messages, and listens for a response on the same port.

```python
import serial
import time

ser = serial.Serial(
    port="COM9",
    baudrate=9600,
    bytesize=serial.EIGHTBITS,
    parity=serial.PARITY_NONE,
    stopbits=serial.STOPBITS_ONE,
    timeout=1
)

print(f"Connected to {ser.port} at {ser.baudrate} baud.")
time.sleep(2)

try:
    while True:
        tx_data = input("Enter message: ")
        ser.write((tx_data + "\r\n").encode("utf-8"))
        print(f"Sent: {tx_data}")

        if ser.in_waiting > 0:
            rx_data = ser.readline().decode("utf-8", errors="ignore").strip()
            print(f"Received: {rx_data}")

except KeyboardInterrupt:
    print("\nExiting...")

finally:
    ser.close()
```

**Configuration:** 9600 baud, 8 data bits, no parity, 1 stop bit — matched on both ends.

## Test 1 — Python → YAT
The Python script sent `hi` from COM8/COM9, which appeared instantly on the YAT terminal (COM9 side) as `hi`. A reply typed in YAT (`HELLO from com 9`) was echoed back and printed by the Python console as `Received: HELLO from com_9`.

<img width="700" alt="Screenshot 2026-08-12 103234" src="https://github.com/user-attachments/assets/3a7aab88-aa70-4bca-bb5d-16a5d8056bab" />

## Test 2 — Two-Laptop Bidirectional Test
Repeated the same test across two separate laptops (Python on one, YAT on the other) to confirm the link works over a full physical UART connection, not just loopback on one machine. Both `HELLO from com 9` (YAT → Python) and `hello from com 7` (Python → YAT) were exchanged successfully.

## Result
- Python (`pyserial`) successfully transmitted data over UART to a YAT terminal
- YAT successfully transmitted data back, received and decoded correctly by the Python script
- Verified across two independent laptops with separate USB-UART adapters
- Confirmed matching baud rate/frame settings are essential — a port/baud mismatch initially threw a `SerialException` (visible in the terminal screenshot) before the correct COM port was set

## Screen Recording
A screen recording of the live Python ↔ YAT exchange is included as supporting evidence.

https://github.com/user-attachments/assets/1cd6dc35-fa0d-4bc4-9a8d-08f89e330405

## Conclusion
This experiment demonstrated how to control UART hardware programmatically using Python's `pyserial` library, going beyond terminal-only tools like YAT/Putty. It reinforced understanding of serial frame parameters (baud rate, data bits, parity, stop bits) and showed that a script-driven endpoint can interoperate seamlessly with a manual terminal endpoint — a pattern directly reusable for automated I2C/SPI EEPROM read-write testing next.