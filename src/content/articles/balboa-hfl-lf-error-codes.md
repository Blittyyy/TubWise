---
title: "Balboa HFL and LF Error Codes: What They Mean"
seoTitle: "Balboa HFL and LF Error Codes: Low Flow Meaning"
description: "Balboa HFL signals a possible heater low-flow condition; LF means persistent low flow that disables heating. Compare M016/M017 and safe next checks."
summary: "On documented legacy Balboa panels, HFL means a substantial temperature-sensor difference that may indicate a heater flow problem. LF means that low-flow condition has recurred enough times within 24 hours that heating is disabled until the issue is corrected and the message is cleared. Newer Spa Touch wording uses M016 (water flow is low) and M017 (water flow has failed). These are related flow-protection families, not identical detection logic across every controller."
slug: "balboa-hfl-lf-error-codes"
publishedDate: 2026-12-08
updatedDate: 2026-12-08
category: "error-codes"
subcategory: "balboa-hfl-lf"
brand: "balboa"
model: "Legacy Balboa panels that display HFL / LF (ML553 diagnostic family); Spa Touch / TP-series descriptive flow messages (M016 / M017 where listed)"
errorCode: "hfl-lf"
tags:
  - balboa hfl
  - balboa lf
  - balboa low flow
  - balboa M016
  - balboa M017
  - hot tub water flow has failed
author: "TubWise Editorial Team"
featuredImage: "/images/articles/balboa-hfl-lf.webp"
featuredImageAlt: "Residential hot tub with clear circulating water on a wooden deck"
draft: false
noindex: false
featured: false
affiliateDisclosure: false
safetyLevel: "electrical"
relatedArticles:
  - balboa-hot-tub-pr-code
  - balboa-hot-tub-dr-dry-error-code
  - can-a-dirty-filter-stop-a-hot-tub-from-heating
  - how-to-tell-if-a-hot-tub-has-an-air-lock
  - hot-tub-not-heating-after-a-refill
  - hot-tub-has-power-but-no-heat
  - why-are-my-hot-tub-jets-weak
sources:
  - title: "ML553 User Guide"
    url: "https://www.balboawater.com/wp-content/uploads/2025/02/ML553-User-Guide.pdf"
    publisher: "Balboa Water Group"
    accessed: "2026-12-08"
    note: "Official ML553 / related ML-series user guide diagnostic-message table. Cited for substantial temperature-sensor difference that may indicate a flow problem; persistent low-flow message on the fifth occurrence within 24 hours with heater shut down while other spa functions continue; owner actions to check water level and pump priming, then reset; dealer/service if the problem persists. Seven-segment glyphs on the printed table may not survive text extraction; meanings verified from the guide's diagnostic wording."
  - title: "View Messages (Spa Touch 3)"
    url: "https://www.balboawater.com/user-guides/spa-touch-3/view-messages/"
    publisher: "Balboa Water Group"
    accessed: "2026-12-08"
    note: "Official Spa Touch 3 messages. Cited for The water flow is low (M016): not enough flow through the heater to carry heat away; heater start-up begins again after about 1 minute. The water flow has failed (M017): not enough flow and the heater has been disabled; reset after resolving. Flow-related checks: low water level, suction restrictions, closed valves, trapped air, too many closed jets, pump prime."
  - title: "View Messages (TP7 Series)"
    url: "https://www.balboawater.com/user-guides/tp7-series/view-messages/"
    publisher: "Balboa Water Group"
    accessed: "2026-12-08"
    note: "Official TP7 messages. Cited for The water flow is low (retry heater in about 1 minute) and The water flow has failed (heater disabled until the message is cleared after the problem is resolved)."
faq: []
---

## Direct answer

On documented **legacy Balboa** panels covered by the ML553 diagnostic table, **HFL** means the control detected a **substantial difference between temperature sensors** that **may indicate a flow problem**. **LF** means a **persistent low-flow** condition—documented in that guide as appearing on the **fifth occurrence** of the related low-flow message **within 24 hours**—and the **heater is shut down** while other spa functions can continue (Balboa ML553 User Guide).

On documented **newer** Spa Touch systems, related owner wording is:

- **The water flow is low (M016):** not enough flow through the heater to carry heat away; heater start-up begins again after about **1 minute** (Balboa Spa Touch 3).
- **The water flow has failed (M017):** not enough flow through the heater, and the **heater has been disabled** until the condition is resolved and the message is reset (Balboa Spa Touch 3).

TP7 uses the same descriptive pair without publishing the M0xx labels on that page (Balboa TP7). Treat HFL/LF and M016/M017 as **related flow-protection families**, not as proof that every controller uses identical detection logic or the same recurrence count.

