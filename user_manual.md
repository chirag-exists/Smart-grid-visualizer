# ⚡ SmartGrid Visualizer — User Manual

> An interactive power grid simulation tool with real-time Gauss-Seidel stability analysis, featuring a Factorio-inspired industrial control interface and CSV dataset playback engine.

---

## Table of Contents

1. [Getting Started](#1-getting-started)
2. [Interface Overview](#2-interface-overview)
3. [Adding Nodes to the Grid](#3-adding-nodes-to-the-grid)
4. [Connecting Nodes](#4-connecting-nodes)
5. [Selecting & Editing Nodes](#5-selecting--editing-nodes)
6. [Understanding the Stability Engine](#6-understanding-the-stability-engine)
7. [Chaos Mode (Overload Test)](#7-chaos-mode-overload-test)
8. [Dataset Import & Playback](#8-dataset-import--playback)
9. [Interacting with the Graph Canvas](#9-interacting-with-the-graph-canvas)
10. [Node Types Reference](#10-node-types-reference)
11. [Tips & Best Practices](#11-tips--best-practices)
12. [Technical Reference](#12-technical-reference)

---

## 1. Getting Started

### Prerequisites

- **Node.js** (v18 or later)
- A modern browser (Chrome, Firefox, Edge)

### Launching the App

1. Open a terminal in the project directory
2. Run `npm install` (first time only)
3. Run `npm run dev`
4. Open your browser to `http://localhost:5173/`

You'll see the SmartGrid Visualizer in its initial empty state — the **Factorio-inspired industrial dashboard** with three main areas:

![Empty state — the app on first launch with control panel, graph canvas, and toolbar](docs/screenshots/empty_state.png)

---

## 2. Interface Overview

The UI is built around a **Factorio / heavy-metal industrial aesthetic** — beveled metal panels, riveted corners, LED gauges, CRT scanline overlays, and monospaced typography.

### Layout

| Area | Position | Purpose |
|------|----------|---------|
| **Graph Canvas** | Left / main area | Force-directed visualization of grid nodes and connections |
| **Control Panel** | Right sidebar (380px) | Node fabrication, routing, entity inspection, dataset logs |
| **Toolbar** | Bottom bar (80px) | System branding, stability status, inventory quickbar, live metrics |

### Tab Bar

The right panel has two tabs:

| Tab | Label | Contents |
|-----|-------|----------|
| **[HUD] GRID_CTRL** | Grid Control | Entity fabrication, network routing, entity inspector, radar log |
| **[DAT] LOGS** | Dataset Logs | CSV upload, dataset playback, live trend sparklines |

The active tab is highlighted in green.

### Toolbar (Bottom Bar)

The toolbar spans the bottom of the screen and displays:

| Section | Description |
|---------|-------------|
| **IND_GRID SYS** | System branding & version (V.1.0_PROD) |
| **Status Badge** | Shows **🟢 SYS_STABLE** (green) or **🟡 CALCULATING** (yellow, pulsing) |
| **OVERLOAD_TEST** | Appears when Chaos Mode is active (orange, flashing) |
| **Quickbar** | Factorio-style inventory slots showing first 3 node types with their colors |
| **ENTITIES** | Total number of nodes in the grid |
| **COPPER_WIRE** | Total number of connections (links) between nodes |
| **NET_LOAD** | Sum of all power demands — green if negative (net generation), orange if positive (net consumption) |
| **AVG_VOLT** | Average voltage across all nodes (ideally ~1.0V) |

### CRT Overlay

A toggle button in the top-left corner of the graph canvas controls the **CRT scanline effect**:

- **CRT_SCAN: ON** — Subtle horizontal scanlines and screen flicker are overlaid on the entire interface
- **CRT_SCAN: OFF** — Clean display with no overlay effects

---

## 3. Adding Nodes to the Grid

Under the **[HUD] GRID_CTRL** tab, the **FABRICATE_ENTITY** section provides buttons to create grid components:

| Button | Node Type | Default Behavior |
|--------|-----------|------------------|
| 🟠 **GENERATOR** | Power plant | Generates power (demand = −0.50) |
| 🟡 **SUBSTATION** | Distribution hub | Consumes moderately (demand = 0.30) |
| 🟢 **CONSUMER** | Load center | Consumes power (demand = 0.30) |
| 🔵 **SOLAR FARM** | Renewable source | Consumes moderately (demand = 0.30) |
| 🟣 **WIND TURBINE** | Renewable source | Consumes moderately (demand = 0.30) |

Each click creates a new node on the canvas at a random position. The node is rendered using a **sprite image** and labeled with its ID number (e.g., `[1]`, `[2]`). The newly created node is automatically selected.

![Three nodes added — Generator, Substation, and Consumer visible with entity inspector and radar log](docs/screenshots/three_nodes.png)

> **Tip:** You can change a node's type after creation using the Entity Inspector (see Section 5).

---

## 4. Connecting Nodes

Connections (edges) represent **copper wire** power transmission lines between grid components.

### How to Connect

1. Click the **ROUTE_COPPER_WIRE** button under NETWORK_ROUTING
2. The button turns green and reads **[AWAITING_WIRE_TARGET]**
3. Click the **first node** on the graph canvas (it will glow green to confirm selection)
4. Click the **second node** on the graph canvas
5. A copper wire (connection) is created and connect mode automatically deactivates

![Connect mode active — AWAITING_WIRE_TARGET button highlighted in green](docs/screenshots/connect_mode.png)

> **Note:**
> - You cannot connect a node to itself
> - Duplicate connections between the same pair are prevented
> - You need at least 2 nodes before the ROUTE_COPPER_WIRE button is enabled

### Understanding Wire Visuals

Wires are drawn as **quadratic Bézier curves** with a natural sag effect (20% of the distance between nodes). Their appearance indicates the current flow state:

| Wire Color | Condition | Meaning |
|------------|-----------|---------|
| **Dark grey** (`#444`) | ΔV < 0.01 | Idle — minimal voltage differential |
| **Green** (`#47a047`) | 0.01 < ΔV < 0.3 | Stable flow — normal current |
| **Red/Orange** (flashing) | ΔV > 0.3 | Overloaded — excessive voltage differential |

Overloaded wires flash between red and orange every 250ms with a glowing shadow effect to draw attention to unstable connections.

---

## 5. Selecting & Editing Nodes

### Selecting a Node

Two ways to select:

1. **Click on the node** directly on the graph canvas
2. **Click on the node entry** in the **RADAR_LOG** at the bottom of the control panel

When selected, the **ENTITY_INSPECTOR** panel appears showing the node's ID in green (e.g., `[NODE-1]`):

![Entity Inspector showing Generator 1 — type selector, demand slider with LED gauge, voltage display, and deconstruct button](docs/screenshots/entity_inspector.png)

### Entity Inspector Controls

#### ENTITY_CLASS (Type Selector)
A dropdown to change the node's type. Changing the type updates:
- The sprite image on the canvas
- The node's color indicator
- The default power demand value

#### PWR_LOAD_KW (Power Demand Slider)
A slider ranging from **−2.00** (heavy generation) to **+2.00** (heavy consumption):

| Range | Meaning | LED Gauge |
|-------|---------|-----------|
| −2.00 to 0.00 | Node **generates** power | 🟢 Green segments |
| 0.00 | Neutral / no load | 🟡 Yellow segments |
| 0.00 to +2.00 | Node **consumes** power | 🔴 Red segments |

The current value is displayed in orange text. A **segmented LED gauge** below the slider provides a visual bar-graph representation with 10 color-coded segments.

Moving the slider immediately updates the simulation — voltages recalculate in real time.

#### LOCAL_VOLTAGE (Voltage Display)
Shows the node's current voltage with a **segmented LED gauge**:
- **Orange/Red segments** → Low voltage (< 0.5V) — warning
- **Yellow segments** → Moderate voltage (0.5V – 0.8V)
- **Green segments** → Healthy voltage (> 0.8V)

The exact voltage value is displayed as text (e.g., `1.0500 V`).

#### [DECONSTRUCT_ENTITY] Button
A red-bordered button at the bottom that **deletes the selected node** and all its connections. This cannot be undone.

### RADAR_LOG

Below the Entity Inspector, the **RADAR_LOG** lists every node in the grid with:
- A color-coded dot matching the node type
- The node's label (e.g., "Generator 1")
- Current voltage reading (e.g., "1.0v")

Clicking any entry selects that node and populates the Entity Inspector.

---

## 6. Understanding the Stability Engine

The app runs a **Gauss-Seidel iterative solver** at **10 Hz** (every 100ms) to simulate power flow across the grid.

### How It Works

For each node, every tick the solver computes:

```
V_new = (Σ V_neighbors / neighbor_count) − powerDemand × 0.1
```

A **damping factor of 0.4** is applied to prevent oscillation:

```
V_final = V_old + 0.4 × (V_new − V_old)
```

### Status Indicators

| Status | Toolbar Badge | Meaning |
|--------|---------------|---------|
| **🟢 SYS_STABLE** | Green with solid dot | All voltage changes per tick < 0.001 — grid has converged |
| **🟡 CALCULATING** | Yellow with pulsing dot | Voltages are still changing — solver is converging |

The grid enters **CALCULATING** whenever you:
- Add or remove a node
- Create or delete a connection
- Change a node's power demand
- Activate Chaos Mode

It returns to **SYS_STABLE** once the solver converges.

---

## 7. Chaos Mode (Overload Test)

Chaos Mode is a **stress-testing tool** that randomly spikes node power demands to test grid resilience.

### Activating

Click the **INIT_OVERLOAD_TEST** button under NETWORK_ROUTING. When active:

- The button turns orange and reads **[OVERLOAD_ACTIVE_ABORT]** with a pulsing glow animation
- An **⚠️ OVERLOAD_TEST** badge appears in the toolbar (orange, flashing)
- Every **800 milliseconds**, a random node's power demand is set to a random spike value (biased toward positive/high-load spikes)
- The grid status will fluctuate between CALCULATING and SYS_STABLE
- Wire colors may shift to red/flashing as overloads occur

![Chaos mode active — OVERLOAD_ACTIVE_ABORT button in orange, OVERLOAD_TEST badge in toolbar](docs/screenshots/chaos_mode.png)

### Deactivating

Click the button again to stop the random spikes. Node demands freeze at their last spiked values — the grid will then settle to a new equilibrium.

> **Caution:** Chaos Mode overwrites node power demands with random values. There is no undo — if you had specific demand values set, you'll need to re-adjust them manually after stopping.

---

## 8. Dataset Import & Playback

The **[DAT] LOGS** tab provides a complete dataset playback engine for simulating real power grid data through the visualizer.

### Uploading a Dataset

Switch to the **[DAT] LOGS** tab to see the upload interface:

![Dataset upload panel — drag-and-drop zone, Load Sample Dataset button, auto-setup checkbox](docs/screenshots/dataset_upload.png)

**Three ways to load data:**

1. **Drag and drop** a CSV file onto the dashed dropzone
2. **Click the dropzone** to open a file browser
3. **Click "📊 LOAD SAMPLE DATASET"** to load the bundled 60,000-row sample dataset

#### CSV Format Requirements

The dataset should contain columns for power values and stability classification:

| Column | Type | Description |
|--------|------|-------------|
| `tau1` – `tau4` | Float | Reaction time parameters |
| `p1` – `p4` | Float | Power demand values for each node |
| `g1` – `g4` | Float | Price elasticity coefficients |
| `stab` | Float | Stability score (numerical) |
| `stabf` | String | Stability label: `"stable"` or `"unstable"` |

#### Auto-Setup Grid

When the **"Auto-setup 4-node grid from dataset"** checkbox is enabled (default: on), loading a dataset will:

1. Clear any existing nodes
2. Create 4 nodes: 1 Generator (p1) + 3 Consumers (p2, p3, p4)
3. Connect them in a fully-meshed topology (star + ring = 6 connections)
4. Apply the first row's power values to the grid

### Playback Controls

After loading a dataset, the panel transforms to show comprehensive playback controls:

![Dataset loaded — file info, stability bar, playback controls, speed selector, current row data](docs/screenshots/dataset_loaded.png)

#### File Info Bar
- Filename and row count displayed in green
- **✕ button** to clear dataset and return to upload view

#### Stability Bar
A color-coded bar showing the overall dataset breakdown:
- **Green segment** = Stable rows (with count)
- **Red/Pink segment** = Unstable rows (with count)

#### Transport Controls

| Button | Action |
|--------|--------|
| **⏮** | Reset to Row 1 |
| **▶** | Start automatic playback (iterates through rows applying power values to the grid) |
| **⏸** | Pause playback (appears when playing) |
| **⏭** | Step forward one row |

#### Progress Bar
Shows current position in the dataset (e.g., "Row 1" / "60,000") with a green fill bar.

#### Speed Selector
Four preset playback speeds:

| Button | Speed | Use Case |
|--------|-------|----------|
| **0.5s** | 500ms per row | Slow observation |
| **0.2s** | 200ms per row | Default — balanced |
| **100ms** | 100ms per row | Fast scan |
| **50ms** | 50ms per row | Rapid playback |

The active speed is highlighted in green. Changing speed during playback automatically restarts the timer.

#### Current Row Display
Shows the currently applied row's data:
- **Stability badge** — 🟢 STABLE (green border) or 🔴 UNSTABLE (red border) with numerical stability score
- **P1–P4 data grid** — Four cells showing each node's power value, color-coded:
  - **Orange** = positive (consuming)
  - **Green** = negative (generating)

#### Live Trend Sparklines
After playback begins, **sparkline micro-charts** appear showing the last 80 data points for:
- **P1 (Generator)** — orange line
- **P2 (Consumer)** — green line
- **P3 (Consumer)** — blue line
- **P4 (Consumer)** — purple line
- **Stability Score** — color changes based on stability (green = stable, red = unstable)

Each sparkline shows a trailing dot and the current numerical value.

---

## 9. Interacting with the Graph Canvas

### Navigation

| Action | How |
|--------|-----|
| **Pan** | Click and drag on empty canvas space |
| **Zoom** | Scroll wheel up/down |
| **Select node** | Click on a node |
| **Drag node** | Click and drag a node to reposition it |

### Node Pinning

When you drag a node to a new position, it becomes **pinned** (fixed) at that location. The force simulation will no longer move it automatically — other nodes will arrange themselves around it.

### Visual Node Guide

Nodes are rendered as **sprite images** loaded from PNG files:

| Type | Sprite | Color Indicator |
|------|--------|-----------------|
| Generator | Industrial power plant sprite | 🟠 Orange (`#ff6b35`) |
| Substation | Electrical substation sprite | 🟡 Yellow (`#ffd166`) |
| Consumer | Building/load center sprite | 🟢 Green (`#06d6a0`) |
| Solar Farm | Uses generator sprite | 🔵 Blue (`#118ab2`) |
| Wind Turbine | Uses generator sprite | 🟣 Purple (`#8338ec`) |

Each node displays:
- A **bracketed ID number** below the sprite (e.g., `[1]`, `[2]`)
- A **selection glow** — white border when selected, green border when target of a wire connection

### Wire Visuals

- Wires are drawn as **quadratic Bézier curves** with a 20% distance sag
- **Color coding** indicates flow state (grey = idle, green = stable, red = overloaded)
- Overloaded wires **flash** and have a **red glow shadow** effect

---

## 10. Node Types Reference

| Type | Color | Default Demand | Typical Role |
|------|-------|----------------|--------------|
| **Generator** | 🟠 Orange | −0.50 (generates) | Base load power generation |
| **Substation** | 🟡 Yellow | +0.30 (consumes) | Power distribution / transformation |
| **Consumer** | 🟢 Green | +0.30 (consumes) | Residential / commercial loads |
| **Solar Farm** | 🔵 Blue | +0.30 (consumes) | Renewable generation (set demand to negative) |
| **Wind Turbine** | 🟣 Purple | +0.30 (consumes) | Renewable generation (set demand to negative) |

> **Tip:** For Solar Farm and Wind Turbine nodes, drag the PWR_LOAD_KW slider into the **negative range** to simulate them generating power, just like a Generator.

---

## 11. Tips & Best Practices

### Building a Realistic Grid

1. **Start with a Generator** — this provides the power source (negative demand)
2. **Add a Substation** — connect it to the Generator as a distribution hub
3. **Add Consumers** — connect them to the Substation
4. **Balance loads** — keep NET_LOAD close to 0 for a stable grid

### Experimenting with Stability

- Create a **star topology** (one central generator, many consumers) and raise consumer demands to see voltage droops
- Create a **ring topology** (nodes in a circle) to see how redundant connections improve stability
- Use **INIT_OVERLOAD_TEST** to observe how the grid recovers from random disturbances

### Using Dataset Playback

1. Switch to **[DAT] LOGS** and load the sample dataset
2. Let auto-setup create the 4-node mesh topology
3. Press ▶ to watch real power grid data animate through the simulation
4. Observe how **wire colors shift** between green and red as the data fluctuates
5. Watch the **sparkline trends** to identify patterns in P1–P4 power values
6. Use **Step Forward** (⏭) to examine individual rows in detail

### Interactive Tips

- All interactions are mouse-driven — no keyboard shortcuts
- The **CRT_SCAN** toggle in the top-left turns off scanline effects for clearer viewing
- Drag nodes to **pin** them in place and create custom layouts
- The graph uses **force-directed layout** with high friction (d3VelocityDecay = 0.4) for an industrial "sluggish machinery" feel

---

## 12. Technical Reference

### Gauss-Seidel Algorithm

The solver runs at **10 Hz** (100ms intervals) using `setInterval`. For each node `i`:

```
V_i(new) = V_i(old) + damping × (V_target - V_i(old))
```

Where:
```
V_target = (Σ V_neighbors) / neighbor_count - powerDemand × 0.1
damping  = 0.4
```

**Convergence criterion**: `max(|V_new - V_old|) < 0.001` across all nodes.

### Isolated Nodes

Nodes with no connections decay toward: `V = 1.0 - powerDemand × 0.1`

### Wire Rendering

Wires use quadratic Bézier curves with a control point at:
```
cx = (src.x + tgt.x) / 2
cy = (src.y + tgt.y) / 2 + distance × 0.2   // 20% sag
```

Wire color thresholds:
```
ΔV < 0.01  → Grey (#444444)     — Idle
ΔV < 0.30  → Green (#47a047)    — Stable flow
ΔV > 0.30  → Red/Orange flash   — Overloaded (250ms toggle)
```

### Chaos Mode Spike Algorithm

Every 800ms, a random node receives:
```
spike = (random() - 0.3) × 2.5   // Range: -0.75 to +1.75, biased positive
```

### Dataset Playback Engine

The playback engine maps CSV columns to grid nodes:
- `p1` → Node 1 (Generator) power demand
- `p2` → Node 2 (Consumer) power demand
- `p3` → Node 3 (Consumer) power demand
- `p4` → Node 4 (Consumer) power demand

History buffer retains the **last 80 rows** for sparkline rendering. Sparklines dynamically scale their Y-axis to the min/max of the visible window.

### Technology Stack

| Component | Technology |
|-----------|------------|
| **Framework** | React 19 |
| **Build** | Vite 8 |
| **Styling** | Tailwind CSS v4 + custom CSS |
| **Graph** | react-force-graph-2d |
| **State** | Zustand 5 |

---

> **SmartGrid Visualizer** v2.0 — Built with React, Vite, Tailwind CSS v4, react-force-graph-2d, and Zustand
