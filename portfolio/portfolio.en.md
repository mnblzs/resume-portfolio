# Hardware Project Portfolio

[简体中文](portfolio.md) | **English**

Robotics · Power Management · Embedded Control · Motor Drive

This portfolio is organized by technical project and presents hardware systems, PCB designs, physical builds and debug work.

Email: [2030146103@qq.com](mailto:2030146103@qq.com) | QQ: 2030146103

## Overview

| Project | Technical focus |
| --- | --- |
| Dual-arm robot and mobile base | System power, low-level controller, interfaces and harnesses |
| Lower-limb exoskeleton hardware | Motor ESCs, IMU, encoders and PCB / FPC |
| RoboMaster infantry robot | Robot power, main control board and CAN communication |
| RoboMaster engineering robot | System electrical design, main control and actuator drive |
| Engineering-training solar car | Boost charging, storage protection and brushed motor drive |
| Line-following and IMU inertial-navigation car | Control board, power tree, grayscale and IMU interfaces |
| ODrive-based FOC driver | STM32F407, DRV8303 and three-phase full bridge |

## 01 · Dual-Arm Robot and Mobile Base

- Built the hardware systems for a robot developed from the OpenArm project and its derived models, covering the full chain of main control, power, sensor interfaces, harness assembly, test and validation; produced hardware design documentation and supported volume production.
- Participated in SoC main-board selection and carrier-board peripheral hardware design (external high-speed interfaces, DDR3, etc.), implementing 24 V lithium battery management, current distribution and a power-off braking scheme; responsible for board production transfer, volume-production maintenance and fault localization.
- Led hardware development for the mobile base of an embodied-intelligence robot and exoskeleton teleoperation projects, building a multi-sensor fusion hardware architecture; designed IMU and joint-encoder hardware modules and interface circuits for depth cameras and LiDAR.
- Defined system-level harness specifications and connector selection standards and produced assembly SOPs; established a hardware test system (power ripple, thermal rise, reliability) and signal-integrity improvements, set up production-line outgoing tests and delivered small-batch production.

**Hardware design images**

| Robot system power + low-level control | Battery level display + power switch | USB 3.0 signal conditioning |
| :---: | :---: | :---: |
| <a href="imgs/full/img_17.png"><img src="imgs/img_17.png" width="300"></a> | <a href="imgs/full/img_18.png"><img src="imgs/img_18.png" width="300"></a> | <a href="imgs/full/img_19.png"><img src="imgs/img_19.png" width="300"></a> |
| System power tree and low-level control | Level display / power switch board | Redriver conditioning circuit |

> Click an image to view the high-resolution PCB design.

**Schematic**

| USB 3.0 ReDriver board (V1.0) |
| :---: |
| <a href="https://github.com/mnblzs/usb3-redriver-pi3eqx7502/blob/main/hardware/schematic.pdf"><img src="https://raw.githubusercontent.com/mnblzs/usb3-redriver-pi3eqx7502/main/hardware/schematic.svg" width="440" alt="USB 3.0 ReDriver board schematic V1.0 showing bidirectional SSTX / SSRX lanes, VBUS and 3V3 rails, and strap configuration"></a> |
| SSTX / SSRX bidirectional lanes, VBUS and 3V3 rails, strap configuration (click to open PDF) |

## 02 · Lower-Limb Exoskeleton Hardware System

- Participated in hardware R&D and system integration for a consumer lower-limb motion exoskeleton; developed and optimized PCB / FPC hardware modules including brushless joint-motor ESCs, IMU sensors and motor magnetic encoders; took part in key stages from concept definition to prototype build, and gained an understanding of miniaturization and lightweight layout requirements for exoskeleton devices.
- Helped move the product from prototype to trial production: produced the hardware BOM and manufacturing files, coordinated with PCB fab and component suppliers, followed up the production process, and wrote technical documentation and SOPs to ensure production deliveries matched design specifications.
- Responsible for single-board hardware and reliability testing; participated in key system-level performance tests for low power consumption, efficiency and signal integrity (SI), produced test reports, drove fault localization, and completed hardware risk assessment and optimization work.

### Schematic / 3D Render

| Schematic: joint ESC and sensing modules | 3D render: joint ESC board |
| :---: | :---: |
| To be added · `imgs/img_20.png`<br>Joint ESC / IMU / magnetic encoder schematic | To be added · `imgs/img_21.png`<br>PCB 3D render |

## 03 · RoboMaster Infantry Robot

**Project overview**: Full hardware system development for a competitive infantry robot, covering power architecture, main control board, PCB layout, communication network and control chain.

**Technical content**:

- **Power architecture**: a hybrid power system built from a 6S LiPo pack plus a supercapacitor module, meeting the instantaneous high-power demand of chassis motors and improving dynamic response and stability.
- **Core modules**: participated in developing an STM32F4-based 4-layer main control board and a high-power supercapacitor management module, from schematic and PCB through bring-up and validation; integrated a 9-axis IMU and joint magnetic encoders.
- **Drive and communication**: participated in motor selection and steering-wheel / omni-wheel chassis design, building a distributed communication network over CAN bus and UART.
- **System integration**: integrated the IMU and a slip ring to give the gimbal 360° unlimited rotation and auto-aim; worked with software and mechanical teams on system integration for omnidirectional movement, visual tracking and automatic firing.

### Hardware Photos

