# JBF144AI Ender-2 Pro Enhanced Firmware

### An enhanced Marlin firmware configuration developed specifically for the Creality Ender-2 Pro.

This project is a customized version of Marlin firmware, designed to improve temperature control, bed leveling, printer safety and overall usability.

The firmware combines advanced temperature management, CR Touch integration, bed mesh visualization and additional safety configurations in one customized package.

---

## 🎯 The Problem & The Motivation

As I wanted to upgrade my Ender-2 Pro to a newer version of Marlin and have features such as **View Bed Mesh**, I faced an unexpected challenge: my motherboard (V2.4.S4, HC32F460) is relatively uncommon, making it difficult to find compatible firmware with the features I wanted.

Instead of compromising on functionality or relying on outdated firmware, I decided to take on the challenge myself and develop my own custom Marlin firmware specifically for the Ender-2 Pro.

My goal was not simply to make Marlin work on this motherboard, but to create a firmware that combines modern features, improved safety, reliability and an enhanced user experience.

This project is the result of that effort.


## 🏆 A Unique Feature: View Bed Mesh

One of the main highlights of this project is its **View Bed Mesh** functionality.

This project aims to bring Bed Mesh visualization directly to the Ender-2 Pro display, allowing users to inspect their bed leveling measurements without requiring an external computer or additional software.

Our goal is to make advanced bed leveling visualization accessible through a free, customized firmware solution.

**Advanced features. No additional cost.**

## ✨ Features

### 🌡️ Advanced Temperature Control
- **MPC Hotend Control:** Model Predictive Control for advanced hotend temperature regulation.
- **PID Bed Heating:** PID-based bed temperature control.
- **Temperature Monitoring:** Additional temperature monitoring and protection configurations.

### 📐 Bed Leveling & Calibration
- **CR Touch Support:** Automatic bed leveling using the CR Touch sensor.
- **Bed Mesh Visualization:** View measured bed mesh values directly on the printer's display.
- **Customized Probe Offsets:** Configured specifically for the Ender-2 Pro.
- **Optimized Bed Geometry:** Corrected probing area and bed dimensions.

### 🎛️ User Experience
- **Baby Stepping:** Fine Z-offset adjustments during printing.
- **View Bed Mesh:** Inspect bed leveling measurements directly from the display.
- **Display Buzzer:** Audible feedback through the printer's display.
- **SD Card Support:** Configured SD card functionality.

### 🛡️ Safety Features
Safety was one of the main priorities during firmware development.

The configuration includes:

- Thermal runaway protection.
- Hotend temperature protection.
- Bed temperature monitoring.
- `WATCH_BED_TEMP_INCREASE` enabled.
- Software endstops.
- CR Touch integration.
- Additional firmware safety configurations.

These protections help improve printer safety but cannot prevent every possible hardware or electrical failure.

---

## 🔧 Bug Fixes & Improvements

Several hardware configuration and firmware issues were identified and corrected during development.

### Motion & Bed Leveling
- Fixed reversed X-axis movement.
- Fixed reversed Y-axis movement.
- Corrected bed dimensions from 200 × 200 mm to 165 × 165 mm.
- Corrected CR Touch probing geometry.
- Fixed probe positioning that caused probing points to move outside the bed.
- Configured custom probe offsets:
  - X: -35.5 mm
  - Y: -18.5 mm
  - Z: 0 mm
- Corrected probe configuration and pin assignment.
- Fixed Bed Mesh visualization menu integration.

### Temperature Control
- Added MPC hotend temperature control.
- Configured PID bed temperature control.
- Improved bed heating performance through temperature calibration.

### Firmware Compilation & Configuration
- Fixed PlatformIO compilation errors.
- Corrected serial port configuration.
- Replaced outdated `K1` configuration with `PID_K1`.
- Added missing `START_MENU()` integration for View Bed Mesh.
- Corrected SD card read functionality.

### User Interface
- Integrated Bed Mesh viewing functionality into the display menu.
- Added support for inspecting leveling measurements directly on the printer.

---

## 🖥️ Hardware Compatibility

| Component | Configuration |
|---|---|
| Printer | Creality Ender-2 Pro |
| Mainboard | V2.4.S4 |
| MCU | HC32F460 |
| Bed Leveling Sensor | CR Touch |
| Firmware Base | Marlin |
| Bed Dimensions | 165 × 165 mm |

**Important:** This firmware is configured for the specified hardware. Compatibility with other motherboard revisions is not guaranteed.

---

## 💻 Development Environment

The firmware was developed and configured using:

- **Programming Language:** C++
- **IDE:** Visual Studio Code
- **Build System:** PlatformIO
- **Firmware Framework:** Marlin
- **Target Platform:** HC32

The configuration was customized through Marlin's configuration files and compiled using PlatformIO.

---

## 🚀 Installation

### Ender-2 Pro Firmware Installation

Follow these steps carefully when installing the firmware:

1. Format a compatible microSD card.
2. Create a folder named `user` in the root directory of the SD card.
3. Copy the firmware `.bin` file into the `user` folder.
4. Make sure the firmware file has a different filename each time you flash a new version.
5. Insert the microSD card into the printer.
6. Restart the printer and allow the firmware update process to complete.
7. Verify that the new firmware has been installed successfully.

**Important Installation Notes:**

- The firmware file must be placed inside the `user` folder.
- Use a different filename for every new firmware installation.
- Do not interrupt the flashing process.
- Make sure the firmware matches your motherboard.

---

## ⚠️ Disclaimer

This is an independently developed custom firmware project based on Marlin.

Although additional safety configurations have been implemented, no firmware can guarantee complete protection against hardware failures, electrical problems or mechanical faults.

Always supervise your printer, especially during initial testing.

Use this firmware at your own risk.

---

## 📖 Credits

This project is based on the open-source Marlin Firmware project.

Original project:
https://github.com/MarlinFirmware/Marlin

All custom configurations and modifications were developed specifically for the Creality Ender-2 Pro.

---

## 👨‍💻 Developer

**JBF144AI**

Developed with an interest in embedded systems, firmware development, 3D printing and mechatronics.

If you find this project useful, consider giving this repository a ⭐ Star!
