# VilaJoc

Hackathon prototype for a body-controlled 2D physics game built with **Godot 4 (GDScript)** and **Python / MediaPipe** pose tracking.

Players control the game without a traditional controller: a camera-based motion tracker estimates body velocity, direction, and posture in real time and exports movement telemetry intended to balance a *casteller* (Catalan human tower) inside Godot.

## Repository Structure

- `vila-joc-2/` — Godot 4.6 project (`project.godot`), 2D rigid-body physics scenes (`PinJoint2D` tower stacking), GDScript controllers, and sprites.
- `motion_tracker/` — Python pose-estimation and movement-export module using MediaPipe and OpenCV, adapted from [MindDock/motion-tracker](https://github.com/MindDock/motion-tracker) (MIT License) with multi-person velocity/direction tracking and JSON/UDP export (`demos/export_movement_data.py`).

## Running Locally

### Motion Tracker (Python)

```bash
cd motion_tracker
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python demos/export_movement_data.py
```

### Game Prototype (Godot)

Open `vila-joc-2/project.godot` in **Godot 4.6+** and run the main scene (`main.tscn`).

## Status

Archived hackathon prototype preserved as a proof of concept.
