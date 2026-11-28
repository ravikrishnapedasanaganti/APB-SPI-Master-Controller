# APB-SPI-Master-Controller
APB Interfaced SPI Master Core IP Design using Verilog HDL
## Project Overview


---

## 1. Project Overview

The **APB-Interfaced SPI Master Core IP Design using Verilog HDL** is a digital design project that implements an SPI Master controller with an APB interface. The main purpose of this project is to enable communication between a processor and an external SPI device through a simple and structured hardware design.

The design combines two important communication protocols: **AMBA APB (Advanced Peripheral Bus)** and **SPI (Serial Peripheral Interface)**. APB is used for communication between the processor and the SPI controller, while SPI is used for serial data communication with external devices.

The APB interface allows the processor to access the internal registers of the SPI controller through read and write operations. Using APB signals such as `PCLK`, `PRESET_n`, `PADDR`, `PWRITE`, `PSEL`, `PENABLE`, and `PWDATA`, the processor can configure the SPI controller and transfer data. The controller provides response signals such as `PRDATA`, `PREADY`, and `PSLVERR`.

The SPI Master controller handles serial communication using four main signals: **MOSI, MISO, SCLK, and SS**. MOSI is used to transmit data from the master to the slave, while MISO is used to receive data from the slave. SCLK provides the clock required for synchronous communication, and SS selects the target slave device.

The design contains five main registers: **Control Register 1 (CR1), Control Register 2 (CR2), Baud Rate Register, Status Register, and Data Register**. These registers are used to configure the SPI controller, control communication, set the clock division, monitor the communication status, and store transmit or received data.

A baud-rate generation mechanism is used to control the SPI clock frequency. The design also uses transmit and receive data paths to handle serial data transfer. Configuration options such as clock polarity (CPOL), clock phase (CPHA), and data bit order are included in the SPI configuration.

---

## 2. SPI Protocol Introduction

SPI (Serial Peripheral Interface) is a synchronous, full-duplex serial communication protocol commonly used for communication between a master controller and peripheral devices such as sensors, memory devices, ADCs, DACs, and displays.

Communication uses four main signals:

- **MOSI (Master Out Slave In):** Transfers data from the master to the slave.
- **MISO (Master In Slave Out):** Transfers data from the slave to the master.
- **SCK (Serial Clock):** Provides the clock required for synchronous data transfer.
- **SS (Slave Select):** Selects the target slave device.

The master controls the clock and selects the required slave using the SS signal, while data is transferred serially through the MOSI and MISO lines.

SPI supports different clock configurations using **Clock Polarity (CPOL)** and **Clock Phase (CPHA)**. These configurations determine the clock's idle state and the edges at which data is sampled and shifted.

---

## 3. SPI Register Description

The SPI module consists of five main registers: **SPI Control Register 1 (SPICR1), SPI Control Register 2 (SPICR2), SPI Baud Rate Register (SPIBR), SPI Status Register (SPISR), and SPI Data Register (SPIDR)**.

SPICR1 controls the basic SPI operation, including enabling the SPI module, selecting Master or Slave mode, configuring clock polarity and phase, enabling interrupts, selecting Slave Select output, and choosing the data transmission order (MSB-first or LSB-first).

SPICR2 provides additional control functions, such as enabling mode fault detection, controlling bidirectional data transmission, and managing SPI operation during wait mode.

The SPI Baud Rate Register (SPIBR) determines the SPI communication speed by selecting the baud rate prescaler and divider values based on the bus clock frequency.

The SPI Status Register (SPISR) indicates the current SPI operating status using three important flags: SPIF indicates that data reception is complete, SPTEF indicates that the transmit data register is empty and ready for new data, and MODF indicates that a mode fault has occurred.

Finally, the SPI Data Register (SPIDR) is used for both transmitting and receiving 8-bit data. Writing data into SPIDR starts or queues transmission, while reading it retrieves the received data.

Together, these registers control SPI configuration, communication speed, data transfer, and status monitoring.

---





<img width="826" height="742" alt="image" src="https://github.com/user-attachments/assets/d6836ac0-d2fc-4f58-8156-32ce8be0de1b" />


## SPI Architecture
<img width="946" height="452" alt="image" src="https://github.com/user-attachments/assets/d78b5c42-dae8-493a-b33b-79b862a3b54b" />



**1. SPI Serial Clock Generator**

The SPI Serial Clock Generator generates the serial clock (SCLK) required for SPI communication. It calculates the clock division factor using the prescaler and baud-rate selection bits configured through the APB interface. Based on the selected CPOL and CPHA modes, it generates the appropriate SCLK waveform and timing signals for data transmission and reception. It also provides the timing control signals required by the SPI Shifter.


<img width="932" height="686" alt="image" src="https://github.com/user-attachments/assets/8dcb5d3d-6719-4327-948d-8f2ef485a615" />




**2. SPI Shifter**

The SPI Shifter handles serial data transmission and reception. During transmission, it loads parallel data from the transmit data register and shifts it out serially through the MOSI line. During reception, it samples serial data from the MISO line and shifts it into a temporary register. It supports both MSB-first and LSB-first data transmission and uses the timing signals from the Serial Clock Generator to control shifting and sampling operations.


<img width="1005" height="690" alt="image" src="https://github.com/user-attachments/assets/5aa800e3-4f33-4f5a-8343-03ef0babcd2d" />



**3. APB Interface**

The APB Interface connects the SPI Master Controller to the processor through the AMBA APB bus. It handles APB read and write transactions using the IDLE, SETUP, and ENABLE states. It contains the SPI control, configuration, baud-rate, status, and data registers. These registers allow the processor to configure SPI operating modes, enable the SPI system, select the baud rate, transmit data, and read received data and status flags. It also generates the internal control signals required by the other SPI blocks.

<img width="971" height="637" alt="image" src="https://github.com/user-attachments/assets/8fcbceff-dc7c-4f06-ac9f-1a93732419b5" />



**4. SPI Slave Select**

The SPI Slave Select block controls the Slave Select (SS) signal during SPI communication. It activates the selected slave by driving SS low when a data transfer is initiated. It uses the baud-rate divisor and an internal counter to control the slave-select timing during the transfer. It also generates the transfer-in-progress indication and coordinates the receive-data completion signal with the SPI controller.


<img width="987" height="527" alt="image" src="https://github.com/user-attachments/assets/fe0a31be-1445-41fa-91cc-96cf06b88380" />


        

