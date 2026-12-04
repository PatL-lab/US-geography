# United States Geography Explorer

An interactive, single-file web application for learning the geography of all 50 U.S. states.

## Features

- **Interactive 50-State Albers USA Map** — Accurate state boundaries (including Alaska and Hawaii insets) with 2-letter USPS state abbreviations and clickable callout badges for compact East Coast states and Hawaii.
- **Zoom & Pan** — Smooth scroll-wheel zoom, `+`/`−`/`Reset` controls, drag-to-pan when zoomed, pinch-to-zoom on touch devices, and one-click **Zoom to state**.
- **Detailed State Information Card** — Click any state to view:
  - Capital city
  - State population & U.S. rank (U.S. Census Bureau estimates)
  - Land area (sq mi) & U.S. rank
  - Statehood year & admission order (1st–50th)
  - 4 largest cities with populations and proportional bars
  - Top 4 main economic activities
- **Learning Tools** — Search by state name, 2-letter code, or capital; filter by Census Region (West, Midwest, South, Northeast); track explored states (`X / 50`); and switch to **Quiz Mode** to test yourself on state locations and capitals.
- **Light & Dark Theme** — Automatically adapts to your system color scheme (`prefers-color-scheme`).

## Usage

No build step is required.

- **Local:** Open `index.html` directly in any modern web browser, or serve locally:
  ```bash
  python3 -m http.server 8000
  ```
- **GitHub Pages:** Enable GitHub Pages from the `main` branch (`/` root) in repository **Settings → Pages**.
