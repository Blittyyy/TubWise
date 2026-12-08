---
title: "Balboa OHH and OHS Error Codes: What They Mean"
seoTitle: "Balboa OHH and OHS Error Codes: Overheat Meaning"
description: "Balboa OHH means heater over-temperature; OHS means spa water over-temperature on documented legacy panels. Compare M029/M030 and cooling safety steps."
summary: "On documented legacy Balboa systems, OHH means a sensor detected about 118°F at the heater and spa functions are disabled. OHS means spa water about 110°F was detected and functions are disabled. Newer Spa Touch wording uses M030 for heater over-temperature and M029 for spa-water over-temperature. These are protective fault thresholds, not acceptable bathing temperatures."
slug: "balboa-ohh-ohs-error-codes"
publishedDate: 2026-12-08
updatedDate: 2026-12-08
category: "error-codes"
subcategory: "balboa-ohh-ohs"
brand: "balboa"
model: "Legacy Balboa panels that display OHH / OHS (ML553 diagnostic family); Spa Touch / TP-series overheat messages (M029 / M030 where listed)"
errorCode: "ohh-ohs"
tags:
  - balboa ohh
  - balboa ohs
  - balboa oh code
  - balboa M029
  - balboa M030
  - balboa heater too hot
  - balboa overheat error
author: "TubWise Editorial Team"
featuredImage: "/images/articles/balboa-ohh-ohs.webp"
featuredImageAlt: "Covered residential hot tub outdoors with steam rising near a partially open cover"
draft: false
noindex: false
featured: false
affiliateDisclosure: false
safetyLevel: "electrical"
relatedArticles:
  - balboa-hfl-lf-error-codes
  - balboa-hot-tub-dr-dry-error-code
  - why-is-my-hot-tub-getting-too-hot
  - why-does-my-hot-tub-keep-turning-off
  - can-a-dirty-filter-stop-a-hot-tub-from-heating
sources:
  - title: "ML553 User Guide"
    url: "https://www.balboawater.com/wp-content/uploads/2025/02/ML553-User-Guide.pdf"
    publisher: "Balboa Water Group"
    accessed: "2026-12-08"
    note: "Official ML553 diagnostic messages. Cited for overheat at about 118°F (47.8°C) at the heater with spa shut down; overheat when spa water is about 110°F (43.3°C) with spa shut down; do-not-enter guidance; remove cover and allow water to cool; heater-path reset by pushing any button after cooling on the heater overheat path; automatic reset near 107°F on the spa-water overheat path in that guide; dealer/service if the spa does not reset."
  - title: "View Messages (Spa Touch 3)"
    url: "https://www.balboawater.com/user-guides/spa-touch-3/view-messages/"
    publisher: "Balboa Water Group"
    accessed: "2026-12-08"
    note: "Official Spa Touch 3 messages. Cited for The water is too hot (M029): spa water temp of 110°F or more; functions disabled; auto reset below 108°F; check extended pump operation or high ambient temp. The water is too hot (M030): sensor detected 118°F in the heater; spa shut down; reset message when water is below 108°F; flow-related checks also listed."
  - title: "View Messages (TP7 Series)"
    url: "https://www.balboawater.com/user-guides/tp7-series/view-messages/"
    publisher: "Balboa Water Group"
    accessed: "2026-12-08"
    note: "Official TP7 messages. Cited for spa-water overheat near 110°F with auto reset below 108°F, and heater over-temperature near 118°F requiring a message reset after water cools below about 108°F."
  - title: "What You Can Do to Stay Healthy in Hot Tubs"
    url: "https://www.cdc.gov/healthy-swimming/safety/what-you-can-do-to-stay-healthy-in-hot-tubs.html"
    publisher: "Centers for Disease Control and Prevention"
    accessed: "2026-12-08"
    note: "CDC healthy-swimming guidance used for the 104°F / 40°C maximum bathing-temperature context. Protective controller fault thresholds such as 110°F and 118°F are not bathing recommendations."
faq: []
---

## Direct answer

On documented **legacy Balboa** systems covered by the ML553 diagnostic table:

- **OHH** means a sensor detected about **118°F (47.8°C) at the heater**, and the spa has shut down (Balboa ML553 User Guide).
- **OHS** means a sensor detected that **spa water is about 110°F (43.3°C)**, and the spa has shut down (Balboa ML553 User Guide).

On documented **newer** Spa Touch systems:

- **M029 — The water is too hot:** spa water about **110°F** or more; spa functions disabled; system auto-resets below about **108°F** (Balboa Spa Touch 3).
- **M030 — The water is too hot:** a sensor detected about **118°F in the heater**; spa shut down; reset the message after water is below about **108°F** (Balboa Spa Touch 3).

These numbers are **protective fault thresholds**, not acceptable soaking temperatures. Public health guidance treats **104°F / 40°C** as a maximum bathing temperature context, not a target for everyone (CDC).

