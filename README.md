# APB-SPI-Master-Controller
APB Interfaced SPI Master Core IP Design using Verilog HDL
## Project Overview

The **APB-Interfaced SPI Master Core IP Design using Verilog HDL** is a digital design project that implements an SPI Master controller with an APB interface. The main purpose of this project is to enable communication between a processor and an external SPI device through a simple and structured hardware design.

The design combines two important communication protocols: **AMBA APB (Advanced Peripheral Bus)** and **SPI (Serial Peripheral Interface)**. APB is used for communication between the processor and the SPI controller, while SPI is used for serial data communication with external devices.

The APB interface allows the processor to access the internal registers of the SPI controller through read and write operations. Using APB signals such as `PCLK`, `PRESET_n`, `PADDR`, `PWRITE`, `PSEL`, `PENABLE`, and `PWDATA`, the processor can configure the SPI controller and transfer data. The controller provides response signals such as `PRDATA`, `PREADY`, and `PSLVERR`.

The SPI Master controller handles serial communication using four main signals: **MOSI, MISO, SCLK, and SS**. MOSI is used to transmit data from the master to the slave, while MISO is used to receive data from the slave. SCLK provides the clock required for synchronous communication, and SS selects the target slave device.

The design contains five main registers: Control Register 1 (CR1), Control Register 2 (CR2), Baud Rate Register, Status Register, and Data Register. These registers are used to configure the SPI controller, control communication, set the clock division, monitor the communication status, and store transmit or received data.

A baud-rate generation mechanism is used to control the SPI clock frequency. The design also uses transmit and receive data paths to handle serial data transfer. Configuration options such as clock polarity (CPOL), clock phase (CPHA), and data bit order are included in the SPI configuration.

The project is developed using a modular RTL design approach in Verilog HDL. The top-level module, `spi_core`, connects the APB interface and SPI-related modules to form the complete design. A Verilog testbench is used to apply input conditions, perform APB read and write operations, and observe the SPI communication signals during simulation.

The main objective of this project is to understand how a processor-controlled SPI Master IP block is designed, how APB register access works, and how serial communication is handled at the hardware level. The RTL design and simulation waveforms help verify the implemented functionality and understand the interaction between the APB interface and SPI controller.
