<div align="center">

# Audio Perception Visualizer

**See a mix the way you hear it: where each sound sits, how high it is, and how loud.**

![JavaScript](https://img.shields.io/badge/JavaScript-no_framework-F7DF1E?logo=javascript&logoColor=black)
![Web Audio API](https://img.shields.io/badge/Web_Audio_API-stereo_FFT-4B2EFF)
![Canvas 2D](https://img.shields.io/badge/Canvas-2D-E34F26?logo=html5&logoColor=white)
![Tested with Playwright](https://img.shields.io/badge/tested_with-Playwright-2EAD33)
[![GPL v3 license](https://img.shields.io/badge/license-GPL_v3-18bc9c)](LICENSE)

### [Try it live →](https://brcodes.github.io/audio-perception-vizualizer/)

<a href="https://brcodes.github.io/audio-perception-vizualizer/"><img src="docs/readme/screenshot.jpg" alt="The visualizer playing a stereo mix: red bass arcs hang below the center line, and yellow to violet arcs rise above it, spread from left to right" width="100%"></a>

</div>

I'm a data scientist who builds for the web. Most visualizers move to music. I designed this one from scratch to be *read*: every arc is a frequency band, and its position, size, and color each stand for something you hear. Use it to study a mix, or just to watch a song you love.

## Features

**The science: how sound becomes shape**

- **Left to right is where you hear it.** The ears place sounds partly by level differences between them. Each band sits left or right by its own left/right level difference, so a panned guitar visibly leaves the center.
- **Color and direction are pitch.** Bands are spaced logarithmically from 20 Hz to 20 kHz, because we hear pitch in ratios (octaves), not in equal steps of Hz. Colors run from red lows to violet highs, in the order of visible light. Highs rise and lows hang.
- **Height is level.** Arcs grow in decibels, a closer match to hearing than raw amplitude.
- **Width is wavelength, tamed.** Low notes have longer waves, so their arcs are wider. A true 1000:1 range would never fit on screen, so a power of 1/5 compresses it to 4:1.
- **Loud sounds swell.** Arcs widen with level by an exponent of 0.67, borrowed from Stevens' power law for loudness.
- **Panned sounds can spread.** An optional binaural mode widens off-center arcs by up to 18%, following a cosine model of how wide a source seems.
- **Motion has memory.** A roughly 0.2-second analysis window plus adjustable smoothing keeps movement fluid rather than jittery.

**The experience**

- **Frequency Organizer.** A color-keyed map groups the bands from sub-bass to brilliance. Hover for exact ranges, or click a group to show it alone.
- **Six levels of detail.** Switch between 7, 15, 25, 49, 77, and 99 bands.
- **Automatic fit.** The app scans each song before you play it and scales the arcs to fill the frame.
- **Fine control.** Sliders, number fields, and +/− buttons stay in sync for line style, speed, arc size, and panning.
- **The basics.** Load an MP3, play, pause (or press space), seek, and toggle the pan and dB axes.
- **Private by design.** Your music is analyzed in the browser and never uploaded.

## Use it yourself

The app is plain HTML, CSS, and JavaScript, with no build step and no runtime dependencies. You need a modern browser and Python 3, or any other static file server.

```bash
git clone https://github.com/brcodes/audio-perception-vizualizer.git
cd audio-perception-vizualizer
python3 -m http.server 4173   # open http://127.0.0.1:4173
```

**Run the tests** (needs Node.js 18 or later):

```bash
npm install
npx playwright install chromium
npm run test:smoke
```

**Find your way around:** `app.js` holds the audio analysis, the perceptual mappings, and the drawing code. The constants near the top, such as `WIDTH_COMPRESSION` and `COLOR_STOPS`, are the quickest way to try your own mappings. `index.html` and `styles.css` hold the interface, and `tests/smoke/` holds the browser tests.

**Deploy:** serve the folder from any static host, such as GitHub Pages.

---

Copyright © B. Rogers 2026. Released under the [GNU General Public License v3.0](LICENSE): you can use, change, and share this code, but any version you distribute must stay open under the same license. It comes with no warranty.
