# Supplier quote request (RFQ) list

Date: 25 December 2026
Purpose: Get comparable quotes to replace the planning estimates in `bom-draft.md`. Ask every supplier for the same quantities: **100 / 500 / 1,000 / 5,000 units**, plus sample pricing.

For every quote, record: unit price, MOQ, lead time, payment terms, freight/duties to India, validity period, certifications/documentation, defect/warranty terms, and whether price includes GST.

## 1. Miniature camera assembly (highest priority)

Ask Shenzhen endoscope/camera-module suppliers and Indian importers.

Specification to quote:
- Lens outer diameter 3.1-3.5mm
- Resolution 1080P class, CMOS sensor, state exact sensor model
- Optimum focal length about 10-50mm; quote focal options
- 6 LEDs around lens, state LED type, brightness and heat/power
- Flex cable length options and connector type (state pin count/pitch)
- Interface: DVP / MIPI / USB — state which, and compatible processors
- Waterproof/dustproof rating of tip (IP67 claim), anti-fog coating
- Operating temperature and expected tip surface temperature
- Sample quantity price (5-20 pcs) and volume pricing

Questions:
- Can you supply camera + LED + flex as one tested assembly?
- What is your defect rate and outgoing QC process?
- Do you have reference designs for ESP32-S3 or similar Wi-Fi SoC?
- Any existing ear-cleaner/otoscope customers or reference products?

## 2. Processor / Wi-Fi module

Ask Espressif distributors in India and module suppliers.

- ESP32-S3-WROOM-1 variants (N4R2 / N8R8 / N16R2) — quote each
- Confirm PSRAM, flash, antenna type and camera interface support
- Firmware/streaming reference support for 1080P at about 20fps
- WPC/ETA and BIS documentation for India sale
- Programming/flashing service cost if offered

## 3. Gyroscope / IMU

- 3-axis or 6-axis IMU suitable for image orientation stabilisation
- I2C/SPI interface, low power, small package
- Driver/library support for ESP32-S3
- Quote alternatives at different price points

## 4. Battery and charging

Ask Indian Li-Po suppliers and importers.

- 3.7V, 230-300mAh, size constrained for a pen-style handle (state dimensions)
- Built-in protection circuit (over-charge, over-discharge, short circuit)
- BIS registration, UN38.3 test summary, MSDS
- Cycle life and self-discharge
- USB-C charging IC options, charge time target about 60 minutes
- Sample and volume pricing; air-freight restrictions

## 5. PCB fabrication + SMT assembly (India)

Ask Indian PCBA houses (for example in Bengaluru, Hyderabad, Gujarat) and one China option for comparison.

- 2-layer and 4-layer options, small pen-style board
- SMT assembly including ESP32-S3 module, IMU, charging IC, USB-C, switch
- Setup/stencil/programming fees
- Component sourcing: turnkey vs consigned
- Functional test and firmware flashing per board
- Quote at 100 / 500 / 1,000 / 5,000 boards

## 6. Enclosure, depth stop and silicone tips

Ask injection moulding and silicone moulding suppliers in India.

- Handle enclosure in ABS/PC: soft tool (aluminium) vs steel tool pricing
- Tool life, cavity count, lead time, material grades and colours
- Per-part price at 1,000 / 5,000 / 10,000
- Silicone scoop tips: medical/food-grade silicone options, hardness (Shore A), mould cost, per-tip price, sterile vs non-sterile packing
- Depth-stop ring part and assembly method
- IP67 sealing approach for tip/handle joint

## 7. Final assembly, test and packaging

- Box-build assembly: PCB + battery + camera + enclosure + tips
- Functional test: camera image, LED, Wi-Fi streaming, charging, button
- Burn-in / QC sampling plan and defect handling
- Packaging: retail box, tip tray, USB-C cable, manual printing
- Labelling: serial numbers, batch traceability, BIS/CDSCO label requirements once confirmed

## 8. Certification and regulatory consultants

- CDSCO classification opinion for powered camera ear cleaner with app
- BIS requirements for battery, charger and wireless module (WPC/ETA)
- Electrical safety and EMC testing scope and cost
- Labelling and claims review

## Email template

Subject: Quote request — camera-guided ear cleaner components (100-5,000 units)

Hello,

We are developing a premium camera-guided ear cleaner for the Indian market and are collecting supplier quotes. Please quote the item(s) below at 100 / 500 / 1,000 / 5,000 units, plus sample pricing.

Item: [paste specification from the relevant section above]

Please include:
- Unit price and currency, MOQ, lead time
- Freight and duties to India (or ex-works, clearly stated)
- Certifications/documentation available
- Warranty/defect terms
- Quote validity period

Thank you,
[Name, company, phone]

## Quote comparison table

| Supplier | Item | 100 | 500 | 1,000 | 5,000 | MOQ | Lead time | Certs | Notes |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |  |  |
