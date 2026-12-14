# Moon Exploration System — Autonomous Lunar Navigation Platform

A fully autonomous lunar exploration and navigation system powered by real NASA data, capable of making decisions independently of Earth.

**Live Demo:** [https://tolun.kakbir.com](https://tolun.kakbir.com)

> TUA Astro Hackathon 2026 | Challenge: Autonomous Route Optimization for the Lunar Surface

---



## The Problem

Current lunar rovers have to wait for instructions from Earth:

| Rover | Country | Result |
|-------|---------|--------|
| Pragyan | India | 103 meters in 14 days (waiting 5 hours every 5 meters) |
| Yutu-2 | China | 1.5 km in 5 years |
| VIPER | NASA | Canceled after $450 million was spent |

There is no GPS on the Moon. Communication has a 1.3-second delay, and a 30 cm rock hidden from satellite view could overturn a rover.

## The Solution: A Two-Layer Sensing Architecture

A two-layer approach not used by any current lunar rover:

### Layer 1 — The Satellite View (Macro Planning)

- NASA Moon Trek WMTS satellite imagery
- Real elevation data from NASA’s LOLA laser altimeter
- Automatic crater detection
- Slope-based safe route planning with the A* algorithm

### Layer 2 — The Rover’s Front Camera (Micro Decisions)

- Real-time detection of small obstacles that are not visible at satellite resolution
- Autonomous route changes without waiting for instructions from Earth
- Bypasses the 1.3-second communication delay



## Fully Autonomous Exploration Loop

```text
BASE --> Select Target --> Calculate Route --> Travel to Target
  ^                                               |
  |                                          Detect & Avoid
  |                                            Obstacles
  |                                               |
  +-- Archive Route <-- Return to Base <-- Explore & Record
```

All Earth has to do is press **Start**. The rest is fully autonomous.



## Technical Stack

- **Data:** Real NASA LOLA DEM elevation data (not simulated)
- **3D Terrain:** Three.js digital twin at 200×200 resolution
- **Pathfinding:** Slope analysis and route optimization with the A* algorithm
- **Obstacle Detection:** Front-camera detection and local route recalculation
- **Backend:** Python / Flask
- **Frontend:** Vanilla JS / Three.js / NASA WMTS



## Installation

```bash
# Clone the repository
git clone https://github.com/USERNAME/moon.git
cd moon

# Create a virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install flask flask-cors numpy Pillow noise scipy gunicorn

# Run the application
python app.py
```

Open `http://localhost:5001` in your browser.



## Alignment with the National Space Program

| Goal | Our Contribution |
|-------|------------------|
| 2027 — Hard landing | Satellite analysis infrastructure for selecting landing sites |
| 2030 — Soft landing | Core mission software for a rover navigation system |
| Beyond — Autonomous outpost | Continuous exploration loop for uncrewed operations |

Runs on open NASA data. Ready for TUA / GÖKTÜRK integration.

---

TUA Astro Hackathon 2026
