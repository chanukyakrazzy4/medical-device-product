# Architecture

> Draft architecture for a camera-guided ear cleaner concept. Components and specifications are to be confirmed through prototyping and safety review.

## System overview

```text
Ear tip with camera + LED  ->  Handle (battery, processor, Wi-Fi)  ->  Phone app (live view)
                                      |
                                      +->  Replaceable soft scoop tips
```

The user views the ear canal on a phone while gently removing visible, reachable wax with a soft scoop tip. The camera is for guidance only; it does not diagnose ear conditions.

## Hardware (draft)

- **Ear tip:** miniature camera and LED illumination at the tip, with a soft, rounded, replaceable scoop
- **Depth stop:** a physical stop that limits how far the tip can enter the ear canal
- **Handle:** rechargeable battery, processor, Wi-Fi radio, power button and status indicator
- **Charging:** USB-C (to be confirmed)
- **Materials:** ear-contact parts to be selected for skin contact, cleanability and replaceability

Specifications to confirm: camera resolution, field of view, focal distance, LED brightness and heat, tip diameter, depth-stop position, battery life, and water resistance.

## Firmware (draft)

- Capture and stream live video to the phone app with low latency
- Control LED brightness and limit tip temperature
- Battery monitoring, charging safety and low-battery indication
- Automatic shut-off after inactivity or overheating
- Secure pairing with the phone app

## Software (draft)

- Phone app showing the live camera view with correct orientation for left and right ears
- On-screen safety guidance before and during use
- Optional photo capture, stored only with user consent
- No diagnosis, disease detection or treatment claims

## Data and privacy

Ear images are health-related personal data. Draft principles:

- Stream locally to the user's phone; no cloud upload by default
- Save photos only when the user explicitly chooses to
- No account required for basic use (to be confirmed)
- Clear deletion of saved images

## Key design risks to resolve

- Video latency or wrong image orientation could cause the user to move the tip incorrectly
- LED heat at the tip
- Tip retention so no part can detach in the ear
- Cleaning or replacing tips to prevent infection
- Users inserting the device despite pain, infection or other contraindications

See [risk-and-safety.md](risk-and-safety.md).

## Design decisions

| Date | Decision | Reason |
| --- | --- | --- |
| 2026-12-25 | Camera-guided ear cleaner | User selected this direction for easy wax removal and itching relief |
