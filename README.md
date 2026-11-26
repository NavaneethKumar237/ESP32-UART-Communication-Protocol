# ESP32 UART Communication Protocol

<p align="center">
  <img src="https://img.shields.io/badge/Platform-ESP32-red?style=for-the-badge&logo=espressif" />
  <img src="https://img.shields.io/badge/Language-C%20%7C%20C++-blue?style=for-the-badge&logo=c" />
  <img src="https://img.shields.io/badge/Framework-Arduino%20%7C%20ESP--IDF-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Protocol-UART-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" />
</p>

## 1. Project Overview

This project demonstrates **UART (Universal Asynchronous Receiver Transmitter) communication** between two ESP32 development boards.

The primary objective is to understand serial communication at the hardware and firmware levels by implementing bidirectional communication using Embedded C and C++.

Two independent firmware implementations are developed:

- **Embedded C++:** UART communication using the Arduino framework.
- **Embedded C:** UART communication using the ESP-IDF framework.

The transmitter sends data packets to the receiver, and the receiver processes the incoming data and sends an acknowledgement.

### Project Highlights

- UART hardware configuration on ESP32.
- Bidirectional serial communication.
- Transmitter and receiver implementation.
- Baud rate and frame-format configuration.
- Arduino HardwareSerial implementation.
- ESP-IDF UART driver implementation.
- FreeRTOS-based receiving task.
- Serial communication testing and debugging.

---

## 2. Project Objectives

1. Understand the working principle of UART communication.
2. Understand asynchronous serial data transmission.
3. Configure ESP32 UART peripherals.
4. Implement UART using Embedded C and C++.
5. Understand baud rate, start bit, stop bit and data bits.
6. Establish communication between two microcontrollers.
7. Perform communication testing and debugging.
8. Explore hardware-level serial communication.

---

## 3. Hardware Requirements

| Component | Quantity |
|---|---:|
| ESP32 Development Board | 2 |
| Breadboard | 1 |
| Jumper Wires | 3 |
| USB Cable | 2 |
| Computer | 1 |

### Development Tools

| Software / Tool | Purpose |
|---|---|
| Arduino IDE | C++ firmware development |
| ESP-IDF | Embedded C development |
| VS Code | Code editing |
| Git | Version control |
| GitHub | Project documentation |
| Logic Analyzer | UART signal debugging |
| PulseView | Protocol decoding |

---

## 4. UART Protocol Fundamentals

UART is an asynchronous serial communication protocol that allows two devices to exchange data using separate transmit and receive lines.

Unlike synchronous protocols such as SPI and I2C, UART does not require a shared clock signal.

### UART Communication Signals

| Signal | Description |
|---|---|
| TX | Transmit data |
| RX | Receive data |
| GND | Common ground reference |

### UART Frame Format

This project uses the **8N1 configuration**.

| Parameter | Configuration |
|---|---|
| Baud Rate | 115200 |
| Data Bits | 8 |
| Parity | None |
| Stop Bits | 1 |
| Flow Control | Disabled |
| Bit Order | LSB First |
| Idle State | HIGH |

### UART Frame Structure

Each transmitted byte contains:

- 1 Start Bit
- 8 Data Bits
- 1 Stop Bit

Total = 10 bits per transmitted byte.

### Baud Rate Calculation

For a baud rate of 115200:

Transmission time per bit:

`T = 1 / 115200`

`T = 8.68 microseconds`

Transmission time per byte using 8N1:

`T = 10 / 115200`

`T = 86.8 microseconds`

Theoretical maximum payload throughput:

`115200 / 10 = 11520 bytes/second`

---

## 5. System Architecture

The system consists of two ESP32 development boards.

### Transmitter

- Generates sequential messages.
- Sends data through UART TX.
- Receives acknowledgement from the receiver.
- Displays communication status through USB Serial.

### Receiver

- Receives data through UART RX.
- Processes incoming messages.
- Identifies PING commands.
- Responds with PONG acknowledgement.
- Displays received data through USB Serial.

### Communication Flow