## Safety note

Do not repeatedly force resets if the message returns. Do not run the spa without a filter when your manufacturer requires one. Do not dry-run pumps, open electrical enclosures, test sensors, disassemble the heater, or bypass flow or temperature protection. Persistent or recurring flow warnings need a qualified spa technician.

## Comparison of documented flow messages

| Displayed / listed code | Documented meaning (scoped source) | Heating behavior | Controller family in these sources | Appropriate next action |
| --- | --- | --- | --- | --- |
| **HFL** (legacy glyph family) | Substantial difference between temperature sensors; may indicate a flow problem (ML553) | Temporary flow-warning path; heater start-up can retry after the condition clears on systems that follow that table | Legacy ML-series panels covered by the ML553 diagnostic table | Check water level and priming per the guide; follow only the reset steps printed for your panel |
| **LF** (legacy glyph family) | Persistent low flow; ML553 documents display on the **fifth** related occurrence within **24 hours** | Heater shut down; other spa functions may continue (ML553) | Same ML553 diagnostic family | Correct flow conditions, then clear/reset only as your guide allows; call service if it returns |
| **M016** / “The water flow is low” | Not enough heater flow to carry heat away (Spa Touch 3) | Heater start-up begins again after about **1 minute** (Spa Touch 3) | Spa Touch 3 (and matching TP7 descriptive wording) | Run the documented flow-related checks; watch whether the warning clears |
| **M017** / “The water flow has failed” | Not enough heater flow; heater disabled (Spa Touch 3) | Heating stays off until the problem is resolved and the message is reset (Spa Touch 3 / TP7) | Spa Touch 3 / TP7 | Fix owner-accessible flow issues, clear once per the panel guide, stop if it recurs |

Exact retry timing and recurrence thresholds above apply only to the cited controller documentation. Do not transplant the ML553 fifth-occurrence / 24-hour rule onto Spa Touch wording, or the Spa Touch one-minute retry onto every legacy panel.

## Why jets can still feel strong during a heater flow warning

Massage jets and heater flow are not always the same water path. A spa can push water through jet plumbing while flow through the **heater** remains inadequate for safe heating. Balboa’s owner-facing flow checks focus on heater-path conditions: low water level, suction restrictions, closed valves, trapped air, too many closed jets, and pump priming (Balboa Spa Touch 3). Related guides: [Why Are My Hot Tub Jets Weak?](/troubleshooting/why-are-my-hot-tub-jets-weak), [Can a Dirty Filter Stop a Hot Tub From Heating?](/troubleshooting/can-a-dirty-filter-stop-a-hot-tub-from-heating), and [Hot Tub Has Power but No Heat](/troubleshooting/hot-tub-has-power-but-no-heat).

## Manufacturer-documented contributing conditions

Balboa’s Spa Touch flow-related checks list:

- Low water level
- Suction flow restrictions (including a dirty or clogged filter)
- Closed valves
- Trapped air after filling or servicing
- Too many closed jets (on systems where that applies)
- Inadequate pump priming

Keep owner work limited to safe, accessible observations and manufacturer-approved maintenance such as confirming the waterline, cleaning or replacing the filter per the spa brand’s instructions, and completing Priming Mode as documented. After a refill, see [Hot Tub Not Heating After a Refill](/troubleshooting/hot-tub-not-heating-after-a-refill) and [How to Tell if a Hot Tub Has an Air Lock](/troubleshooting/how-to-tell-if-a-hot-tub-has-an-air-lock).

## How HFL / LF differ from Pr and dr / dry

| Message family | Core question it answers |
| --- | --- |
| [**Pr** / Priming Mode](/error-codes/balboa/pr) | Is the spa in the post-power-up priming session with heating intentionally off? |
| [**dr** / dry heater messages](/error-codes/balboa/dr-dry) | Did the control fail to see enough water in the heater to start or continue heating? |
| **HFL / LF** and **M016 / M017** | Is heater flow inadequate, or has inadequate flow persisted enough to disable heating? |

A priming message is a start-up state. Dry-heater messages emphasize inadequate water in the heater for start-up. HFL/LF and M016/M017 emphasize low flow through the heater during heating protection. Overlap in owner checks is normal; the displayed message still owns a different protective question.

## What these codes do not prove

A flow warning does **not**, by itself, prove a failed flow sensor, failed heater element, or failed pump. It means the control interrupted or limited heating because documented flow/temperature-difference conditions were not acceptable. Deeper component diagnosis belongs to qualified service using manufacturer procedures.

More Balboa guides: [Balboa error codes](/error-codes/balboa).
