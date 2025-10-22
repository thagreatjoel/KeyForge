# KeyForge ⌨️

*A Custom TKL Mechanical Keyboard (RP2040)*

A DIY Tenkeyless (TKL) mechanical keyboard powered by the **RP2040 microcontroller**, designed and routed in **EasyEDA**.  
This open-source build features per-key diodes, USB-C, and simple hand-soldering–friendly SMD components.

---

## 🧠 Features
- Powered by **RP2040** (same chip as Raspberry Pi Pico)
- **USB-C** interface
- **87-key TKL layout** (no numpad)
- **Hot-swap compatible** footprint (optional)
- **SMD diodes (1N4148)** for each key
- **Reset + BOOT buttons**
- Fully open-source schematic and PCB

---

## ⚙️ Required Components (BOM)

| Qty | Component | Description | LCSC Code | Price (USD) |
|-----|------------|--------------|------------|--------------|
| 1x  | RP2040 Microcontroller | Main MCU | C2040 | 1.14 |
| 87x | Diode 1N4148 (SMD SOD-123) | For each switch | C181134 | 0.0069 ea |
| 1x  | Resistor 10KΩ (0603) | Pull-up | C5362358 | 0.0011 |
| 2x  | Capacitor 0.1µF (0603) | Decoupling | C14663 | 0.0024 ea |
| 1x  | Capacitor 10µF (0603) | Power smoothing | C96446 | 0.0175 |
| 1x  | USB-C Connector (16-pin) | USB connection | — | ~0.40 |
| 1x  | Tactile Switch | Reset button | — | ~0.10 |
| 1x  | Pin Header (2x3) | SWD Debug | — | ~0.05 |
| 87x | MX Mechanical Switch | Key switches | — | ~0.35 ea |
| 1x  | 3.3V Regulator (AMS1117-3.3) | Power regulator | — | ~0.12 |
| 1x  | Ferrite Bead (Optional) | USB filtering | — | ~0.03 |

💡 **Estimated total:** ~$45–50 (depends on switches & PCB order)

---

## 🔌 Pin Mapping (Matrix Example)
| Row | GPIO | Col | GPIO |
|-----|------|-----|------|
| R0 | GP0 | C0 | GP10 |
| R1 | GP1 | C1 | GP11 |
| R2 | GP2 | C2 | GP12 |
| R3 | GP3 | C3 | GP13 |
| R4 | GP4 | C4 | GP14 |
| R5 | GP5 | C5 | GP15 |

*(Customize in firmware as needed)*

---

## 🧰 Tools Used
- **EasyEDA** – PCB design & routing  
- **QMK / KMK** – Firmware (customizable)  
- **LCSC** – Component sourcing  
- **JLCPCB** – PCB manufacturing  

---

## 🧾 Notes
- Always add **0.1µF + 10µF capacitors** near the RP2040’s power pins.  
- Ensure **USB D+ / D-** traces are **differential and short**.  
- Diodes must be oriented **anode → column**, **cathode → row**.  
- Include **test pads** or headers for debugging (SWD / UART).  

---

## 📜 License
This project is released under the **MIT License**.  
Feel free to modify, build, and share your version!


> 💡 This entire project, including the schematic and PCB routing, was fully designed and built on a mobile device using EasyEDA Web.
