# Requirements

> Draft concept requirements. Confirm intended use, users, removal method and claims before design freeze.

## Intended use (draft)

Home-use, camera-guided device to help adults remove visible, reachable ear wax gently and easily, and relieve itching or discomfort associated with wax build-up.

Out of scope for this draft:

- Diagnosing or treating ear infection, eczema, fungal infection or other causes of itching
- Removing deeply impacted wax
- Use in children (to be confirmed)
- Use with a perforated eardrum, ear tubes, discharge, bleeding, pain, dizziness, sudden hearing loss, or recent ear surgery

## User needs

- Remove ear wax easily at home without pushing it deeper
- See inside the ear while cleaning, instead of working blind
- Relieve itching or blocked feeling associated with wax build-up
- Avoid pain and injury to the ear canal and eardrum
- Know when to stop and seek medical care
- Clean the device easily, or replace tips hygienically
- Use it comfortably with one hand and without help

## Product requirements (draft)

| ID | Requirement | Source | Verification |
| --- | --- | --- | --- |
| REQ-001 | The device shall limit insertion depth so the tip cannot reach the eardrum in normal use. | Safety | Bench and anatomical-model testing |
| REQ-002 | All ear-contact surfaces shall be soft or rounded, with no sharp edges. | Safety | Inspection and usability testing |
| REQ-003 | The device shall help remove visible, reachable wax without pushing it deeper. | User need | Bench and usability testing |
| REQ-004 | Ear-contact tips shall be cleanable or replaceable. | Hygiene | Inspection and cleaning validation |
| REQ-005 | Instructions shall state when not to use the device and when to seek medical care. | Safety | Label review and usability testing |
| REQ-006 | The device shall be usable one-handed by an adult without assistance. | User need | Usability testing |
| REQ-007 | The product shall not claim to diagnose or treat infection or other causes of itching. | Claims | Label and marketing review |

## Camera-guided requirements (draft)

| ID | Requirement | Source | Verification |
| --- | --- | --- | --- |
| REQ-008 | The device shall stream a live camera view to a phone app with latency low enough for safe guidance. | Camera-guided concept | Bench latency measurement and usability testing |
| REQ-009 | The app shall show the correct image orientation for left and right ears. | Safety | Usability testing |
| REQ-010 | LED illumination shall not heat the ear-contact tip beyond safe limits. | Safety | Thermal bench testing |
| REQ-011 | Ear images shall stream locally to the user's phone with no cloud upload by default. | Privacy | Software review and network testing |
| REQ-012 | The device shall shut off automatically on overheating or prolonged inactivity. | Safety | Firmware testing |
| REQ-013 | The scoop tip shall not detach during normal use or cleaning. | Safety | Pull-strength bench testing |

## Constraints to confirm

- Target users and age range
- Phone platforms (Android, iOS, or both)
- Battery life and charging method
- Target price and manufacturing cost
- Target markets and regulatory classification

## Open questions

- Who is the primary user: adults at home, caregivers, or clinics?
- Disposable tips or washable tips?
- What price range should the design target?
