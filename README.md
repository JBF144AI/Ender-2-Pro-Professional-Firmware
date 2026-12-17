# Ender-2 Pro Custom Marlin Firmware

### An enhanced Marlin firmware experience for the Creality Ender-2 Pro.

This project is a customized version of Marlin firmware, specifically configured for the Creality Ender-2 Pro.

The goal is to improve temperature control, bed leveling, usability and printer safety while providing useful features that are not always available in stock firmware.

## ✨ Features

### 🌡️ Advanced Temperature Control
- **MPC Hotend Control:** Model Predictive Control for more advanced hotend temperature regulation.
- **PID Bed Heating:** PID-based bed temperature control for consistent heating performance.

### 📐 Bed Leveling & Visualization
- **CR Touch Support:** Automatic bed leveling using the CR Touch sensor.
- **Bed Mesh Visualization:** View measured bed mesh values directly on the printer's display.
- **Probe Offset Configuration:** Customized probe offsets for the Ender-2 Pro.

### 🎛️ User Experience
- **Baby Stepping:** Fine Z-offset adjustments during printing.
- **View Bed Mesh:** Easily inspect bed leveling measurements.
- **Display Buzzer:** Audible feedback through the printer's display.

### 🛡️ Safety & Reliability
- Thermal protection configurations.
- Bed temperature monitoring.
- Software endstops.
- Additional firmware safety configurations.

## 🔧 Hardware Compatibility

| Component | Configuration |
|---|---|
| Printer | Creality Ender-2 Pro |
| Mainboard | V2.4.S4 |
| MCU | HC32F460 |
| Bed Leveling | CR Touch |
| Firmware | Marlin |
| Build Environment | PlatformIO |

## 🚀 Why This Firmware?

Unlike a basic stock configuration, this firmware combines several useful improvements into one customized package.

Its main advantages include:

- Advanced hotend temperature control with MPC.
- Dedicated PID bed temperature control.
- Direct bed mesh visualization on the printer screen.
- CR Touch integration with customized probe geometry.
- Improved control over the first printing layer through Baby Stepping.
- Additional safety-oriented firmware configurations.

The focus is not simply adding features, but making them work together in a firmware configuration designed specifically for the Ender-2 Pro.

## ⚙️ Installation

1. Download the firmware release from this repository.
2. Copy the firmware file to a compatible microSD card.
3. Follow the required firmware flashing procedure for the Ender-2 Pro.
4. Restart the printer.
5. Verify the firmware version and check the printer's configuration.

**Important:** Firmware compatibility depends on the exact motherboard and hardware configuration. Always verify compatibility before flashing.

## ⚠️ Disclaimer

This is a community-developed custom firmware project.

Although safety-related firmware protections are configured, firmware cannot guarantee protection against every electrical, mechanical or hardware failure.

Always supervise initial testing and verify that thermal protections and printer functions operate correctly.

Use this firmware at your own risk.

## 📖 Credits

- Based on the open-source [Marlin Firmware](https://github.com/MarlinFirmware/Marlin) project.
- Customized and configured specifically for the Creality Ender-2 Pro.

## 👨‍💻 Developer

**JBF144AI**

Developed with a focus on 3D printing, firmware customization and improving the Ender-2 Pro experience.

---

⭐ If you find this project useful, consider giving the repository a star!
