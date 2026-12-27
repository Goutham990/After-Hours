# After Hours

**An interactive visual essay exploring the evolution of global nightlife and urban soundscapes from 1970 to 2026.**

After Hours is a browser-based, scroll-driven experience that traces how club culture, music tempo, venue density, and sound characteristics have evolved across five influential nightlife cities. Narrative chapters are synchronized with interactive visualizations, a navigable timeline, and generative audio previews.

## Overview

The experience follows six eras of nightlife history, from the analog disco rooms of the 1970s to the hybrid listening spaces and post-club sounds of the 2020s. As you move through the story, the visualization updates to reflect the selected year and city.

The project brings together editorial storytelling, data-inspired visual design, and browser-generated sound in a single self-contained web page.

## Features

- **Scrollytelling experience** — narrative chapters drive the interactive visualization as you scroll.
- **Five city perspectives** — explore New York, London, Berlin, Tokyo, and Mumbai individually or compare them together.
- **Interactive timeline** — scrub from 1970 to 2026, jump between decades, or play the timeline automatically.
- **Multiple visualization modes** — switch between Spectrum, Rhythm, Density, and Curves, or let the experience select a mode automatically.
- **Live data readouts** — inspect tempo (BPM), venue density, dominant frequency, and peak nightlife hour for the selected year.
- **Generative audio previews** — listen to era-inspired sound loops synthesized in the browser with the Web Audio API; no external audio files are required.
- **Responsive layout** — the visualization and story adapt to desktop, tablet, and mobile screens.
- **Lightweight implementation** — built with native browser technologies and no external libraries or build tools.

## Explore the Experience

### Cities

| City | Focus |
| --- | --- |
| New York | Loft disco, garage, house, and warehouse scenes |
| London | Soul, acid house, jungle, and evolving electronic sounds |
| Berlin | Post-reunification club culture and techno sound systems |
| Tokyo | Listening bars, intimate venues, and audiophile culture |
| Mumbai | Disco influences, independent spaces, and contemporary club sounds |

### Timeline

The visual essay is organized into six chapters:

1. **1970s — The Warm Pulse of Lofts & Analog Rooms**
2. **1980s — Machines Take the Floor**
3. **1990s — Warehouses, Pirate Signals & Tempo Divergence**
4. **2000s — The Architecture of Sub-Bass**
5. **2010s — Rooftops, Streaming & the Great Convergence**
6. **2020–2026 — Hybrid Rooms & Post-Club Realism**

## Getting Started

After Hours is a static website. There is no package installation, compilation, or development server required.

### Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Goutham990/After-Hours.git
   ```

2. Open the project folder:

   ```bash
   cd After-Hours
   ```

3. Open `index.html` in a modern web browser.

You can also serve the folder with any local static-file server. For example, with Python:

```bash
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Controls

| Control | Action |
| --- | --- |
| Scroll | Move through the story and update the visualization |
| City filters | View all cities or focus on an individual city |
| Year slider | Select any year from 1970 to 2026 |
| Decade buttons | Jump directly to a decade |
| Timeline play button | Automatically move through the timeline |
| Visualization mode buttons | Switch between Auto, Spectrum, Rhythm, Density, and Curves |
| Audio play button | Play or stop the synthesized era preview |
| Volume slider | Adjust audio volume |
| `Space` | Toggle audio playback |
| `←` / `→` | Move backward or forward by one year |

Keyboard shortcuts are ignored while an input, slider, or button is focused.

## Built With

- **HTML5** — semantic page structure and interactive controls
- **CSS3** — responsive layout, visual styling, transitions, and motion preferences
- **Vanilla JavaScript** — timeline state, data interpolation, scroll interactions, and UI synchronization
- **HTML Canvas API** — animated visualizations and background graphics
- **Web Audio API** — real-time synthesis of era-inspired audio previews
- **Intersection Observer API** — synchronization between narrative chapters and the visualization

## Project Structure

```text
After-Hours/
└── index.html    # Complete application: markup, styles, data, and JavaScript
```

The project is intentionally self-contained. All application code and the embedded editorial dataset are included in `index.html`.

## Data & Methodology

The timeline uses an embedded editorial dataset with milestone values for each city. Intermediate years are generated through smooth interpolation so that the visualization can respond continuously while the timeline is scrubbed.

**Important:** The values shown for tempo, venue density, dominant frequency, peak hour, and related sound characteristics are illustrative composite editorial indices. They are designed to communicate broad cultural and sonic shifts; they are not raw municipal statistics, official venue counts, or a substitute for primary historical research.

The audio previews are synthesized in real time in the browser using the Web Audio API. No recorded music or external audio assets are loaded by the application. Audio playback may require an initial user interaction depending on browser autoplay policies.

## Browser Support

Use a modern browser with support for HTML Canvas, JavaScript, and the Web Audio API for the full experience. Audio playback availability depends on browser support and user interaction permissions.

## Deployment

Because the project is a static website, it can be hosted on any static web hosting provider. To publish with GitHub Pages:

1. Open the repository's **Settings** on GitHub.
2. Navigate to **Pages**.
3. Choose the `main` branch and the root (`/`) folder as the deployment source.
4. Save the configuration and use the URL provided by GitHub Pages once the site is published.

## License

No license file is currently included in the repository. Unless a license is added, the source code remains subject to the repository owner's default copyright; permission should be obtained before redistribution or reuse.

---

Created by [Goutham Karamtoth](https://github.com/Goutham990).