## Safety guidance

**Do not enter the spa during an overheating warning.**

- Follow only the manufacturer’s cooling and shutdown steps for your panel.
- If the guide says to open the cover so water can cool, supervise the spa and keep children, pets, and unauthorized users away.
- Independently verify actual water temperature with a reliable thermometer before anyone returns to use.
- **104°F / 40°C** is a maximum bathing context, not a recommended temperature for every person (CDC).
- A cleared panel warning does **not** by itself prove the water is safe to enter.
- Persistent or recurring overheating needs professional assessment.
- Do not defeat high-limit controls, repeatedly reset faults, open electrical compartments, or force the spa back into service while water remains hot.

Related owner guide: [Why Is My Hot Tub Getting Too Hot?](/troubleshooting/why-is-my-hot-tub-getting-too-hot).

## Comparison of documented overheat messages

| Displayed / listed code | Documented meaning | Heating / spa behavior | Controller family in these sources | Recovery behavior (scoped) |
| --- | --- | --- | --- | --- |
| **OHH** (legacy) | About **118°F at the heater** (ML553) | Spa shut down; some systems may sound an alarm (ML553) | Legacy ML553 diagnostic family | Cool the water; ML553 describes reset by pushing any button after the heater has cooled, or power off and call service if it will not reset |
| **OHS** (legacy) | About **110°F spa water** (ML553) | Spa shut down (ML553) | Legacy ML553 diagnostic family | Cool the water; ML553 describes automatic reset near about **107°F**; call service if it will not reset |
| **M029** / spa-water “too hot” | Spa water about **110°F** or more (Spa Touch 3) | Functions disabled (Spa Touch 3) | Spa Touch 3 / matching TP7 spa-water overheat wording | Auto reset below about **108°F** (Spa Touch 3 / TP7) |
| **M030** / heater “too hot” | About **118°F in the heater** (Spa Touch 3) | Spa shut down (Spa Touch 3) | Spa Touch 3 / matching TP7 heater over-temp wording | Reset the message after water is below about **108°F** (Spa Touch 3 / TP7) |

Do not assume every Balboa pack uses the same glyph set, exact Celsius rounding, or reset button path. Confirm the wording in **your** spa brand’s manual and panel guide.

## Why the heater can overheat when the shell does not feel extreme

Heater-local overheating watches temperature **at the heater**, not only the average feel of the spa shell. Restricted flow can let water in the heater path climb faster than the bulk spa water. Spa Touch lists flow-related checks alongside the heater over-temperature message, and for spa-water overheat it specifically mentions extended pump operation or high ambient temperature (Balboa Spa Touch 3). Related flow guides: [Balboa HFL and LF Error Codes](/error-codes/balboa/hfl-lf), [Balboa dr / dry Error Codes](/error-codes/balboa/dr-dry), and [Can a Dirty Filter Stop a Hot Tub From Heating?](/troubleshooting/can-a-dirty-filter-stop-a-hot-tub-from-heating).

## Overheating vs sensor fault vs unverified display reading

| Situation | More consistent with | Owner-safe response |
| --- | --- | --- |
| Panel shows a documented overheat message and water feels unusually hot | Protective over-temperature shutdown | Do not enter; cool per the manual; verify temperature independently |
| Message appears with recent continuous pump use or hot weather | Conditions Spa Touch lists for spa-water overheat | Reduce unnecessary continuous pump runtime after the spa is safe; follow the manual |
| Message clears, then returns quickly | Recurring overheat or unresolved flow/heat issue | Stop repeated resets; call service |
| Display looks wrong but an independent thermometer disagrees | Unverified or faulty reading possibility | Treat do-not-enter guidance as controlling until a technician evaluates the system |
| Sensor-fault wording appears instead of overheat wording | Sensor path problem on that controller | Follow the sensor-fault service instruction in your guide; do not invent a DIY sensor test |

An overheat code is not interchangeable with a sensor-fault code. Record the exact text before contacting service.

## What to record for a technician

- Exact panel text and any M0xx number shown
- Approximate time the warning appeared
- Whether pumps had been running a long time
- Outdoor temperature / whether the spa was in strong sun
- Cover open or closed when the warning appeared
- Filter condition and last cleaning
- Independent thermometer reading of the spa water after cool-down begins
- Whether the warning returned after a single manufacturer-allowed reset

## Alternate OH / HH glyphs

Some Balboa service materials group related heater and spa over-temperature messages with alternate labels such as **OH**, **HH**, or longer heater-limit wording. Only include those labels for your spa if **your** owner documentation uses them with the same meaning. Do not assume every “OH” on every brand equals Balboa OHS.

For complete spa shutdown patterns that are not Balboa-specific, see [Why Does My Hot Tub Keep Turning Off?](/troubleshooting/why-does-my-hot-tub-keep-turning-off). More Balboa guides: [Balboa error codes](/error-codes/balboa).