```text
       ESP32 TRANSMITTER
       -----------------
       Message Generator
              |
              |
           UART TX
              |
              |
              v
       ESP32 RECEIVER
       --------------
           UART RX
              |
              |
        Message Parser
              |
              |
        PING Validation
              |
              |
        PONG Response
              |
              |
           UART TX
              |
              |
              v
       ESP32 TRANSMITTER
           UART RX
```

---

## 6. Circuit Connections

UART communication is established using GPIO16 and GPIO17 on both ESP32 boards.

| Transmitter ESP32 | Receiver ESP32 |
|---|---|
| GPIO17 (TX2) | GPIO16 (RX2) |
| GPIO16 (RX2) | GPIO17 (TX2) |
| GND | GND |

### Connection Rules

- Connect transmitter TX to receiver RX.
- Connect receiver TX to transmitter RX.
- Connect the grounds of both boards.
- Use compatible 3.3V UART logic levels.
- Keep USB connected for programming and debugging.

**Important:** Do not directly connect 5V UART signals to ESP32 GPIO pins.

---

## 7. Firmware Implementation

This project contains two independent implementations.

### A. Arduino Framework – Embedded C++

**File:** `firmware/arduino/uart_communication.ino`

Implementation features:

- HardwareSerial UART2 configuration.
- Custom TX and RX GPIO assignment.
- Message transmission.
- Non-blocking UART data reception.
- Newline-based message identification.
- PING and PONG communication.

**UART Configuration:**

```cpp
#define UART_RX 16
#define UART_TX 17
#define BAUD_RATE 115200

HardwareSerial UART2(2);

UART2.begin(
    BAUD_RATE,
    SERIAL_8N1,
    UART_RX,
    UART_TX
);
```

### B. ESP-IDF Framework – Embedded C

**File:** `firmware/esp-idf/main/main.c`

Implementation features:

- ESP-IDF UART driver.
- UART peripheral initialization.
- UART parameter configuration.
- GPIO pin assignment.
- UART transmission and reception.
- FreeRTOS task for receiving data.
- PING and PONG message processing.

**UART Configuration:**

```c
#define UART_PORT UART_NUM_2
#define UART_TX_PIN GPIO_NUM_17
#define UART_RX_PIN GPIO_NUM_16

#define BAUD_RATE 115200

uart_config_t uart_config = {
    .baud_rate = BAUD_RATE,
    .data_bits = UART_DATA_8_BITS,
    .parity = UART_PARITY_DISABLE,
    .stop_bits = UART_STOP_BITS_1,
    .flow_ctrl = UART_HW_FLOWCTRL_DISABLE,
    .source_clk = UART_SCLK_DEFAULT
};
```

---

## 8. Communication Protocol

A simple application-level message format is implemented over UART.

### Transmitter Message

```text
PING,0
PING,1
PING,2
```

### Receiver Response

```text
PONG,0
PONG,1
PONG,2
```

### Communication Sequence

1. Transmitter generates a sequence number.
2. Transmitter sends a PING message.
3. Receiver reads the incoming UART data.
4. Receiver identifies the message.
5. Receiver generates a PONG response.
6. Transmitter receives the acknowledgement.

Messages are terminated using a newline character (`\n`).

---

## 9. Execution Procedure

### Arduino Implementation

1. Open Arduino IDE.
2. Select the ESP32 development board.
3. Open `uart_communication.ino`.
4. Set `DEVICE_ROLE` to `1`.
5. Connect and upload to the first ESP32.
6. Set `DEVICE_ROLE` to `2`.
7. Upload to the second ESP32.
8. Connect both boards using the UART wiring table.
9. Open the Serial Monitor for each board.
10. Set the Serial Monitor baud rate to 115200.

### ESP-IDF Implementation

1. Install ESP-IDF.
2. Open the ESP-IDF terminal.
3. Navigate to the ESP-IDF project folder.
4. Configure the target.

```bash
idf.py set-target esp32
```

5. Build the firmware.

```bash
idf.py build
```

6. Flash the first ESP32.

```bash
idf.py -p COM5 flash monitor
```

7. Change `DEVICE_ROLE` to `2`.
8. Flash the second ESP32.

Replace `COM5` with the actual serial port of your development board.

---

## 10. Expected Output

### Transmitter Serial Monitor