| Complete robot | Main control board PCB |
| :---: | :---: |
| <img src="imgs/img_01.png" width="300"> | <img src="imgs/img_02.png" width="300"> |
| Infantry robot | 4-layer main control board PCB |

| Harness test fixture | Robot power board |
| :---: | :---: |
| <img src="imgs/img_04.png" width="300"> | <img src="imgs/img_05.png" width="300"> |
| Harness test fixture | Robot power board |

## 04 · RoboMaster Engineering Robot

**Project overview**: System-level electrical planning and core hardware development for a Mecanum-wheel chassis + gantry + multi-DOF manipulator handling robot.

**Technical content**:

- **System architecture**: led the design of system power distribution, communication topology (CAN / RS485 / UART) and sensor placement; defined electrical interface standards for main controller / actuators / peripherals to improve modularity and maintainability.
- **Core modules**: developed an STM32F407-based on-board main control board integrating three opto-isolated NMOS air-pump driver channels, magnetic encoders and more.
- **Magnetic-encoder FOC driver**: designed a joint magnetic encoder (3D render below) for field-oriented control of joint / hub motors.
- **System control**: the electrical system drives the Mecanum chassis, gantry and 4-DOF arm; vacuum suction and remote control automate omnidirectional pick – transfer – place of objects.

### Hardware Photos

| Engineering robot | Engineering robot main board | On-board main control PCB |
| :---: | :---: | :---: |
| <img src="imgs/img_06.png" width="300"> | <img src="imgs/img_07.png" width="300"> | <img src="imgs/img_08.png" width="300"> |
| Engineering robot | Engineering robot main board | On-board main control PCB |

| NMOS air-pump driver / power | Joint magnetic encoder |
| :---: | :---: |
| <img src="imgs/img_09.png" width="300"> | <img src="imgs/img_10.png" width="300"> |
| Power / air-pump driver | Joint magnetic encoder |

## 05 · Engineering-Training Solar Car

**Project overview**: A car hardware solution using solar charging and supercapacitor energy storage.

**Technical content**:

- **Energy management**: designed the solar energy conversion system. A CN3305 charging IC efficiently charges the supercapacitor bank, which uses passive balancing for safety; a Buck-Boost circuit provides a stable supply for control and drive.
- **Control and drive**: STM32F103 host plus DRV8837 brushed motor driver.
- **Function integration**: integrated an NFC card reader and voice module for course-information recognition and voice announcements.

### Hardware Photos

| Expansion board | Capacitor charging circuit | Supercapacitor module |
| :---: | :---: | :---: |
| <img src="imgs/img_11.png" width="300"> | <img src="imgs/img_12.png" width="300"> | <img src="imgs/img_13.png" width="300"> |
| Expansion board PCB | Capacitor charging circuit | Supercapacitor storage module |

## 06 · Line-Following and IMU Inertial-Navigation Car

**Project overview**: Hardware system development for a line-following and inertial-navigation car based on the TI MSPM0G3507; responsible for the central control core board, system expansion board, IMU and other modules.

**Technical content**:

- **Core and expansion boards**: participated in designing the central control core board and led development of the system expansion board (integrating a DCDC-LDO power tree, CAN communication and IMU), providing stable power, reliable communication and accurate attitude sensing.
- **Minimum-system board**: an MSPM0G3507-based hardware platform combining supply, communication and gate-drive / three-phase full-bridge circuitry as the hardware foundation for motion control and drive.
- **Sensing and drive integration**: integrated a 5-channel grayscale sensor array and selected motors and drivers to achieve accurate path recognition, inertial navigation and closed-loop motion control.
- **System debug and optimization**: completed the hardware design and participated in algorithm parameter tuning to keep the car running stably at speed on complex tracks.

### Hardware Photos

| Expansion board | Minimum-system board | Minimum-system board |
| :---: | :---: | :---: |
| <img src="imgs/img_14.png" width="300"> | <img src="imgs/img_15.png" width="300"> | <img src="imgs/img_16.png" width="300"> |
| Expansion board PCB | Minimum-system board (control core) | Minimum-system board |

## 07 · ODrive-Based FOC Driver

**Project overview**: High-performance field-oriented control (FOC) driver hardware for brushless motors, developed with reference to an open-source design and covering a control / drive / power three-stage architecture.

**Technical content**:

- **Architecture**: a three-stage power chain of "STM32F407 control core → DRV8303 gate driver → 6 NMOS three-phase full bridge".
- **Circuit design**: 12–24 V input with soft-start and overvoltage / overcurrent protection; DRV8303-based gate driving and a three-phase full bridge built from six NMOS devices.
- **Signal processing**: Hall sensors for motor position feedback, combined with phase-current sampling and CMSIS-DSP computation for real-time sensored FOC.
- **Performance**: supports 24 V input; completed schematic-to-PCB design and carried out drive performance testing and optimization.

### Schematic / 3D Render

| Schematic: ODrive FOC driver | 3D render: three-phase full-bridge power board |
| :---: | :---: |
| To be added · `imgs/img_22.png`<br>STM32F407 + DRV8303 + three-phase full-bridge schematic | To be added · `imgs/img_23.png`<br>PCB 3D render |

## Notes on Materials

This repository is for hardware project display. An illustrated showcase does not mean complete design source files are provided, nor that all projects use the same open-source license. Portfolio showcase content retains its original rights; third-party projects and materials remain under their original licenses.

## Contact

Email: [2030146103@qq.com](mailto:2030146103@qq.com) | QQ: 2030146103
