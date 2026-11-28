# APB-SPI-Master-Controller
APB Interfaced SPI Master Core IP Design using Verilog HDL
## Project Overview

The **APB-Interfaced SPI Master Core IP Design using Verilog HDL** is a digital design project that implements an SPI Master controller with an APB interface. The main purpose of this project is to enable communication between a processor and an external SPI device through a simple and structured hardware design.

The design combines two important communication protocols: **AMBA APB (Advanced Peripheral Bus)** and **SPI (Serial Peripheral Interface)**. APB is used for communication between the processor and the SPI controller, while SPI is used for serial data communication with external devices.

The APB interface allows the processor to access the internal registers of the SPI controller through read and write operations. Using APB signals such as `PCLK`, `PRESET_n`, `PADDR`, `PWRITE`, `PSEL`, `PENABLE`, and `PWDATA`, the processor can configure the SPI controller and transfer data. The controller provides response signals such as `PRDATA`, `PREADY`, and `PSLVERR`.

The SPI Master controller handles serial communication using four main signals: **MOSI, MISO, SCLK, and SS**. MOSI is used to transmit data from the master to the slave, while MISO is used to receive data from the slave. SCLK provides the clock required for synchronous communication, and SS selects the target slave device.

The design contains five main registers: Control Register 1 (CR1), Control Register 2 (CR2), Baud Rate Register, Status Register, and Data Register. These registers are used to configure the SPI controller, control communication, set the clock division, monitor the communication status, and store transmit or received data.

A baud-rate generation mechanism is used to control the SPI clock frequency. The design also uses transmit and receive data paths to handle serial data transfer. Configuration options such as clock polarity (CPOL), clock phase (CPHA), and data bit order are included in the SPI configuration.
SPI Protocol Introduction

SPI (Serial Peripheral Interface) is a synchronous, full-duplex serial communication protocol commonly used for communication between a master controller and peripheral devices such as sensors, memory devices, ADCs, DACs, and displays. Communication uses four main signals — MOSI (Master Out Slave In), MISO (Master In Slave Out), SCK (Serial Clock), and SS (Slave Select). The master controls the clock and selects the required slave using the SS signal, while data is transferred serially through the MOSI and MISO lines. SPI supports different clock configuration



<img width="826" height="742" alt="image" src="https://github.com/user-attachments/assets/d6836ac0-d2fc-4f58-8156-32ce8be0de1b" />



 Detailed Signal Description

MOSI (Master Out, Slave In):** Used to transmit data from the SPI module when configured as a Master and to receive data when configured as a Slave.

MISO (Master In, Slave Out):** Used to transmit data from the SPI module when configured as a Slave and to receive data when configured as a Master.

SS (Slave Select):** Used by the SPI Master to output the select signal to the peripheral involved in the data transfer. When configured as a Slave, this signal is used as an input to receive the Slave Select signal.

SCK (Serial Clock):** Used by the SPI Master to output the clock that controls data transfer. When configured as a Slave, it is used to receive the clock from the Master.


The SPI module consists of five main registers: **SPI Control Register 1 (SPICR1), SPI Control Register 2 (SPICR2), SPI Baud Rate Register (SPIBR), SPI Status Register (SPISR), and SPI Data Register (SPIDR)**. SPICR1 controls the basic SPI operation, including enabling the SPI module, selecting Master or Slave mode, configuring clock polarity and phase, enabling interrupts, selecting Slave Select output, and choosing the data transmission order (MSB-first or LSB-first). SPICR2 provides additional control functions, such as enabling mode fault detection, controlling bidirectional data transmission, and managing SPI operation during wait mode. The SPI Baud Rate Register (SPIBR) determines the SPI communication speed by selecting the baud rate prescaler and divider values based on the bus clock frequency. The SPI Status Register (SPISR) indicates the current SPI operating status using three important flags: SPIF indicates that data reception is complete, SPTEF indicates that the transmit data register is empty and ready for new data, and MODF indicates that a mode fault has occurred. Finally, the SPI Data Register (SPIDR) is used for both transmitting and receiving 8-bit data. Writing data into SPIDR starts or queues transmission, while reading it retrieves the received data. Together, these registers control SPI configuration, communication speed, data transfer, and status monitoring.



<img width="770" height="122" alt="image" src="https://github.com/user-attachments/assets/79ab6538-6c13-4004-9b55-7b0b5508cc1a" />

