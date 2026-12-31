# Living Twin Edge

**Visualization for Edge AI & Living Digital Twin of rooms and buildings—powered by ESP32-S3 (ES3C28P), a 3-tier architecture, Web Portal, and Desktop Provisioning App.**

![Platform](https://img.shields.io/badge/Platform-ESP32--S3%20\(ES3C28P\)-blue) ![Firmware](https://img.shields.io/badge/Firmware-ESP--IDF%20%7C%20LVGL-green) ![Edge AI](https://img.shields.io/badge/Edge%20AI-TFLite%20Micro%20%7C%20ESP--NN%20\(INT8\)-orange) ![Stack](https://img.shields.io/badge/Stack-TypeScript%20%7C%20React%20%7C%20Node.js%20%7C%20PostgreSQL-informational) ![Status](https://img.shields.io/badge/Status-Concept%20%26%20Planning-yellow)

> **Project Status Notice:** Living Twin Edge is currently in the **concept and pre-prototype planning phase**. Hardware specifications are referenced from manufacturer datasheets (ES3C28P, Sensirion SCD41, Plantower PMS5003, Sensirion SPS30), while performance metrics, power budgets, Edge AI targets, and Digital Twin simulation tolerances listed below are engineering planning targets to be validated through physical testing.

---

## Overview

**Living Twin Edge** brings rooms and buildings to life as a real-time **Living Digital Twin**. Built on an all-in-one **ESP32-S3 (ES3C28P)** touchscreen node paired with $CO_2$, temperature, humidity, and PM2.5 sensors, it runs lightweight **INT8 Edge AI** models directly on the device to detect sensor anomalies and forecast $CO_2$ levels 15 minutes ahead. Telemetry drives a web-based Digital Twin where facility managers can monitor live floorplans, replay historical events, and run "what-if" ventilation simulations before taking action.

### Core Components

1. **Living Twin Station (Edge Hardware):** Wall-mounted ES3C28P node with a 2.8" capacitive touchscreen, Sensirion SCD41 ($CO_2$/Temp/RH), UART PM2.5 sensor, MicroSD slot, RGB status LED, speaker, and LiPo backup battery inside a ventilated, thermally isolated enclosure.
2. **Living Twin Firmware (Edge AI):** Dual-core C/C++ firmware built on **ESP-IDF** and **LVGL**. Runs quantized **INT8** models via **TensorFlow Lite Micro** and **ESP-NN** for on-device anomaly detection and 15-minute $CO_2$ forecasting, with MicroSD ring-buffer logging and power-fail-safe OTA updates.
3. **Living Twin Portal (Digital Twin):** Full-stack TypeScript platform (Node.js, MQTT, PostgreSQL time-series, React) featuring live room/building floorplans, historical event replay, $CO_2$ mass-balance ventilation simulation, alerting, RBAC, and PDF/CSV reporting.
4. **Living Twin Desk (Desktop App):** Cross-platform desktop utility (Electron / Tauri, targeting Windows) connecting via USB-C serial for offline-capable device registration (binding a device 1:1 to a room with room dimensions), Wi-Fi setup, calibration, health diagnostics, SD CSV export, and firmware/model flashing.

---

## Key Features

* **Real-Time Living Digital Twin:** Synchronizes physical room air quality to an interactive building/floorplan view within 10 seconds, clearly displaying last-updated timestamps if a node goes offline.
* **Historical Replay & Ventilation Simulation:** Scrub through past air-quality events and simulate the impact of opening vents or limiting occupancy using a calibrated $CO_2$ mass-balance model (with explicit assumptions and uncertainty ranges).
* **On-Device Edge AI (15-Min $CO_2$ Forecast & Anomaly Detection):** Predicts $CO_2$ trends and flags stuck/spiking sensors directly on the ESP32-S3, automatically falling back to current-value threshold alerts if model confidence is low.
* **Privacy by Design:** Uses **air quality metrics only**—no microphone, no camera, no personal data, and no occupant counting or identification.
* **Offline Resilience:** Continues analyzing, forecasting, displaying local alerts, and logging to MicroSD during Wi-Fi outages, backfilling data automatically when reconnected.
* **Fail-Safe Signed OTA:** Cryptographically signed firmware and decoupled AI model updates with automatic rollback on boot failure or mid-update power loss.

---

## System Architecture

```text
[SCD41 (I2C: CO2/Temp/RH)] ──┐
                             ├──► [ESP32-S3 (ES3C28P) Dual-Core @ 240 MHz]
[PM2.5 Sensor (UART)] ───────┘                      │
                  ┌─────────────────────────────────┴─────────────────────────────────┐
                  ▼                                                                   ▼
         Core 1: Sensing & Edge AI                                          Core 2: UI & Connectivity
         ├─ Sensor Polling & Filtering                                      ├─ 2.8" IPS Display (LVGL)
         ├─ Threshold & Anomaly Checks                                      ├─ Capacitive Touch (FT6336G)
         └─ TFLite Micro + ESP-NN (INT8)                                    ├─ MicroSD Ring Buffer (SDIO)
            • 15-min CO2 Forecast                                           └─ Wi-Fi (MQTT / HTTPS) & OTA
            • Sensor Fault Detection                                                  │
                                                                                      ▼
                                                                           [Node.js + MQTT + PostgreSQL]
   [Living Twin Desk (Electron/Tauri)] ◄─────── USB-C Serial ──────►       [Digital Twin Simulation Engine]
   (Room Binding, Calibration, Flashing)                                              │
                                                                                      ▼
                                                                           [Living Twin Portal (React)]
```

---

## Hardware Specifications & Pinout (ES3C28P)

### Main Board & Sensors

| Subsystem | Specification | Role in Living Twin Edge |
| :--- | :--- | :--- |
| **MCU & Memory** | ESP32-S3 N16R8 (Dual-core Xtensa LX7 @ 240 MHz, 16 MB Flash, 8 MB PSRAM, 128-bit Vector) | Core 1 for sensors & Edge AI; Core 2 for LVGL UI & Wi-Fi; PSRAM for buffers & model workspace |
| **Display & Touch** | 2.8" IPS TFT ($240 \times 320$, ILI9341V, SPI) + Capacitive Touch (FT6336G, I2C `0x38`) | Mini room twin view, live metrics, 15-min forecast, alert status, and touch controls |
| **$CO_2$ / Temp / RH** | Sensirion SCD41 (I2C `0x62`, 400–5,000 ppm, \~60s response) | Primary air quality sensing (thermally isolated with per-unit temperature offset) |
| **PM2.5 Sensor** | UART Laser Dust Sensor (evaluating **Plantower PMS5003** vs. **Sensirion SPS30**) | Particulate matter monitoring (5V UART; final model selected after Month 1–3 lab benchmarks) |
| **Storage & Power** | MicroSD (SDIO), USB-C (primary), 3.7V 2,000 mAh LiPo (TP4054 500 mA charger) | Circular local logging and $\ge 4\text{ hr}$ battery backup during power outages |
| **Indicators** | WS2812B RGB LED (GPIO 42), Speaker | Visual (Green/Yellow/Red) and audible air quality alerts |

### PM2.5 Sensor Candidates (To Be Benchmarked)

| Parameter | Plantower PMS5003 | Sensirion SPS30 |
| :--- | :--- | :--- |
| **Interface & Power** | 3.3V UART (9600 bps), 5.0V supply ($\le 100\text{ mA}$) | UART / I2C (using UART), 5.0V supply (55 mA typ, 80 mA peak) |
| **Range** | $0\text{–}500\text{ }\mu\text{g/m}^3$ | $0\text{–}1,000\text{ }\mu\text{g/m}^3$ |
| **Rated Accuracy** | $\pm 10\text{ }\mu\text{g/m}^3$ ($0\text{–}100$), $\pm 10\%$ ($100\text{–}500$) | $\pm(5\text{ }\mu\text{g/m}^3 + 5\%)$ ($0\text{–}100$), $\pm 10\%$ ($100\text{–}1,000$) |
| **Rated Lifetime (MTTF)** | $\ge 3\text{ years}$ | $> 10\text{ years}$ (24/7 operation) |
| **Dimensions** | $50 \times 38 \times 21\text{ mm}$ | $41 \times 41 \times 12\text{ mm}$ |

### Pinout Reference (ES3C28P)

> **Note:** Always verify pin mappings against your specific board revision before flashing.

| Interface | Pins |
| :--- | :--- |
| **SPI Display (ILI9341V)** | `CS: IO10`, `DC: IO46`, `SCK: IO12`, `MOSI: IO11`, `MISO: IO13`, `BL: IO45` |
| **I2C Shared Bus (Touch `0x38` & SCD41 `0x62`)** | `SDA: IO16`, `SCL: IO15`, `Touch RST: IO18`, `Touch INT: IO17` |
| **MicroSD (SDIO)** | `CLK: IO38`, `CMD: IO40`, `D0: IO39`, `D1: IO41`, `D2: IO48`, `D3: IO47` |
| **Peripherals & Expansion (PM2.5 UART)** | `RGB LED: IO42`, `Battery ADC: IO9`, `Expansion GPIOs: 2, 3, 14, 21` |

---

## Resource Budgets & Mass-Balance Baseline (Planning Targets)

* **Edge AI Footprint:** Quantized **INT8** model $\le 200\text{ KB}$ (stored separately from firmware), running in $\le 50\text{ ms}$ once per minute ($\approx 0.08\%$ CPU duty cycle).
* **Display Framebuffer:** $153,600\text{ bytes}$ (RGB565 $240 \times 320$).
* **Storage & Telemetry:**
  * MicroSD logging (64 bytes/min): $\approx 2.64\text{ MiB}$ per 30 days.
  * Portal database (100 devices @ 1 row/min): $\approx 4.9\text{ GiB/year}$ uncompressed.
* **Battery Estimate:** $\approx 8.9\text{ hours}$ on a 2,000 mAh LiPo at an assumed 180 mA average draw (target: $\ge 4\text{ hours}$ backup with dimmed display).
* **Room Mass-Balance Reference:** In a $100\text{ m}^3$ unventilated meeting room with 10 occupants ($\approx 0.0052\text{ L/s}$ $CO_2$ per person), $CO_2$ rises by $\approx 1,870\text{ ppm/hr}$ ($\approx +470\text{ ppm}$ in 15 minutes)—demonstrating the value of 15-minute early warnings and calibrated room simulation.

---

## Target Acceptance Criteria (v1.0)

*Living Twin Edge is designed as a building management monitoring and visualization tool and is not claimed to be a legally certified measurement instrument.*

| Metric | v1.0 Target |
| :--- | :--- |
| **$CO_2$ Accuracy** | $\pm(75\text{ ppm} + 5\%)$ at 400–2,000 ppm post-calibration across 10 units |
| **Edge AI: $CO_2$ Forecast** | 15-min forecast MAE $\le 100\text{ ppm}$ on unseen rooms; $\ge 80\%$ recall detecting $>1,000\text{ ppm}$ events $\ge 10\text{ min}$ ahead |
| **Edge AI: Resources** | Model $\le 200\text{ KB}$, inference $\le 50\text{ ms}$/cycle, zero UI stutter alongside active Wi-Fi |
| **Digital Twin Accuracy** | Portal reflects live device state within 10s (3 test rooms); ventilation simulation error $\le 20\%$ of measured delta |
| **System Stability** | 30 days continuous operation across 10 units; zero reboots/SD corruption; $\ge 99\%$ telemetry delivery (with SD backfill) |
| **Alert Latency** | On-device and portal alerts delivered within 2 minutes for $\ge 95\%$ of threshold breaches |
| **Battery Backup** | $\ge 4\text{ hours}$ on 2,000 mAh LiPo (dimmed display) with graceful data flush before shutdown |
| **OTA Power-Cut Safety** | 20 forced power-cuts mid-update per unit with 100% boot/rollback recovery |
| **Portal & Security** | $\le 3\text{ s}$ dashboard load time at 100 simulated devices; RBAC verified; zero high-severity vulnerabilities |
| **Usability** | $\ge 8/10$ non-developer installers mount, register via Living Twin Desk, and view the live room in the Digital Twin in $\le 30\text{ min}$ |

---

## 12-Month Development Roadmap

* **Months 1–3 (Hardware, Sensors & Twin Prototype):** Characterize 10 ES3C28P boards, integrate SCD41 and benchmark PMS5003 vs. SPS30, run 72-hour continuous 3-room Digital Twin ingestion tests, and begin real-room data collection.
* **Months 4–6 (Edge AI, Simulation & Core Apps):** Implement calibration, INT8 Edge AI models, MicroSD circular logging, Digital Twin simulation engine, Living Twin Desk v1, and power-fail-safe OTA updates.
* **Months 7–9 (Scaling, Security & Pilot Batch):** Add RBAC, PDF/CSV reporting, load/security testing, ventilated enclosure design, and produce 60 pilot units.
* **Months 10–12 (Field Pilots & v1.0 Release):** Deploy 30-day pilots across 6 buildings, tune Edge AI and room mass-balance models with field data, finalize manuals, and deliver v1.0.

---

## Suggested Repository Structure

```text
living-twin-edge/
├── docs/               # Proposal, architecture diagrams, pinouts, API contracts, test reports
├── hardware/           # Enclosure CAD, wall-mount files, BOM, test fixtures
├── firmware/           # ESP-IDF + LVGL C/C++ firmware & TFLite Micro / ESP-NN integration
├── edge-ai/            # Data pipeline, training scripts, INT8 quantization, benchmarks
├── portal/             # TypeScript Node.js backend, MQTT, PostgreSQL, Digital Twin engine, React UI
├── desktop/            # Living Twin Desk (Electron / Tauri) USB-C provisioning & calibration app
└── README.md
```

---

## References

* **Hardware:** LCDWIKI *2.8inch ESP32-S3 Display (ES3C28P Specification V1.0)*, *ESP32-S3-ES3C28P BSP*, and LCD Wizard pinout notes.
* **Sensors:** Sensirion *SCD41 / SCD4x Datasheet*, Sensirion *SPS30 Datasheet*, Plantower *PMS5003 Data Manual V2.3*, and *WHO Global Air Quality Guidelines (2021)*.
* **Edge AI:** Espressif *ESP-NN* (GitHub) and *Edge-AI with ESP32-S3 Workshop* (Espressif Developer Portal).