```text
ESP32 UART Communication

Device Mode: TRANSMITTER

Sent: PING,0
Received: PONG,0

Sent: PING,1
Received: PONG,1

Sent: PING,2
Received: PONG,2
```

### Receiver Serial Monitor

```text
ESP32 UART Communication

Device Mode: RECEIVER

Received: PING,0
Sent: PONG,0

Received: PING,1
Sent: PONG,1

Received: PING,2
Sent: PONG,2
```

---

## 11. Testing and Validation

The following test cases are defined to evaluate UART communication.

| Test ID | Test Description | Expected Result |
|---|---|---|
| UART-01 | Normal communication | Successful PING/PONG |
| UART-02 | Baud rate 115200 | Correct data reception |
| UART-03 | Baud rate 9600 on both devices | Correct data reception |
| UART-04 | Different baud rates | Communication errors |
| UART-05 | Disconnect TX line | No valid incoming messages |
| UART-06 | Reconnect TX line | Communication resumes |
| UART-07 | Send 100 sequential messages | Sequence verification |
| UART-08 | Check common GND | Stable communication |

Actual test results should be documented after performing each experiment.

---

## 12. Signal Analysis and Debugging

A logic analyzer can be used to observe UART transmission signals.

### Logic Analyzer Connections

| Logic Analyzer | ESP32 |
|---|---|
| Channel 0 | GPIO17 (TX) |
| GND | GND |

### Analyzer Configuration

| Parameter | Value |
|---|---|
| Protocol | UART |
| Baud Rate | 115200 |
| Data Bits | 8 |
| Parity | None |
| Stop Bits | 1 |
| Bit Order | LSB First |

The analyzer can decode transmitted messages and help identify communication problems.

---

## 13. Applications of UART

UART communication is widely used in:

- Microcontroller-to-microcontroller communication.
- GPS modules.
- GSM and cellular modules.
- Bluetooth modules.
- Debugging and programming interfaces.
- Embedded sensor communication.
- Industrial serial interfaces.
- Automotive electronic systems.

---

## 14. Future Improvements

The following improvements are planned for future versions:

- Custom UART packet framing.
- Checksum implementation.
- Error detection and validation.
- Communication timeout handling.
- Automatic retransmission.
- Interrupt-driven UART reception.
- DMA-based data transfer.
- UART performance measurement.
- High-speed baud rate testing.
- Multiple-device communication architecture.

---

## 15. Repository Structure

```text
ESP32-UART-Communication-Protocol/
│
├── README.md
│
├── docs/
│   ├── uart_architecture.png
│   ├── circuit_diagram.png
│   ├── uart_timing_diagram.png
│   └── test_results.md
│
├── firmware/
│   ├── arduino/
│   │   └── uart_communication.ino
│   │
│   └── esp-idf/
│       ├── CMakeLists.txt
│       └── main/
│           ├── CMakeLists.txt
│           └── main.c
│
├── hardware/
│   └── connections.md
│
├── testing/
│   ├── test_cases.md
│   └── test_results.md
│
└── results/
    ├── hardware_setup.jpg
    ├── serial_monitor.png
    └── logic_analyzer.png
```

---

## 16. Learning Outcomes

Through this project, the following concepts are explored:

- UART communication fundamentals.
- Asynchronous serial transmission.
- UART peripheral configuration.
- Embedded C and C++ programming.
- ESP-IDF driver development.
- FreeRTOS task implementation.
- Message parsing and processing.
- Serial communication debugging.
- Hardware-level protocol analysis.

---

## 17. Author

**B. Navaneeth Kumar**

Embedded Systems | Firmware Development | RISC-V | Robotics

Developing practical embedded systems projects focused on hardware interfaces, communication protocols, firmware development and debugging.

---

## 18. Project Information

| Attribute | Details |
|---|---|
| Project | ESP32 UART Communication |
| Protocol | UART |
| Controller | ESP32 |
| Languages | Embedded C / C++ |
| Frameworks | ESP-IDF / Arduino |
| Communication | Bidirectional |
| Version | 1.0 |
| Project Status | Initial implementation |

---

<p align="center">
  <b>Learning Embedded Systems Through Practical Implementation.</b>
  <br>
  Understanding the protocol. Building the firmware. Testing the hardware.
</p>
