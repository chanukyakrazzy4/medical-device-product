# Project summary

Last updated: 25 December 2026
Repository: https://github.com/chanukyakrazzy4/medical-device-product

## One-line summary

A premium, safer camera-guided ear cleaner for adults at home in India, priced above Rs 2,999, designed around a physical 8mm depth limit, soft replaceable tips, app safety guidance and honest claims.

## Problem

Ear itching and wax build-up are common and annoying. Cotton buds can push wax deeper and damage the canal. Generic camera ear cleaners in India sell around Rs 899-Rs 1,424, but clinical guidance warns against inserting objects into the ear canal and good-quality evidence for home camera cleaners is lacking. There is room for a premium product only if safety, quality and trust are demonstrably better.

## Product concept

- Camera + 6 LEDs at the tip, live view on phone app
- Soft replaceable silicone scoop with positive retention lock
- **Physical depth-stop flange limiting insertion to maximum 8mm**
- Gyroscope for correct image orientation, low-latency local streaming
- Rechargeable handle, USB-C charging, 230-300mAh battery target
- Local-only streaming by default; no cloud upload of ear images
- App contraindication checks and stop guidance before use
- For visible, reachable wax in the outer canal only. Not for infection, deep/impacted wax, children (unless later validated), perforated eardrum, tubes, discharge, bleeding, pain, dizziness, sudden hearing loss or recent ear surgery.

## Decisions made

| Decision | Choice | Date |
| --- | --- | --- |
| Product | Ear itching / easy wax removal device | 25 Dec 2026 |
| Mechanism | Camera-guided ear cleaner | 25 Dec 2026 |
| Positioning | Premium, safer, above Rs 2,999 | 25 Dec 2026 |
| Depth limit | Maximum 8mm insertion via flange | 25 Dec 2026 |
| Repository | Public GitHub repo with roadmap and 8 issues | 25 Dec 2026 |

Still to decide: exact price, primary buyer (self-use vs caregiver), disposable vs washable tips, warranty, launch platforms/channel, CDSCO classification.

## Key evidence so far

- Generics in India around Rs 899-Rs 1,424; imported Bebird models from about Rs 3,195 upward in some listings.
- Bebird reference spec: 3.1-3.5mm lens, 1080P, Wi-Fi about 20fps, gyroscope, 180-300mAh battery, USB-C.
- Adult ear canal about 25mm long, 7-8mm diameter; MSD Manual advises avoiding instrumenting more than 8mm deep; wax glands are in the outer canal only.
- India: medical devices regulated under Drugs and Cosmetics Act / Medical Devices Rules, CDSCO is regulator, classes A-D. Exact classification for this product needs a regulatory opinion; do not assume it can be sold as a simple gadget with medical claims.

## Economics (draft estimates, not quotes)

- Production BOM + assembly at about 1,000 units: **Rs 1,420-Rs 2,860/unit**, excluding tooling, certification, app, freight, warranty, channel fees and taxes.
- Miniature camera assembly is the biggest cost unknown.
- At Rs 3,999 selling price, BOM needs to land near Rs 1,600-Rs 2,000. If BOM lands high, price likely needs to be closer to Rs 4,999+ with safety proof.
- Injection mould tooling in India estimated Rs 1-3 lakh (soft tool) to Rs 4-12 lakh (steel production tool).
- Bench prototype Stage A+B estimate: Rs 6,000-Rs 15,000 excluding tools/labour.

## Documents

- `ROADMAP.md` — 4 phases, 8 GitHub issues
- `docs/phase-1-research.md` — market, safety and regulatory research
- `docs/product-positioning.md` — premium positioning and price validation
- `docs/requirements.md` — draft requirements REQ-001 to REQ-013
- `docs/architecture.md` — draft system architecture
- `docs/risk-and-safety.md` — risks RISK-001 to RISK-008
- `docs/user-validation.md` — interview plan and price questions
- `docs/regulatory-notes.md` — CDSCO notes
- `hardware/bom-draft.md` — component research and draft BOM
- `hardware/supplier-rfq.md` — supplier quote request list and template
- `hardware/tip-design.md` — depth-limited tip concept
- `hardware/prototype-plan.md` — bench prototype stages, shopping list, tests

## GitHub issues

1. Phase 1: Define target user, intended use and price range
2. Phase 1: Research existing camera ear cleaners, safety guidance and regulations
3. Phase 2: Select camera, LED, processor and battery; draft BOM and cost
4. Phase 2: Design depth-limited soft scoop tip and handle prototype
5. Phase 3: Firmware for low-latency live streaming and safety shut-offs
6. Phase 3: Phone app with live view, orientation and privacy by default
7. Phase 4: Safety, bench and usability testing
8. Phase 4: Regulatory pathway, labelling and claims review

## Risks

- Safety: canal/eardrum injury, infection, wax pushed deeper, tip detachment, LED heat.
- Evidence: no good-quality studies yet for home camera cleaners; ENT review essential.
- Regulatory: CDSCO classification and claims could change cost/timeline.
- Commercial: generics near Rs 999; premium price must be earned with proof.
- Cost: camera assembly, tooling and certification could break unit economics.
- Privacy: ear images are health data; local-only by default.

**Safety rule: bench and anatomical models only. No prototype in a human ear until ENT review, safety design freeze and testing are complete.**

## Next steps

1. Find and contact suppliers using `hardware/supplier-rfq.md`, starting with miniature camera assembly.
2. Run 12-15 user interviews and 2-3 ENT interviews using `docs/user-validation.md`.
3. Buy Stage A+B prototype parts and start streaming/tip mock-up tests.
4. Get CDSCO classification opinion.
5. Decide exact price band from BOM quotes + willingness-to-pay evidence.
