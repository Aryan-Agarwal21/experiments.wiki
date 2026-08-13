# Embedded Systems Lab Experiments
This wiki documents hands-on experiments in **embedded systems, communication protocols, memory interfacing, and hardware debugging**.
The experiments cover **I2C, SPI, UART, Python-based serial communication, low-level USB-SPI programming, and Logic Analyzer analysis**.
## Objectives
* Understand **I2C, SPI, and UART** communication.
* Interface with **I2C and SPI memory devices**.
* Read and interpret device **datasheets and command sets**.
* Perform memory read/write operations.
* Analyze communication using a **Logic Analyzer**.
* Develop basic **Python serial communication** programs.
* Reimplement flash programming at the protocol level using **Python + ctypes against a CH341A USB-SPI programmer**.
* Use **YAT** for UART communication.
* Use **NeoProgrammer** for SPI Flash operations.
* Document experiments, results, and waveforms using GitHub Wiki.
## Hardware & Software
**Hardware:**
Breadboard, Multimeter, Soldering Iron, Jumper Wires, Logic Analyzer, USB-to-UART Adapters, I2C Converter, I2C EEPROM, SPI Flash Memory, CH341A USB-SPI Programmer.
**Software & Tools:**
**Saleae Logic 2 v2.4.46**, **NeoProgrammer**, **YAT**, **Python (ctypes)**, GitHub.
## Experiments
### SPI Flash Memory
SPI Flash programming using NeoProgrammer and a custom Python/CH341A driver, including a JEDEC/SFDP identification anomaly investigation and protocol-level Logic Analyzer analysis.
→ [[SPI Flash Memory](https://claude.ai/chat/SPI-Flash-Memory)](SPI-Flash-Memory)
### UART Communication
UART communication between two terminals using YAT.
→ [[UART Communication](https://claude.ai/chat/UART-Communication)](UART-Communication)
### Python UART Communication
Sending serial data from Python and receiving it through another UART terminal.
→ [[Python UART Communication](https://claude.ai/chat/Python-UART-Communication)](Python-UART-Communication)
### I2C EEPROM
I2C EEPROM read/write operations and protocol analysis.
→ [[I2C EEPROM](https://claude.ai/chat/I2C-EEPROM)](I2C-EEPROM)
## Key Learning
**SPI • I2C • UART • Python • ctypes • USB-SPI Programmers (CH341A) • Datasheets • JEDEC/SFDP Identification • Memory Commands • Logic Analyzer • Serial Communication • Hardware Debugging**