# Draft BOM and component research

Date: 25 December 2026
Status: Initial estimates for issue #3. Retail component prices found on this date are cited; volume figures are planning estimates, not supplier quotes. Confirm with suppliers before committing.

## Reference product specifications

Premium competitors set the technical bar. Bebird models list a 3.1-3.5mm lens, 10MP/1080P camera, 2.4GHz Wi-Fi at about 20fps, gyroscope, 180-300mAh battery, about 60-80 minutes use, and USB-C charging. Source: https://bebird.com/pages/compare

Our draft target: 3.5mm-class lens, 1080P live view, 6 LEDs, gyroscope for image orientation, 230-300mAh battery, USB-C charging, depth-limited soft replaceable tips.

## Component options found

| Part | Option / evidence | Indicative price |
| --- | --- | --- |
| Processor + Wi-Fi | ESP32-S3-WROOM-1 module (Wi-Fi + BLE, camera interface). Robu retail listings: N4R2 Rs 379, N8R8 Rs 409, N16R2 Rs 449. Source: https://robu.in/product/espressif-esp32-s3-wroom-1-n8r8-modules/ | Rs 379-Rs 449 retail single |
| Camera sensor (prototype) | OV2640 2MP module. Robu/OL Electronics listings around Rs 239-Rs 289. Note: standard modules are too large for a 3.5mm ear tip; useful for bench prototype only. Source: https://robu.in/product/0-3mp-ov2640-v1-0-camera-module-with-high-quality-sccb-connector/ | Rs 239-Rs 289 retail single |
| Prototype dev board | ESP32-S3 camera development boards in India around Rs 2,729-Rs 2,779. Source: https://robu.in/product/dfrobot-firebeetle-2-board-esp32-s3-n16r8-aiot-microcontroller-with-camera-wi-fi-bluetooth-on-board/ | About Rs 2,729 |
| Miniature endoscope camera | 3.9mm Wi-Fi endoscopes retail in India from about Rs 2,599 for a complete industrial product; the camera/lens/flex assembly would need a custom supplier quote for ear-tip size and focal length (10-50mm class). Source: https://luxtronics.in/product/luxtronics-y15-3-9mm-wifi-hd-industrial-endoscope-2m-black | Custom quote needed |
| Battery | 3.7V 250mAh Li-Po retail example Rs 159.30; small 3.7V cells in India commonly Rs 100-Rs 500 depending on size/quality. Sources: https://thingbits.in/products/lithium-ion-polymer-battery-3-7v-250mah and https://energy.siritech.net/lithium-polymer-battery/ | Rs 100-Rs 500 retail |
| PCB + SMT assembly | India guides: SMT assembly roughly Rs 100-Rs 500/board at standard complexity, final assembly Rs 200-Rs 1,000/unit for simple products, functional test Rs 100-Rs 500/unit; one marketplace listing shows SMT about Rs 35/piece at 500+ and box-build about Rs 45/piece at 500+. Sources: https://www.brahmmachines.com/blog/hardware-cost-india and https://yesbatch.com/search?problem=manufacturing | Volume-dependent |
| Enclosure tooling | Injection mould estimates in India: aluminium soft tool Rs 1-3 lakh, P20 steel production tool Rs 4-12 lakh, complex tools higher; moulded parts then roughly Rs 50-Rs 500/unit depending on size/complexity. Source: https://www.brahmmachines.com/blog/hardware-cost-india | One-time tooling + per-unit |
| Prototype enclosure | 3D-printed enclosure roughly Rs 500-Rs 5,000/unit depending on size/finish. Source: https://www.brahmmachines.com/blog/hardware-mvp-india | Prototype only |

## Draft production BOM estimate (about 1,000 units)

Planning ranges only. The miniature camera assembly is the biggest unknown and needs supplier quotes.

| Item | Estimate per unit |
| --- | ---: |
| Miniature camera + lens + LED + flex assembly (3.5mm class) | Rs 450-Rs 900 |
| ESP32-S3 module | Rs 280-Rs 420 |
| Gyroscope/IMU | Rs 80-Rs 180 |
| Battery 230-300mAh with protection | Rs 90-Rs 160 |
| Charging/power ICs, USB-C, switch, passives | Rs 120-Rs 250 |
| PCB + SMT assembly | Rs 80-Rs 200 |
| Moulded handle, depth stop and enclosure parts | Rs 80-Rs 200 |
| Silicone tip set | Rs 40-Rs 120 |
| Cable, packaging and manual | Rs 120-Rs 250 |
| Final assembly, test and QC | Rs 80-Rs 180 |
| **Estimated unit BOM + assembly** | **Rs 1,420-Rs 2,860** |

Excluded: tooling amortisation, certification/regulatory, app development, freight/duties, warranty/replacements, marketing, channel fees and taxes.

## What this means for pricing

At a premium price above Rs 2,999, margins are tight if BOM lands at the high end. As a planning rule, target BOM + assembly at or below about 40-50% of selling price:

- At Rs 3,999 selling price, target BOM + assembly about Rs 1,600-Rs 2,000
- At Rs 4,999 selling price, target about Rs 2,000-Rs 2,500
- At Rs 5,999 selling price, target about Rs 2,400-Rs 3,000

So either the camera assembly must be sourced near the low end, or the premium price likely needs to be closer to Rs 4,999+ with clear safety/quality proof. Validate willingness to pay before locking price (issue #1).

## Prototype cost estimate

A bench prototype using an ESP32-S3 camera dev board (about Rs 2,729), battery, LEDs, 3D-printed handle/tip parts and miscellaneous parts is roughly Rs 4,000-Rs 10,000 per unit excluding labour, depending on enclosure finish and whether a donor endoscope is bought for its camera. This is for learning latency, orientation, heat and ergonomics — not for use in ears until safety design and testing are in place.

## Supplier actions next

- [ ] Get quotes for 3.1-3.5mm camera/lens/LED flex assemblies with 10-50mm focal range (Shenzhen endoscope suppliers and Indian importers)
- [ ] Confirm ESP32-S3 variant, PSRAM size and streaming latency at 1080P/20fps
- [ ] Source IMU/gyroscope options and test orientation stability
- [ ] Get battery quotes with BIS/UN38.3 documentation and protection circuit
- [ ] Quote PCB + SMT + box-build at 100 / 500 / 1,000 units in India
- [ ] Quote soft-tool vs steel-tool enclosure options and silicone tip moulding
