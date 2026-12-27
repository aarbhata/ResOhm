# ResOhm

**Live Website:** [https://aarbhata.github.io/ResOhm/](https://aarbhata.github.io/ResOhm/)

ResOhm is a browser-based resistor engineering toolkit created for electronics students, lab coursework, and hardware makers. It brings together colour-code lookup, student-kit circuit matching, power safety checks, and educational thermal modelling inside a single lightweight web application.

## Features

1. **Colour Code to Value (3, 4, 5 & 6 Bands)**
   - Decodes standard `BBROYGBVGWGS` colour bands with a live 2D resistor preview.
   - Includes a non-AI colour-sampling photo scanner with an adjustable scan line and manual band tap correction.
   - Features an interactive tolerance range visualiser and a wattage/burnout safety checker.

2. **Value to Colour Code & Student Kit Matcher**
   - Encodes any target resistance into its corresponding colour bands.
   - Matches values against a standard 30-value student resistor kit (`10 Ω` to `470 kΩ`) and computes practical kit-only series and parallel combinations.

3. **Resistor Thermal Behaviour Simulator**
   - Models first-order temperature rise over time under applied voltage or current, TCR-driven resistance drift, estimated equilibrium time, and overheating thresholds.
   - Displays a 2D thermal view illustrating heat concentration from the resistor core toward the leads. Designed for engineering intuition and coursework rather than replacing full FEA thermal tools.

4. **Reverse Voltage Divider Finder**
   - Exhaustively evaluates all 900 `(R1, R2)` pairs from the 30-value student kit for a given input voltage and target output voltage.
   - Computes exact output error, standby current, Thevenin output impedance (`Rth`), optional load resistance (`RL`) sag compensation, power derating, and worst-case tolerance bounds.

## Development & Authorship

All features, workflows, and interface decisions in ResOhm are based on my own ideas as an engineering student, alongside practical concepts inspired by electronics tools across the web. The application was **vibe-coded using Gemini** according to my specifications, preferences, and iterative testing. The entire web app runs client-side in a single `index.html` file, paired with a lightweight serverless Google Apps Script relay for in-page feedback.

## Tech Stack & Tools

### Development & Frontend
- **Gemini** — Vibe-coding, physics models, UI design, and iterative development.
- **HTML5, CSS3 & Vanilla JavaScript** — Single-file (`index.html`) client-side architecture using **HTML5 Canvas** (photo scanner) and **inline SVG** (2D resistor models, thermal visualizer, and voltage divider schematic).
- **Tailwind CSS** — Responsive layout, styling, and light/dark mode support.
- **Chart.js** — Interactive temperature-vs-time and resistance-vs-temperature plots.
- **Google Fonts** — `Inter` and `JetBrains Mono` typography.

### Hosting & Version Control
- **GitHub** — Public source repository, version history, and documentation.
- **GitHub Pages** — Free static HTTPS hosting.

### Feedback, Analytics & Search
- **Google Apps Script** — Serverless in-page feedback relay delivering messages directly to email (with spam honeypot and 300-word limit).
- **Google Analytics 4** — Aggregated usage and per-tool analytics.
- **Google Search Console** — Site ownership verification and Google Search indexing.

## Usage

Open the hosted web link directly in any modern desktop or mobile browser, or download `index.html` and open it locally.

## Feedback & Contact

ResOhm is an actively maintained project with room to grow. Bug reports, feature ideas, and suggestions for improvement are always welcome via the in-page feedback form on the **About** page or directly by email.

- **Creator & Maintainer:** Prajwal R Bhat
- **Location:** Bengaluru, India
- **Email:** [prajwalrbhat13@gmail.com](mailto:prajwalrbhat13@gmail.com)
- **GitHub:** [github.com/aarbhata](https://github.com/aarbhata)
- **LinkedIn:** [linkedin.com/in/prajwalrbhat](https://www.linkedin.com/in/prajwalrbhat)

© 2026 Prajwal R Bhat. All Rights Reserved.
