# ESP32-WROOM-32 Development Board PCB

## Project Overview

A custom ESP32-WROOM-32 Development Board designed in KiCad 10 to support firmware development, debugging, and embedded hardware prototyping.

The board integrates USB Type-C connectivity, CH340C USB-to-UART programming, AMS1117-3.3V power regulation, automatic programming circuitry, GPIO breakout headers, and onboard user controls.

This project demonstrates the complete PCB design workflow from schematic capture to manufacturing output generation.

---

## Project Specifications

| Parameter           | Value                    |
| ------------------- | ------------------------ |
| PCB Software        | KiCad 10                 |
| PCB Size            | 52 mm × 29 mm            |
| Layer Count         | 2 Layers                 |
| Microcontroller     | ESP32-WROOM-32           |
| USB Interface       | USB Type-C               |
| USB-UART IC         | CH340C                   |
| Voltage Regulator   | AMS1117-3.3              |
| Programming Support | Auto Programming Circuit |
| Design Verification | ERC Passed, DRC Passed   |

---

## Hardware Architecture

USB Type-C (5V Input)

↓

AMS1117-3.3V Regulator

↓

ESP32-WROOM-32

↓

GPIO Headers / User Interface

---

## Key Features

* ESP32-WROOM-32 Integration
* USB Type-C Connectivity
* CH340C USB-to-UART Interface
* Automatic Programming Circuit
* EN (Reset) Button
* BOOT (IO0) Button
* GPIO Breakout Headers
* Onboard Power LED
* 2-Layer PCB Layout
* ERC Verified
* DRC Verified
* Gerber Package Generated
* BOM Generated

---

## PCB Layout

### Top Layer

TOP_VIEW.png

### Bottom Layer

BOTTOM_VIEW.png

### Complete PCB View

FINAL_VIEW.png

---

## 3D Visualization

### Front View

3D_FRONT_VIEW.png

### Back View

3D_BACK_VIEW.png

---

## Schematic

Project schematic is included in:

SCHEMATIC_ESP32_WROOM_BOARD.pdf

---

## Manufacturing Outputs

Included Files:

* Gerber Package
* Drill Files
* Bill of Materials (BOM)
* KiCad Source Files
* ERC Report
* DRC Report

---

## Design Validation

### Electrical Rule Check (ERC)

* ERC Performed
* All major schematic issues resolved

### Design Rule Check (DRC)

* DRC Performed
* Final Design Passed DRC Verification

---

## Skills Demonstrated

### PCB Design

* Schematic Capture
* PCB Layout Design
* Component Placement
* Routing Optimization
* Ground Copper Pour
* Design Verification

### Hardware Design

* ESP32 Hardware Integration
* USB Interface Design
* Power Supply Design
* Auto Programming Circuit Design

### Manufacturing Preparation

* Gerber Generation
* BOM Generation
* Manufacturing Output Preparation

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

* PCB Fabrication and Assembly
* Hardware Validation Testing
* Functional Bring-Up
* Performance Optimization
* Revision 2 Hardware Updates

---

## Author

Moksh Prajapati

Electronics Engineering Student

PCB Design | KiCad | Altium Designer | ESP32 Hardware Design
