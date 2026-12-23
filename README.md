# iotmodulehub
# IoTModuleHub — GNSS, RTK & UWB Integration Resources

Open technical documentation, integration checklists, and reference code for embedded and hardware engineers working with industrial **OEM GNSS**, **dual-band L1+L5 RTK**, **GNSS/INS**, and **UWB positioning** modules.

Full product catalog, datasheets, EVB kits, and volume pricing: **[iotmodulehub.com](https://iotmodulehub.com)**

---

## Featured Modules & Quick Specs

| Model | Type | Key Specs | Typical Applications |
| :--- | :--- | :--- | :--- |
| **[SKG12MI-03G](https://iotmodulehub.com/collections/gnss-module/)** | Dual-Band GNSS/INS | L1+L5 (GPS, BDS, GLONASS, Galileo, QZSS), integrated 3-axis gyro/accel, auto GNSS/INS switching, `16.0 × 12.2 × 2.4 mm`, UART0 (`115200 8-N-1`), NMEA0183 / GPATT | Vehicle navigation, smart bus systems, urban canyon dead reckoning |
| **[SKG123NR](https://iotmodulehub.com/collections/gnss-module/)** | High-Precision RTK GNSS | Dual-frequency L1+L5, centimeter-level RTK fix | UAVs, robotics, precision agriculture, machine control |
| **[SKG122S](https://iotmodulehub.com/collections/gnss-module/)** | Standard Multi-GNSS | Compact SMD footprint, low power consumption | Asset trackers, telematics boards, IoT nodes |
| **[SKU609](https://iotmodulehub.com/collections/uwb-positioning/)** | UWB Tag Module | IEEE 802.15.4-2011, nRF52832 + DW1000 + GD32F130G8U6 (ARM Cortex-M3), TWR/TDOA, UART/IIC, `2.8–3.6 V`, `28.8 × 15.8 × 2.5 mm`, CE/FCC/RoHS | Indoor positioning (RTLS), two-way ranging, drone follow-me, asset tracking |

---

## Repository Structure

```text
├── docs/
│   ├── gnss-pcb-layout-checklist.md
│   └── nmea-gpatt-parsing-notes.md
├── examples/
│   └── python/
│       └── parse_nmea_serial.py
└── README.md
