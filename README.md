# medical-device-product

A camera-guided ear cleaner concept for easier, safer ear wax removal and relief from ear itching caused by wax build-up.

> Status: Early concept. Design, intended users and claims are to be confirmed.

## Problem

Ear wax build-up can cause itching, discomfort and a blocked feeling. People often use cotton buds or sharp household objects, which can push wax deeper, irritate the ear canal, or injure the ear.

## Concept

A home-use, camera-guided ear cleaner: a small camera and LED at the tip stream a live view to a phone app, while a soft, depth-limited scoop tip helps remove visible, reachable wax gently — without deep insertion into the ear canal.

Design principles:

- **See before you scoop** — live camera view on the phone for guidance
- **Shallow and depth-limited** — the tip should not be able to reach deep into the ear canal
- **Soft, rounded contact surfaces** — no sharp edges against the ear canal
- **Easy to clean or replace tips** — to reduce hygiene and infection risk
- **Clear stop guidance** — stop if there is pain, bleeding, discharge, dizziness, hearing loss, or suspected infection, and seek medical care
- **No disease-treatment claims** — itching can have causes other than wax, such as infection or skin conditions. This concept does not diagnose or treat those causes
- **Private by default** — ear images stream locally to the user's phone, with no cloud upload by default

TODO: Confirm target users, phone platforms, battery/charging, and price range. See [docs/architecture.md](docs/architecture.md) for the draft architecture.

## Repository structure

```text
.
├── docs/       Product, requirements, architecture, safety and testing notes
├── hardware/   Schematics, PCB, enclosure and component information
├── firmware/   Embedded firmware source and build notes
├── software/   Companion app, backend and other software
└── tests/      Test plans, test cases and verification records
```

## Safety

This project is under development and is not a certified medical device. Do not use prototypes for diagnosis, treatment or patient care. Ear pain, discharge, bleeding, sudden hearing loss, dizziness, a perforated eardrum, ear tubes, or recent ear surgery need assessment by a qualified clinician or ENT specialist.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).
