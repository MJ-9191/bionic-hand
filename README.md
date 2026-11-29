# Bionic Hand — Engineering Project Documentation

A servo-actuated prosthetic hand prototype controlled by an **Arduino Uno** microcontroller.
This repository hosts the project's documentation website.

🌐 **Live website:** https://mj-9191.github.io/bionic-hand/

🧾 **Poster (PDF):** [poster/Bionic_Hand_Poster.pdf](poster/Bionic_Hand_Poster.pdf)

🎬 **Demo video:** [watch on the website](https://mj-9191.github.io/bionic-hand/#demo-video) · [`assets/bionic-hand-demo.mp4`](assets/bionic-hand-demo.mp4)

## Demo video

[![Bionic Hand prototype video, click to watch](assets/bionic-hand-demo-thumbnail.jpg)](https://mj-9191.github.io/bionic-hand/#demo-video)

13-second video of the prototype (1080p, 30 MB). Click the image to watch it on the website, or open [`assets/bionic-hand-demo.mp4`](assets/bionic-hand-demo.mp4).

## Poster

[![Bionic Hand project poster](poster/Bionic_Hand_Poster_preview.png)](poster/Bionic_Hand_Poster.pdf)

36 × 24 in landscape poster — click the preview for the PDF. LaTeX source in [`poster/stanford/`](poster/stanford/), built on the MIT-licensed [stanford_beamer_poster](https://github.com/sanhacheong/stanford_beamer_poster) template (without Stanford logos), with the layout modelled on the [ClayBreeze poster](https://github.com/tanmay-np/Claybreeze-Sustainable-Air-Cooling). To rebuild, run `tectonic Bionic_Hand_Poster.tex` in `poster/stanford/` (tested) — or `pdflatex` twice with MiKTeX/TeX Live (standard packages only, untested) — and copy the PDF to `poster/`.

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
| `assets/bionic-hand-demo.mp4` | Prototype video (13 s, 1080p), shown in the website's gallery |
| `assets/bionic-hand-demo-poster.jpg` | Preview frame shown before the video plays |
| `assets/bionic-hand-demo-thumbnail.jpg` | Video thumbnail used in this README |
| `poster/Bionic_Hand_Poster.pdf` | Project poster, 36 × 24 in landscape |
| `poster/Bionic_Hand_Poster_preview.png` | Preview image of the poster |
| `poster/stanford/` | Poster LaTeX source and the MIT-licensed template files |
| `poster/img/` | Project photos used on the poster |
| `.nojekyll` | Tells GitHub Pages to serve the site as plain static files |

## Viewing locally

Open `index.html` in any modern web browser, keeping the `assets` folder next to it. No build step, server, or internet connection is needed.

## Note on the editable fields

The yellow dashed fields on the page can be edited in the browser. That text is saved only in the
visitor's own browser (localStorage), and uploaded photos are previews only — neither is saved to this
repository. To change what everyone sees on the live site, edit `index.html` and push the change.
