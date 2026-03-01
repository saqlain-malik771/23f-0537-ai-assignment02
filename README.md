# Dynamic Pathfinding Agent

A grid-based pathfinding visualizer built with **Python** and **Tkinter**.  
Implements **A\*** and **Greedy Best-First Search (GBFS)** with real-time dynamic obstacle re-planning.

---

## Features

- A\* and GBFS search algorithms
- Manhattan and Euclidean heuristics
- Animated visualization of explored nodes and final path
- Interactive map editor (place/remove walls, move start/goal)
- Random map generation with adjustable obstacle density
- Dynamic obstacle mode with automatic re-planning
- Real-time metrics: nodes visited, path cost, execution time, re-plans

---

## Requirements

| Requirement | Version |
|-------------|----------
| Python      |3.8------|
| Tkinter | Built-in with Python (no install needed) |

> **No external libraries required.**  
> Tkinter comes pre-installed with Python on Windows, macOS, and most Linux distros.

---

## Installation & Setup

### Step 1 — Install Python

Download Python from the official website:  
👉 https://www.python.org/downloads/

**Important during installation (Windows):**  
Check the box that says **"Add Python to PATH"** before clicking Install Now.

To verify Python is installed, open a terminal and run:
```
python --version
```
You should see something like: `Python 3.11.0`

---

### Step 2 — Install Tkinter (Linux only)

On **Windows** and **macOS**, Tkinter is already included with Python. Skip this step.

On **Ubuntu/Debian Linux**, run:
```
sudo apt-get install python3-tk
```

On **Fedora/RHEL Linux**, run:
```
sudo dnf install python3-tkinter
```

---

### Step 3 — Download the Project

Download `pathfinding_agent.py` and place it anywhere on your computer (e.g. your Desktop or Downloads folder).

---

## How to Run

### Option A — Command Prompt / Terminal (Recommended)

**Windows:**
1. Press `Win + R`, type `cmd`, press Enter
2. Navigate to the folder containing the file:
   ```
   cd Downloads
   ```
3. Run the script:
   ```
   python pathfinding_agent.py
   ```

**macOS / Linux:**
1. Open Terminal
2. Navigate to the folder:
   ```
   cd ~/Downloads
   ```
3. Run:
   ```
   python3 pathfinding_agent.py
   ```

### Option B — VS Code
1. Open the file in VS Code
2. Press `Ctrl + F5` (Windows/Linux) or `Cmd + F5` (macOS)

### Option C — Double Click (Windows)
Simply double-click `pathfinding_agent.py` in File Explorer.

> ⚠️ **Do NOT run this in Jupyter Notebook.**  
> Jupyter runs in a browser and cannot display Tkinter desktop windows.

---

## How to Use the Application

Once the window opens:

### 1. Generate a Map
Click **"Generate Random Map"** in the left panel.  
- Green cell = Start node  
- Orange cell = Goal node  
- Dark grey cells = Walls/obstacles

### 2. Select Algorithm
Choose **A\*** or **GBFS** under the ALGORITHM section.

### 3. Select Heuristic
Choose **Manhattan** or **Euclidean** under HEURISTIC.

### 4. Start the Search
Click the green **"▶ START SEARCH"** button at the top of the left panel.

Watch as:
- 🔵 Blue cells = visited/explored nodes
- 🩵 Cyan cells = final path
- 🟣 Magenta cell = agent moving toward the goal

### 5. Edit the Map
Use the **EDIT MODE** buttons to:
- Click/drag on the grid to place or remove walls
- Click **"Move Start Node"** then click a cell to reposition the start
- Click **"Move Goal Node"** then click a cell to reposition the goal

### 6. Try Dynamic Mode
Enable **"Enable Dynamic Mode"** checkbox.  
New walls will randomly appear while the agent moves.  
The agent will automatically re-plan its path when blocked.

### Controls Summary

| Button | Action |
|---|---|
| Generate Random Map | Creates a new random maze |
| Clear All Walls | Removes all obstacles |
| ▶ START SEARCH | Runs the selected algorithm |
| ⏹ STOP | Stops the current animation |
| ↺ RESET VIEW | Clears visualization (keeps walls) |
| Speed slider | Controls animation speed (ms per step) |

---

## Project Structure

```
pathfinding_agent.py   ← Main application (single file, no dependencies)
README.md              ← This file
```

---

## Algorithms Explained

### A* Search
Uses `f(n) = g(n) + h(n)` where:
- `g(n)` = cost from start to current node
- `h(n)` = heuristic estimate to goal

Guarantees the **shortest path**.

### Greedy Best-First Search (GBFS)
Uses `f(n) = h(n)` only.  
Faster than A\* but does **not** guarantee the shortest path.

### Heuristics
- **Manhattan Distance** — `|row1 - row2| + |col1 - col2|`  Best for 4-directional grid movement.
- **Euclidean Distance** — `sqrt((row1-row2)² + (col1-col2)²)`  Straight-line distance.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `python` not found | Re-install Python and check "Add to PATH" |
| `No module named tkinter` | Run `sudo apt-get install python3-tk` (Linux only) |
| Window opens then closes | Run from terminal to see error message |
| Nothing happens in Jupyter | Use Command Prompt or VS Code instead |
| Buttons not visible | Scroll down in the left panel using mouse wheel |

---

## Author

Developed as part of an AI coursework project at  
**National University of Computer & Emerging Sciences (FAST)**
