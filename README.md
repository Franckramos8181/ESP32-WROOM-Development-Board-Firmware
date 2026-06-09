# ESP32-WROOM-32 Development Board PCB

## Project Overview

A custom ESP32-WROOM-32 Development Board designed in KiCad 10 for embedded system development, firmware programming, debugging, and hardware prototyping.

The board integrates USB Type-C connectivity, CH340C USB-to-UART programming, AMS1117-3.3V power regulation, automatic programming circuitry, GPIO breakout headers, and onboard user controls.

This project demonstrates the complete PCB design workflow from schematic capture to manufacturing output generation.

---

## Project Specifications

| Parameter           | Value                    |
| ------------------- | ------------------------ |
| PCB Software        | KiCad 10                 |
| PCB Dimensions      | 52 mm × 29 mm            |
| Layer Count         | 2 Layers                 |
| Microcontroller     | ESP32-WROOM-32           |
| USB Interface       | USB Type-C               |
| USB-UART Interface  | CH340C                   |
| Voltage Regulator   | AMS1117-3.3              |
| Programming Support | Auto Programming Circuit |
| Design Verification | ERC Passed, DRC Passed   |

---

## Hardware Architecture

```text
USB Type-C (5V Input)
          │
          ▼
 AMS1117-3.3 Regulator
          │
          ▼
     ESP32-WROOM-32
          │
          ▼
 GPIO Headers & User Interface
```

---

## Key Features

* ESP32-WROOM-32 Integration
* USB Type-C Connectivity
* CH340C USB-to-UART Interface
* Automatic Programming Circuit
* EN (Reset) Push Button
* BOOT (IO0) Push Button
* GPIO Breakout Headers
* Onboard Power LED
* 2-Layer PCB Layout
* Ground Copper Pour
* ERC Verification
* DRC Verification
* Gerber Generation
* BOM Generation

---

# PCB Layout

## Top Layer

![Top View](TOP_VIEW.png)

---

## Bottom Layer

![Bottom View](BOTTOM_VIEW.png)

---

## Complete PCB View

![Final View](FINAL_VIEW.png)

---

# 3D Visualization

## Front View

![3D Front View](3D_FRONT_VIEW.png)

---

## Back View

![3D Back View](3D_BACK_VIEW.png)

---

## Schematic

The complete schematic is available in:

**SCHEMATIC_ESP32_WROOM_BOARD.pdf**

---

## Major Components

* ESP32-WROOM-32
* CH340C USB-UART Converter
* AMS1117-3.3 Voltage Regulator
* USB Type-C Connector
* SS8050 Transistors
* Push Buttons
* LEDs
* Resistors
* Capacitors
* GPIO Headers

---

## Manufacturing Outputs

Included manufacturing files:

* Gerber Package
* Drill Files
* Bill of Materials (BOM)
* KiCad Project Files
* ERC Report
* DRC Report

---

## Design Validation

### Electrical Rule Check (ERC)

* ERC Performed
* Major schematic issues resolved
* Final schematic verified

### Design Rule Check (DRC)

* DRC Performed
* Design verified successfully
* Final PCB passed DRC checks

---

## Skills Demonstrated

### PCB Design

* Schematic Capture
* PCB Layout Design
* Component Placement
* Signal Routing
* Ground Copper Pour
* Design Rule Verification

### Hardware Design

* ESP32 Hardware Integration
* USB Interface Design
* Power Supply Design
* Auto Programming Circuit Design

### Manufacturing Preparation

* Gerber Generation
* BOM Generation
* Production Output Preparation

---

## Repository Contents

* PCB Layout Files
* Schematic Files
* Manufacturing Outputs
* Design Reports
* PCB Images
* 3D Render Images

---

## Future Improvements

* PCB Fabrication
* Hardware Assembly
* Functional Validation
* Performance Testing
* Revision 2 Hardware Improvements

---

## Author

**Moksh Prajapati**

Electronics Engineering Student

PCB Design | KiCad | Altium Designer | ESP32 Hardware Design
