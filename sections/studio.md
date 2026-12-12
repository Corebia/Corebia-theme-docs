---
title: Address and hours
layout: default
parent: Sections
nav_order: 57
permalink: /sections/studio/
---

# Address and hours

**Address and hours** presents your studio or shop: a heading, a line and the address beside a tall photo, with a live line that says whether it is open now.

| | |
|---|---|
| **Where you can add it** | Any page |
| **Made for** | Pliego. It works in every style. |
| **Ships in** | The Pliego About page |

## What it shows

- The **Heading**, the **Line** and the **Address**.
- **Open now.** Under the address, a line worked out in the visitor's browser from your **Hours** blocks and **Time zone**: **Open now, until** and the closing time, or when it next opens: **Opens today at**, **Opens tomorrow at**, or **Opens** with the day name, followed by the time.
- The **Image**. Without one, a placeholder image.

The **Open now** line needs **Open now** on, a valid **Time zone** and at least one **Hours** block. Without any of them, or without JavaScript, the line is left out. The hours themselves are not listed on the page.

With nothing set, the section shows nothing.

## Settings

- **Heading.** Default: `The studio`.
- **Line.** Default: `A line or two on the place and what happens there.`
- **Address.** Default: `Street and number, postcode and city`.
- **Image.**
- **Open now.** Needs a time zone and Hours blocks. Default: on.
- **Time zone.** IANA name, e.g. Europe/Rome.
- **Color scheme.** Default: **Scheme 1**.

## Blocks

### Hours

Up to 7 per section. One block per run of days with the same hours. New sections start with two: Monday to Friday, 10 h to 18 h, and Saturday, 11 h to 15 h.

- **From.** The first day. **Monday** to **Sunday**. Default: **Monday**.
- **To.** The last day. Default: **Friday**.
- **Opens.** 0 to 24 h, in steps of 0.5 h. Default: 10 h.
- **Closes.** 0 to 24 h, in steps of 0.5 h. Default: 18 h.

A block whose closing time is not after its opening time is ignored.
