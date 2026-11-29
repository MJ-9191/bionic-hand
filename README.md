# Bionic Hand — Engineering Project Documentation

A servo-actuated prosthetic hand prototype controlled by an **Arduino Uno** microcontroller.
This repository hosts the project's documentation website.

🌐 **Live website:** https://mj-9191.github.io/bionic-hand/

## CAD model

SolidWorks 3D assembly of the hand (click the image for the full SolidWorks screenshot):

[![SolidWorks 3D assembly model of the Bionic Hand](assets/solidworks-hand-model-closeup.jpg)](assets/solidworks-hand-model.jpg)

## Electronics overview

Based on the project's verified wiring diagram:

| # | Component | Qty | Role |
|---|-----------|-----|------|
| 1 | Arduino Uno | 1 | Microcontroller — generates PWM signals on D9 & D10 |
| 2 | MG995 Servo Motor | 2 | Actuators — "Thumb" (D9) and "Fingers" (D10) |
| 3 | 5 V DC Regulated Adapter | 1 | External power source for the servo motors |
| 4 | DC Barrel-Jack → 2-Screw Terminal Adapter | 1 | Converts the DC barrel connector to screw terminals |
| 5 | Distribution Block | 1 | Distributes 5 V VCC and common GND to both servos and the Arduino |
| 6 | USB Cable (Type-A to Type-B) | 1 | Arduino programming connection to the PC |

**Power flow:** 5 V adapter → barrel-jack/screw-terminal adapter → distribution block → 2 × MG995 servos.
The servo supply shares a common ground with the Arduino Uno; the USB connection is used only for uploading code.

## Documentation sections

1. Student & Project Information
2. Project Abstract
3. Wiring Diagram & Components
4. How the Electronics Work (PWM basics, separate servo power)
5. Objectives & Success Criteria
6. Problem Statement
7. Diagram & Photo Gallery
8. Submission Checklist

## Repository contents

| File | Purpose |
|------|---------|
| `index.html` | The documentation website — a single HTML file with its photos and diagrams embedded |
| `assets/solidworks-hand-model.jpg` | Full SolidWorks screenshot of the 3D assembly (opens when the close-up is clicked) |
| `assets/solidworks-hand-model-closeup.jpg` | Close-up of the model, shown in the website's CAD card and in this README |
| `.nojekyll` | Tells GitHub Pages to serve the site as plain static files |

## Viewing locally

Open `index.html` in any modern web browser, keeping the `assets` folder next to it. No build step, server, or internet connection is needed.

## Note on the editable fields

The yellow dashed fields on the page can be edited in the browser. That text is saved only in the
visitor's own browser (localStorage), and uploaded photos are previews only — neither is saved to this
repository. To change what everyone sees on the live site, edit `index.html` and push the change.
