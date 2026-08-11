# UART Communication

## Objective

To establish UART serial communication between two PCs using two PL2303 USB-to-TTL adapters and verify bidirectional data transmission using YAT.

## Hardware Setup

Two PL2303 USB-to-TTL adapters were connected between two USB hosts.

The UART signals were connected as follows:

| Adapter #1 | Adapter #2 |
|---|---|
| TXD | RXD |
| RXD | TXD |
| GND | GND |

The TX and RX lines are crossed, while a common ground is shared between both adapters.

### Connection Diagram

![PL2303 USB Host Connection Diagram](https://github.com/user-attachments/assets/f64e084e-ccf6-4327-bad5-7579ffba6c25)

### Hardware Setup

![PL2303 Physical Connection](https://github.com/user-attachments/assets/3e2e7e24-da37-417b-8936-681d8f3968b0)

## YAT Configuration

YAT was used as the terminal application on both PCs.

Both terminals were configured with matching UART communication parameters and connected through their respective PL2303 adapters.

### Two-PC Setup

![Two PC UART Setup 1](https://github.com/user-attachments/assets/5d8a4b4c-caf0-4f60-913f-12cd4a5a6e19)
![Two PC UART Setup 2](https://github.com/user-attachments/assets/85201e57-75d9-465a-a49e-dea22ba4eb37)

### YAT Communication

Data was transmitted from one YAT terminal and successfully received on the other terminal.

![YAT Communication](https://github.com/user-attachments/assets/a6d22f1b-ac20-4930-aa1c-da36606aee73)

## Result

Bidirectional UART communication was successfully established between the two PCs.

The experiment verified:

- TX → RX communication
- RX → TX communication
- Common ground requirement
- Serial communication using YAT
- USB-to-TTL UART interfacing using PL2303

## Screen Recording

A screen recording of the UART communication test is included as supporting evidence.

## Conclusion

The experiment provided practical understanding of UART communication, USB-to-TTL adapters, TX/RX signal connections, and serial terminal communication using YAT.