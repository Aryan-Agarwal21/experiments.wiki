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

<img src="https://github.com/user-attachments/assets/f64e084e-ccf6-4327-bad5-7579ffba6c25" width="800">

### Hardware Setup

<img src="https://github.com/user-attachments/assets/3e2e7e24-da37-417b-8936-681d8f3968b0" width="700">

## YAT Configuration

YAT was used as the terminal application on both PCs.

Both terminals were configured with matching UART communication parameters and connected through their respective PL2303 adapters.

### Two-PC Setup

<img src="https://github.com/user-attachments/assets/5d8a4b4c-caf0-4f60-913f-12cd4a5a6e19" width="700">

<img src="https://github.com/user-attachments/assets/7893bb52-eb51-4252-a3e6-1d6301c889d4" width="700">

### YAT Communication

Data was transmitted from one YAT terminal and successfully received on the other terminal.

<img src="https://github.com/user-attachments/assets/a6d22f1b-ac20-4930-aa1c-da36606aee73" width="800">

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

https://github.com/user-attachments/assets/c8b4230f-b892-4c49-bc3d-5db4d49c9bb4


## Conclusion

The experiment provided practical understanding of UART communication, USB-to-TTL adapters, TX/RX signal connections, and serial terminal communication using YAT.