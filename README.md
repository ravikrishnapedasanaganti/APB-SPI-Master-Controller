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



<img width="1092" height="480" alt="image" src="https://github.com/user-attachments/assets/217f4b79-85d2-4245-a9fd-67426a389548" />
The **SPI Control Register (SPCR)** consists of 8 bits that control the operation and configuration of the SPI module. SPIE enables or disables SPI interrupts when the SPIF (SPI Transfer Complete Flag) or MODF (Mode Fault Flag) is set. SPE enables or disables the SPI module and assigns the port pins to SPI functions. SPTIE enables transmit interrupts when the SPTEF (SPI Transmit Empty Flag) is set. MSTR selects the operating mode, where 1 represents Master mode and 0 represents Slave mode. CPOL controls the clock polarity, where 1 means the SCK clock remains HIGH during idle state and 0 means it remains LOW. CPHA determines the clock edge at which data is sampled, where 1 selects even-numbered edges and 0 selects odd-numbered edges. SSOE enables the Slave Select output function in Master mode when MODFEN is enabled. Finally, LSBFE controls the data transmission order, where 1 transmits the Least Significant Bit (LSB) first and 0 transmits the Most Significant Bit (MSB) first.



<img width="770" height="122" alt="image" src="https://github.com/user-attachments/assets/79ab6538-6c13-4004-9b55-7b0b5508cc1a" />

