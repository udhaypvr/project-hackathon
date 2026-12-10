# AR-Based Vehicle Wire Harness Diagnostics

An intelligent, interactive system that helps technicians diagnose and repair faults in complex vehicle wiring. It combines 3D visualization, simulated IoT fault detection, augmented reality (AR) guidance, and step-by-step repair animations.

🔗 **Project link:** [https://drive.google.com/file/d/1VgjrgUWWttYJxuLmnUYqDVqxGOAvdj8p/view?usp=sharing](YOUR_PROJECT_LINK)

---

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [How It Works](#how-it-works)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation and Setup](#installation-and-setup)
- [Usage](#usage)
- [Configuration](#configuration)
- [Security Notes](#security-notes)
- [Future Work](#future-work)
- [License](#license)

---

## Overview

Modern commercial trucks, buses, and industrial machinery contain complex wire harness networks. Diagnosing a fault in these systems is slow and often depends on physical manuals and specialist expertise, which leads to long downtime and higher costs.

This project addresses that problem by:
- Converting static wiring diagrams into interactive 3D models
- Detecting faults in near real time using IoT-style sensor data
- Highlighting faulty parts in red inside an AR view
- Guiding technicians through repairs with animated, step-by-step instructions

**Example:** If a vehicle's air conditioning stops working, the system can highlight the exact wire and connection point in the technician's view, which can reduce diagnosis from days to hours.

## Features

- **Interactive 3D visualization** of machinery and wiring, built in Blender and Unity
- **Simulated IoT fault detection** using a Python script that mimics sensors
- **Real-time cloud sync** through a GitHub Gist used as a lightweight backend
- **AR overlay** that places the 3D model on a physical machine using image targets
- **Automatic highlighting** of damaged parts in red
- **Repair animations** triggered from a UI button (e.g., `Replace_Main_Gear`)
- **Touch controls** for rotating, panning, and zooming the model (Lean Touch)

## How It Works

1. **Fault simulation:** `fault_simulator.py` picks a part at random from a predefined list (e.g., `Gearbox_Cog_3`) and pairs it with a repair animation name.
2. **Data upload:** The script writes the fault as JSON to a GitHub Gist, which the app reads from a stable URL.
3. **App polling:** `GistManager.cs` in Unity requests the Gist every few seconds and parses the JSON.
4. **AR display:** The technician scans the physical machine with an image target. The 3D model appears over it.
5. **Highlighting:** `ModelController.cs` finds the damaged part by name and changes its material to red.
6. **Repair guidance:** The technician presses **Show Repair Steps**, and the matching Blender animation plays.

### Example JSON Payload

```json
{
  "damaged_part": "Gearbox_Cog_3",
  "repair_scene": "Disassemble_Gearbox",
  "timestamp": "2026-12-10T10:30:00Z"
}
```

## Technology Stack

| Component | Tool | Purpose |
|---|---|---|
| 3D modeling & animation | Blender | Machinery models and repair animations (FBX export) |
| AR engine | Unity 3D | Rendering, scripting, and UI |
| AR framework | Vuforia Engine / AR Foundation | Image target recognition |
| Gesture control | Lean Touch (Asset Store) | Rotate, pan, and zoom |
| Fault simulation | Python (`requests`, `json`) | Simulated IoT sensor and Gist updates |
| Data format | JSON | Fault data exchange |
| Backend | GitHub Gist | Serverless hosting for fault data |

## Project Structure

```
.
├── blender/
│   └── machinery_model.blend      # 3D model with named parts and animations
├── python/
│   └── fault_simulator.py         # Simulated IoT fault generator
├── unity/
│   ├── Assets/
│   │   ├── Scripts/
│   │   │   ├── GistManager.cs     # Fetches fault data from the Gist
│   │   │   ├── ModelController.cs # Highlights parts and plays animations
│   │   │   └── UIManager.cs       # Handles Canvas UI and button events
│   │   ├── Models/                # Imported FBX files
│   │   └── Scenes/
│   └── ...
├── docs/
│   └── paper.pdf                  # Research paper
└── README.md
```

## Prerequisites

- Python 3.8 or newer
- Blender 3.x or newer
- Unity 2021 LTS or newer, with Android or iOS build support if deploying to mobile
- Vuforia Engine or AR Foundation package
- Lean Touch asset (free from the Unity Asset Store)
- A GitHub account and a Personal Access Token with `gist` scope

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO
```

### 2. Set up the Python fault simulator

```bash
cd python
pip install requests
```

Create a GitHub Gist (a public or secret one) containing a file named `fault.json`. Copy the Gist ID from its URL.

### 3. Prepare the 3D model in Blender

1. Open `blender/machinery_model.blend`.
2. Confirm each part is a separate, named object (e.g., `Gearbox_Cog_3`).
3. For each repair, create an animation clip named after the repair (e.g., `Disassemble_Gearbox`).
4. Export as FBX with animations included, and place the file in `unity/Assets/Models/`.

### 4. Set up the Unity project

1. Open the `unity/` folder in Unity Hub.
2. Install the Vuforia Engine or AR Foundation package via the Package Manager.
3. Import Lean Touch from the Asset Store.
4. Add an **ARCamera** and an **ImageTarget** to the scene. Assign your marker image to the ImageTarget.
5. Drag the imported model in as a child of the ImageTarget.
6. Attach the scripts in `Assets/Scripts/` to the appropriate GameObjects.
7. Set the Gist URL in `GistManager.cs`.

## Usage

### Run the fault simulator

```bash
export GITHUB_TOKEN=your_token_here      # Windows: set GITHUB_TOKEN=your_token_here
export GIST_ID=your_gist_id
python fault_simulator.py
```

The script chooses a random part, writes the fault to the Gist, and prints the result.

### Run the AR app

1. Build and install the app on an Android or iOS device, or run it in the Unity Editor with a webcam.
2. Point the camera at the image target printed or displayed on the physical machine.
3. Wait for the model to appear. The faulty part will turn red within about 5 seconds.
4. Use touch gestures to rotate and zoom.
5. Press **Show Repair Steps** to play the repair animation.

## Configuration

| Setting | Location | Description |
|---|---|---|
| `GIST_URL` | `GistManager.cs` | Raw URL of the Gist's JSON file |
| `POLL_INTERVAL` | `GistManager.cs` | Seconds between checks (default: 5) |
| `HIGHLIGHT_COLOR` | `ModelController.cs` | Color applied to faulty parts (default: red) |
| `PARTS_LIST` | `fault_simulator.py` | Part names the simulator can choose from |

## Security Notes

- **Never commit your GitHub token.** Keep it in environment variables or a `.env` file, and add `.env` to `.gitignore`.
- Use a secret Gist if the fault data should not be public.
- Revoke the token if it is ever exposed.

## Future Work

- Replace the simulated sensor with real Arduino-based IoT hardware
- Add predictive maintenance using historical sensor data
- Support voltage fluctuation and short circuit detection
- Replace the Gist backend with Firebase for real-time updates
- Add a voice or text interface for technician notes

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

## Acknowledgements

Built with Blender, Unity, Vuforia, Lean Touch, and GitHub Gist.