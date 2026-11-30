# 3D Solar System Simulation

An interactive 3D solar system simulation built with Three.js — explore the planets and control their orbital speeds.

**Live demo:** https://yadavshruti6.github.io/Solar-system-simulation/

![Screenshot](docs/screenshots/Solar-system-simulation-screenshot.png)

## What it does

A browser-based 3D model of the solar system: all 8 planets orbit the sun with their own size, distance and orbital speed. Drag to rotate the view, scroll to zoom, hover a planet to see its name, and use the sliders to speed up or slow down each planet.

## Features

- 3D visualization of the solar system with all 8 planets
- Interactive speed controls for each planet
- Starry background
- Dark/light theme toggle
- Camera controls (zoom, rotate, pan)
- Pause/resume animation
- Planet labels on hover
- Mobile-responsive design

## Tech stack

- Three.js (3D graphics, WebGL)
- Vanilla JavaScript
- HTML5 & CSS3

## Run locally

No build step or installation needed. Clone and serve it locally (recommended, so the page runs over HTTP):

```bash
git clone https://github.com/yadavshruti6/Solar-system-simulation.git
cd Solar-system-simulation
# Using Python
python -m http.server
# Using Node.js
npx serve
```

Or just open `index.html` in your browser.

## Usage

- Sliders control each planet's orbital speed
- Click and drag to rotate the view; scroll to zoom
- Hover over planets to see their names
- Pause/Resume button stops and starts the animation
- Theme button toggles dark/light mode

## Project structure

```text
solar-system-simulation/
├── index.html          # Main HTML file
├── styles.css          # Styling
├── script.js           # Three.js implementation
├── README.md
└── LICENSE             # MIT License
```

## License

This project is open source under the [MIT License](LICENSE).

## Author

Built by **Shruti Yadav** — B.Tech ECE, IIIT Kota (Class of 2027). [GitHub](https://github.com/yadavshruti6) · [LinkedIn](https://www.linkedin.com/in/shruti-yadav-57108a2a3/)
