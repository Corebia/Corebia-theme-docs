---
title: Making steps
layout: default
parent: Sections
nav_order: 42
permalink: /sections/making-steps/
---

# Making steps

**Making steps** tells how a piece is made in up to four steps, each with a photo, a title and one line.

| | |
|---|---|
| **Where you can add it** | Any page |
| **Made for** | Every style. Each style draws it differently. |
| **Ships in** | The About page of every style |

## What it shows

### Line layout

The heading over the steps, side by side. Each step shows its photo, its numeral (i, ii, iii, iv), its title and its line.

- **{{ site.base_style }} style.** A dashed line joins the steps, already drawn. The line takes the ink of the last step's chapter, and with **Theme settings > Motion > Image reveal** set to **Two inks to color** each step's photo prints in the colors of the chapter in the same place of your Chapters menu (step 1 takes the first chapter, and so on). A step with no photo shows a placeholder image.
- **Pliego style.** The dashed line joins the steps and draws in once when a quarter of the steps is on screen. A step with no photo shows no photo.
- **Estampa style.** Photo cards side by side, each step's number outlined in the accent color before its title. No line. A step with no photo shows a placeholder image.

The photos reveal as they come on screen, following **Theme settings > Motion > Image reveal**. With reduced motion, with **Theme settings > Motion > Motion** set to **Off**, or without JavaScript, the line shows already drawn.

### Stepper layout

The heading and the **Line** over a numbered list of steps (01, 02…), each with its title and **Where**, beside one photo frame. The current step shows its line, its photo and its **Photo note**. Visitors pick a step to show it.

With motion on, the steps also advance on their own every 6 seconds while the section is on screen, with a line filling under the current step. They pause under the pointer and stop once a visitor picks a step or moves the keyboard focus into the list. Without JavaScript, every step's line shows, with the first photo.

A step with no title is left out. With no heading and no steps, the section shows nothing.

## Settings

- **Heading.** Default: `How a piece is made`.
- **Layout.** **Line** or **Stepper**. Default: **Line**.
- **Line.** Shown in the **Stepper** layout only.
- **Color scheme.** Default: **Scheme 1**.

## Blocks

### Step

Up to 4 per section. New sections start with four steps: `Material`, `Shape`, `Finish` and `Care`.

- **Heading.** The step's title. A step without one is left out. Default: `A step`.
- **Line.**
- **Image.**
- **Where.** Where the step happens. **Stepper** layout only.
- **Photo note.** A note shown with the photo. **Stepper** layout only.

## What it needs

In the {{ site.base_style }} style, the photo colors come from the chapters in **Theme settings > Chapters > Chapters menu** (`custom.chapter_ground` and `custom.chapter_ink` on each collection).
