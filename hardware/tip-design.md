# Depth-limited tip concept

Date: 25 December 2026
Status: Concept design for issue #4. Dimensions are design targets to validate with ENT input and anatomical-model testing. This is not a safety claim.

## Design intent

The premium differentiator is safety by design: the tip physically cannot be inserted deep into the ear canal, the contact surfaces are soft and rounded, and the scoop cannot detach inside the ear.

## Anatomical basis

- Adult ear canal length is about 25mm, average diameter about 7-8mm, oval cross-section, S-shaped. Source: https://usaarl.health.mil/assets/docs/hmds/Section-15-Chapter-8-Ear-Anatomy.pdf
- CT measurements: canal entry about 7.75mm vertical x 6.1mm horizontal; narrowest point (isthmus) about 6.8mm x 5.2mm. Source: https://www.thieme-connect.com/products/ejournals/html/10.1055/s-0042-1758213?id=&lang=de
- MSD Manual guidance for cerumen removal: tympanic membrane is 1.5-2cm deep in most adults; avoid instrumenting the ear more than 8mm deep to prevent damage to the membrane. Cerumen-producing glands are in the lateral (outer) canal only; deeper cerumen has typically been pushed there. Source: https://www.msdmanuals.com/professional/ear-nose-and-throat-disorders/how-to-do-ear-procedures/how-to-remove-cerumen-manually-and-with-irrigation

Design conclusion: limit insertion to the outer canal where wax is produced. Target maximum insertion depth: **8mm** from the canal entrance, enforced by a physical stop — not by user judgement or app warnings alone.

## Concept

```
                 depth-stop flange (soft, 12-14mm dia)
                          |
   handle ================|==== camera/LED head == soft scoop
                          |<------ max 8mm ------>|
                          canal entrance          tip end
```

Components:
1. **Depth-stop flange** — soft silicone disc/ring, 12-14mm diameter, larger than the canal opening (about 9 x 6.5mm), so it rests against the concha and cannot enter the canal. Slightly domed, no sharp edge.
2. **Camera/LED head** — 3.1-3.5mm lens with 6 LEDs, recessed behind a smooth rounded window so no hard edge contacts skin. Head diameter target under 4.5mm including housing.
3. **Soft scoop** — replaceable silicone scoop projecting past the camera head, total insertion length (flange face to scoop end) maximum 8mm. Shallow cup/loop shape, fully rounded edges, no metal, no sharp scraping edge.
4. **Retention lock** — scoop locks onto the head with a positive mechanical fit (bayonet or snap with audible/tactile click). It must not detach under normal use forces; removal requires a deliberate twist/pull outside the ear.
5. **Handle** — pen-style, textured grip, length chosen so fingers rest outside the ear and fine movements are controlled; power button positioned to avoid accidental press during use.

## Design targets to validate

| Parameter | Target | Validation |
| --- | --- | --- |
| Max insertion depth | 8mm from flange face | Anatomical ear models, ENT review |
| Flange diameter | 12-14mm, soft silicone | Fit testing across ear sizes; cannot enter canal |
| Head diameter | < 4.5mm | Canal entry/isthmus dimensions above |
| Scoop material | Medical/food-grade silicone, soft (Shore A to select) | Material certs, skin-contact review |
| Scoop edge radius | Fully rounded, no sharp edge | Microscope inspection, model testing |
| Tip retention force | Must exceed use forces with margin; define pull-test value | Bench pull testing, ageing/cleaning cycles |
| LED/tip surface temperature | Within safe skin-contact limits; auto shut-off on overheat | Thermal bench testing |
| Camera focal range | Clear view of scoop and wax at working distance | Bench + model testing |

## Failure modes addressed

- **Inserted too deep** -> physical flange stop at 8mm.
- **Tip detaches in ear** -> positive lock, retention pull testing, app check prompt before use.
- **Scratching canal skin** -> soft silicone, rounded edges, recessed camera window.
- **Pushing wax deeper** -> shallow scoop used only on visible wax; app guidance to scoop outward, stop if wax is deep/hard.
- **Heat from LEDs** -> power limits, temperature sensing/shut-off, thermal testing.
- **Infection from reused tips** -> replaceable tips, cleaning/replacement guidance, hygiene validation.
- **Wrong user/condition** -> app contraindication checks (pain, discharge, bleeding, perforation, tubes, recent surgery, dizziness, sudden hearing loss) before streaming starts.

## Open questions for ENT review

1. Is 8mm maximum insertion the right limit for adults at home?
2. Flange size/shape: will it seat reliably on the concha across ear shapes?
3. Scoop shape and silicone hardness: effective on soft wax without scraping?
4. Should there be two tip sizes, or one size only?
5. Any additional contraindications or stop conditions?

## Prototype plan

1. 3D-print handle + flange in several sizes; test seating on anatomical ear models.
2. Mould silicone scoop samples in 2-3 hardness grades; test on wax simulant in models.
3. Bench-test tip retention pull force before/after cleaning cycles.
4. Thermal test LEDs at maximum brightness for full session length.
5. Usability test: can users keep the flange seated and scoop outward without pushing in?
