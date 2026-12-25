# Bench prototype build plan

Date: 25 December 2026
Purpose: Learn fast — streaming latency, image orientation, LED heat, flange seating and scoop ergonomics — before spending on custom camera assemblies or tooling.

**Safety rule: bench and anatomical models only. No prototype goes in a human ear until ENT review, safety design freeze and testing are complete.**

## Prototype stages

### Stage A — Streaming bench rig (no enclosure)

Goal: Prove ESP32-S3 + camera can stream low-latency, correctly oriented video to a phone.

- ESP32-S3 camera dev board (OV2640) powered by USB
- Firmware: Wi-Fi access point, MJPEG/H.264 stream, LED PWM control
- Phone viewer: simple web page or app prototype showing live view
- Measure: frame rate, resolution, end-to-end latency, disconnect behaviour
- Test left/right orientation handling with IMU or manual rotate

Success criteria:
- Stable stream for 30+ minutes
- Latency low enough for controlled hand movement (define target after measurement; aim under 200ms)
- Image orientation correct and stable

### Stage B — Tip and flange mock-ups (no electronics in ear)

Goal: Prove the 8mm depth-stop concept seats and works on models.

- 3D-printed handle + flange in 12mm / 13mm / 14mm sizes
- Silicone scoop samples in 2-3 hardness grades (cast or bought tips)
- Anatomical ear models with wax simulant in outer canal
- Test: flange seating, scoop reach, outward scooping, wax capture, tip retention
- Pull-test tip retention force; repeat after cleaning cycles

Success criteria:
- Flange cannot enter model canal; insertion limited to 8mm
- Scoop removes simulant from outer canal without pushing it deeper
- Tip does not detach under use forces

### Stage C — Integrated look-like/works-like prototype

Goal: One pen-style unit combining Stage A electronics and Stage B tip.

- Custom or semi-custom PCB with ESP32-S3 module, IMU, charging, USB-C
- Miniature camera sample from supplier (see `supplier-rfq.md`) or donor endoscope camera
- 3D-printed / vacuum-cast handle, silicone flange and scoop
- Battery 230-300mAh with protection; charge and runtime testing
- LED thermal testing at max brightness for full session
- App prototype: contraindication checks, live view, orientation, session timer, shut-offs

Success criteria:
- 60+ minutes runtime target, about 60 minutes charging
- Tip surface temperature within safe limits (define with standards review)
- Full session on ear model without disconnects or overheating

## Shopping list (Stage A + B)

Indicative India retail prices found 25 December 2026; verify before buying.

| Item | Indicative price | Notes |
| --- | ---: | --- |
| ESP32-S3 camera dev board (OV2640) | About Rs 2,729 | Robu listing; alternatives Rs 2,729-Rs 2,779 |
| Spare OV2640 module | Rs 239-Rs 289 | Bench camera experiments |
| ESP32-S3-WROOM-1 module | Rs 379-Rs 449 | For later custom PCB |
| IMU/gyroscope breakout | Budget Rs 300-Rs 800 | Orientation testing |
| 3.7V 250mAh Li-Po battery | About Rs 159 | With protection circuit |
| USB-C charging module | Budget Rs 150-Rs 400 | Stage C power |
| LEDs + resistors + wire + connectors | Budget Rs 300-Rs 600 | Tip illumination experiments |
| Anatomical ear model(s) | Budget Rs 1,000-Rs 3,000 | Model-only testing |
| Wax simulant materials | Budget Rs 300-Rs 800 | Repeatable scoop tests |
| 3D printing (handle/flange iterations) | Rs 500-Rs 5,000 | Depends on finish/iterations |
| Silicone casting kit / sample tips | Budget Rs 800-Rs 2,000 | Scoop hardness experiments |
| **Stage A+B total estimate** | **About Rs 6,000-Rs 15,000** | Excluding tools and labour |

Tools assumed or to arrange: soldering iron, multimeter, calipers, USB power meter, thermometer/IR camera access, pull-force gauge or luggage scale, laptop/phone for streaming tests.

## Test log to keep

For every test, record date, hardware version, firmware version, setup photo, measurements and pass/fail in `tests/`.

Priority measurements:
1. Streaming latency and frame rate at each resolution
2. LED/tip temperature over 5 / 10 / 20 minutes
3. Battery runtime and charge time
4. Tip retention pull force (new, after 10/50 cleaning cycles)
5. Flange seating success across ear models
6. Scoop simulant removal: amount removed vs pushed deeper

## Timeline estimate

- Week 1: Order parts; Stage A streaming rig and latency measurements
- Week 2: Stage B flange/scoop mock-ups and ear-model tests
- Week 3-4: Iterate tip/flange; start supplier camera samples; app prototype
- Week 5-6: Stage C integrated prototype if camera sample is suitable

Timeline depends on part delivery and supplier sample lead times.

## Decision gates

- If latency/orientation cannot be made usable on ESP32-S3, evaluate alternative SoC/camera interface before custom PCB.
- If flange seating fails across models, redesign stop geometry before tooling quotes.
- If scoop pushes simulant deeper, redesign scoop shape/hardness or reconsider mechanism.
- No human-ear testing without ENT review and safety sign-off.
