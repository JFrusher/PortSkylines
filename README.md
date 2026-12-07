<div align="center">

<img src="docs/media/hero.gif" alt="An endgame port: six berths of STS cranes working ships, rows of RTG yard blocks and roads, seen from above as the camera turns" width="100%">

# PORT SKYLINES

### Design a container terminal on a 4 m grid, then watch every box move through it.

A port builder in the spirit of the city builders. You lay out berths, roads, gates and yard blocks, and a simulation moves each container by crane, tractor, yard machine, lorry, train and barge. Your throughput is whatever your layout earns.

[![CI](https://github.com/JFrusher/PortSkylines/actions/workflows/ci.yml/badge.svg)](https://github.com/JFrusher/PortSkylines/actions/workflows/ci.yml)
[![Godot 4.7.2](https://img.shields.io/badge/Godot-4.7.2-478cbf?logo=godotengine&logoColor=white)](https://godotengine.org/download)
[![Platform](https://img.shields.io/badge/platform-Windows-0078d4?logo=windows&logoColor=white)](#get-the-game)
[![Price](https://img.shields.io/badge/price-free-2ea043)](#get-the-game)
[![Status](https://img.shields.io/badge/status-in%20development-f0883e)](#roadmap)

**[Get the game](#get-the-game)** · **[About](#about-this-game)** · **[Features](#key-features)** · **[Screenshots](#screenshots)** · **[Coming soon](#coming-soon)** · **[Develop](#for-developers)**

</div>

---

## About this game

A box comes off a ship, rides a tractor to a yard block, waits out its dwell time, then leaves by lorry, train or barge. Late ships cost you reputation. A jammed gate backs lorries onto the public road. A buried box means a crane has to dig for it.

Nothing in the game is faked. A fixed-tick, deterministic simulation moves every container as a timed job, so the same commands always build the same port. The endgame port has six berths and holds 20,000 boxes in its yards, and when it jams you can see where.

You start with $20,000, one berth and a guided first ship, and you can grow into a hub that takes Neopanamax ships.

> [!NOTE]
> Port Skylines is in active development and free to play. Features under **Coming soon** are planned and not in the build yet. The [roadmap](#roadmap) shows what is done.

---

## Key features

<table>
<tr>
<td width="50%" valign="top">

### Build on a 4 m grid
Click a **berth** onto the coast: feeder (200 m), Panamax (300 m) or Neopanamax (400 m). Each brings its own road and marked **crane spots**. Draw roads from the highway, then drag **gates** and **yard blocks** out along them.

<img src="docs/media/build.gif" alt="Two feeder berths placed on the coast, a road from the highway, a gate and yard blocks dragged out, and STS cranes placed on the crane spots" width="100%">

</td>
<td width="50%" valign="top">

### Work ships at true scale
**STS cranes** stand on 30.5 m rails and reach across the widest ship their kind serves. Deck stacks are drawn box by box, as many rows across as the ship class carries. Tractors shuttle each box to a handover slot.

<img src="docs/media/ship.gif" alt="A Panamax alongside its berth with three STS cranes working its deck of containers while tractors wait below" width="100%">

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Take trucks off the road with rail
**RMG rail yards** load and unload trains at their sidings. Trains run to a timetable, book the level crossings they cover, and take the imports booked to rail. A **rail discount** shifts each line's modal split.

<img src="docs/media/rail.gif" alt="A rail-mounted gantry over its yard block loading containers onto a train standing at the siding" width="100%">

</td>
<td width="50%" valign="top">

### Run it as a business
Lines offer **weekly services** for berth windows, and you plan the week berth by berth with clashes in red. Every dollar goes through the **ledger**, and **money per crane move** shows income and cost by line and by terminal.

<img src="docs/media/panels.png" alt="Four panels: the Contracts week by berth, Finance per move, Quay and Power with reefer plugs, and a yard block's roles in Inspect" width="100%">

</td>
</tr>
</table>

### Everything else in the simulation

| | |
|:--|:--|
| 🚛 **Living traffic** | Lanes on 0°, 45° and 90° roads, junctions that form by themselves, and gate queues that back up onto the public road |
| 🏗️ **A real yard** | Reach stackers, RTGs and RMGs stack to their own heights, dig out buried boxes and work handover slots in turn |
| 🚧 **Gates that matter** | Manual, OCR and automated gate levels, one-way or two-way, with check-in times from real data |
| 📜 **Three shipping lines** | Liveries, reputation, berth windows, late calls and cancellations |
| 🌍 **A hinterland** | Every box has an off-map origin or destination, by road, rail or barge, with demand that grows with each milestone |
| ❄️ **Reefers** | Plugged-in blocks drawing 4 kW (7 kW on hot days), billed on the day's peak, fined when left unplugged |
| ☣️ **Special cargo** | Rush imports fined when late; dangerous goods only in their own blocks, kept apart from the rest |
| 🔀 **Transhipment** | Boxes go on from big ships to feeders and back inside a connection window, at a lower move price |
| 🛶 **Barges** | Barges come down the river from inland, berth at barge berths and take imports off road and rail alike |
| 🚜 **Straddle carriers** | A straddle block stacks three high and drives its own boxes to the quay, so it needs no tractors |
| 🌊 **Natural coasts and ship lanes** | Anchorage, pilots, tugs and ultra-large ships, gated by channel depth, berth length and crane outreach. Dredge to go deeper |
| ⚓ **Harbour life** | Tides, wind, breakdowns and a workshop, fire crews, customs, AGVs, a night and day cycle, and the town next door |
| 💰 **A full economy** | Move prices, storage fees past free days, upkeep by terminal, loans, a bailout and an end-of-year scoreboard |
| ⚙️ **Policies and rules** | Gate hours, night shifts, lorry appointments, dual cycling, and per-block rules for what each yard block accepts |
| 💾 **Saves that last** | Versioned save files that migrate every older version |

---

## Screenshots

<table>
<tr>
<td width="50%"><img src="docs/media/showcase_port.png" alt="The showcase port: berths with cranes on the left, rows of yard blocks, roads and the HUD with money, KPIs and toolbar" width="100%"></td>
<td width="50%"><img src="docs/ui-audit/after/05_contracts.png" alt="The Contracts panel showing the week planned berth by berth, with line reputation and a feeder offer" width="100%"></td>
</tr>
<tr>
<td width="50%"><img src="docs/ui-audit/after/11_traffic_view.png" alt="The Traffic details panel showing tractors, lorries, waiting vehicles and road segments over a feeder berth" width="100%"></td>
<td width="50%"><img src="docs/media/m8_cranes_after.png" alt="STS cranes at a berth" width="100%"></td>
</tr>
</table>

---

## How a box moves

```mermaid
flowchart LR
    Ship([Ship at berth]) -->|STS crane| Tractor
    Tractor -->|handover slot| Yard[(Yard block)]
    Yard -->|RTG / reach stacker| Lorry
    Yard -->|RMG| Train([Train])
    Lorry -->|gate check-out| Highway([Highway])
    Highway -->|gate check-in| Export[(Export block)]
    Export -->|tractor| Ship
    classDef sea fill:#1f6feb,stroke:#1f6feb,color:#fff
    classDef land fill:#2ea043,stroke:#2ea043,color:#fff
    class Ship,Train sea
    class Highway land
```

Imports leave the ship by **STS crane** onto a **tractor**, which hands them over at a **yard block** slot. They wait out their dwell time, then go by **lorry** through the gate or by **train** from an RMG siding. Exports run the same chain backwards.

---

## Progression

Milestones count the TEU moved across the quay. Each one unlocks new content and raises hinterland demand.

| Milestone | TEU | Unlocks |
|:--|--:|:--|
| ⚓ **Harbour** | 0 | Contracts with shipping lines · feeder services · reach stackers · the ledger |
| 🏗️ **Terminal** | 200 | Loans · RTG cranes · OCR gate portals |
| 🚢 **Gateway** | 600 | Land · dredging · Panamax services · automated gates · rail track and RMG yards |
| 🌐 **Hub** | 1,500 | Neopanamax services and berths · wide STS cranes |

A guided start walks you from your first berth to your first worked ship. **Creative mode** lifts the money limit.

---

## Coming soon

These are planned and designed, and not in the build yet. Follow along in the [roadmap](#roadmap).

| | Feature | What it will be |
|:-:|:--|:--|
| 🛣️ | **Roads like Cities: Skylines** | Curved roads, rail and ship lanes at any angle, freeform drawing, snapping and guides, areas that bend along the road |
| 🌪️ | **Events and disruption** | Strikes, external congestion, and recovery you have to plan for, with each event type switchable off |
| 📋 | **Regulations** | Shore-power deadlines and emissions rules that cost you contracts if your berths have not kept up |
| 🤝 | **Decisions with consequences** | Negotiated contracts, lines competing for the same berth windows, exclusive deals, and a rival port bidding for your customers |
| 🤖 | **Automation** | Automated stacking cranes with a real ramp-up penalty, power and data networks, and a port that runs a game month without you |
| 🧩 | **Mods** | Add ships, lines and equipment with plain JSON files. No scripts, so mods cannot run code |
| 🎛️ | **Sandbox and settings** | Choose your map, money, events and seed. Keybinds, UI scale, colour-blind palette, graphics quality and autosave slots |
| 🌐 | **Languages and accessibility** | Translatable text and screen reader support for menus |
| 🏙️ | **After 1.0** | The city behind the port, a campaign, Steam Workshop and script mods |

---

## Get the game

Port Skylines is free. You can run it from the source today, and a Windows release arrives at 1.0.

**Run from source:** install **[Godot 4.7.2](https://godotengine.org/download)** (the standard build, not .NET), open `project.godot` and press <kbd>F5</kbd>.

| Input | Action |
|:--|:--|
| <kbd>Left click</kbd> / drag | Place a berth, draw a road, drag an area along a road, place a crane, bulldoze |
| <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> / arrow keys | Pan |
| <kbd>Q</kbd> / <kbd>E</kbd> | Rotate |
| Mouse wheel | Zoom |
| <kbd>1</kbd> to <kbd>8</kbd> | Roads, Quay, Cranes, Yard, Gate, Land, Bulldoze, Inspect |
| <kbd>Esc</kbd> | Game menu; also stops following a box |

> [!TIP]
> Want to see everything at once? In a debug run from the editor, **Menu → Mega port (debug)** loads the big port with every milestone reached and the yards full. **Menu → Showcase port (debug)** loads a smaller, dense port with one of nearly every part.

### System requirements

| | Target |
|:--|:--|
| **OS** | Windows 10 or later |
| **Graphics** | GTX 1660-class GPU |
| **Goal** | 60 fps at 1080p with the endgame port. Not met yet: the sim tick at that load is 32 ms on a 2.1 GHz cloud CPU. See [docs/perf.md](docs/perf.md) |

### Windows build

Every pushed tag makes CI build `PortSkylines-<tag>-windows.zip` as a workflow artifact. For a build with baked shaders, export from the Godot editor on a machine with a GPU:

```bash
godot --export-release "Windows" build/windows/PortSkylines.exe
```

---

## Roadmap

| | Phase | Status |
|:-:|:--|:--|
| ✅ | [M1 Foundations](docs/phases/m01-foundations.md): fixed ticks, versioned saves, data-driven content | Done |
| ✅ | [M2 A real terminal loop](docs/phases/m02-terminal-loop.md): berth windows, crane rates, yard, gate | Done |
| ✅ | [M3 Contracts, economy and progression](docs/phases/m03-economy-progression.md) | Done |
| ✅ | [M4 Vertical slice and art](docs/phases/m04-vertical-slice.md) | Done |
| ✅ | [M5 Roads and areas](docs/phases/m05-roads-and-areas.md): the 4 m grid, lanes and terminals | Done |
| 🟧 | [M6 Scale and on-dock rail](docs/phases/m06-scale-and-rail.md): endgame scale, rail, reefers, Neopanamax | Features in; performance target open |
| ✅ | [M7 Cost routing](docs/phases/m07-cost-routing.md): congestion routing, turn lanes, signals, painted terminals | Done |
| ✅ | [M8 The whole port](docs/phases/m08-whole-port.md): natural coasts, ship lanes, anchorage, pilots, tugs, ULCV | Done |
| ✅ | [M9 Barge and feeder transhipment](docs/phases/m09-barge-and-feeder.md) | Done |
| ⬜ | [M10 Roads like Cities: Skylines](docs/phases/m10-curved-roads.md) | Planned |
| ✅ | [M11 Harbour life](docs/phases/m11-harbour-life.md): services, tides, wind, breakdowns, fire, customs, AGVs, the town, scenarios | Done |
| ⬜ | [M12 Events and regulations](docs/phases/m12-events.md) | Planned |
| 🟧 | [M13 Policies, rules and automation](docs/phases/m13-automation.md) | In progress |
| ⬜ | [M14 Release 1.0 on Windows](docs/phases/m14-release.md) | Planned |

The research behind the plan, from rivals to real terminal maths, is in [docs/ROADMAP.md](docs/ROADMAP.md).

---

## For developers

The sim is plain typed GDScript with no engine nodes. It changes only through `PortSim.apply(command)` and `PortSim.tick()`, and the view only reads it. That keeps it deterministic: a replay test checks that the same command log gives the same state hash at 1, 3 and 6 ticks a frame.

```mermaid
flowchart LR
    Input([Mouse & keys]) --> Main[main.gd]
    Main -->|commands| Sim[PortSim]
    Main -->|tick| Sim
    Data[(data/base/*.json)] --> Sim
    Sim -.->|read only| View[WorldView]
    Sim -.->|read only| HUD[Hud]
    Sim <-->|versioned| Saves[(SaveFile)]
```

**Tests**

```bash
godot --headless --import
for t in tests/test_*.gd; do timeout 300 godot --headless --script "res://$t"; done
```

Each test prints `tests: N failure(s)` and exits non-zero on failure, and CI also fails on any `SCRIPT ERROR` or `ERROR` line. See [tests/README.md](tests/README.md).

**Content.** Every tunable number lives in `data/base/*.json`. The loader checks each key's type and fails with the file and key named. All keys are in [docs/content.md](docs/content.md).

<details>
<summary><b>Project layout</b></summary>

<br>

| Path | Role |
|:--|:--|
| `art/`, `assets/` | Blender sources (Git LFS) and the `.glb` models exported from them; see `art/README.md` |
| `data/base/*.json` | Every tunable number; keys in `docs/content.md` |
| `scripts/sim/port_sim.gd` | The sim's state: money, ships, cranes, boxes, vehicles, trains, land, upkeep and KPIs |
| `scripts/sim/area_flow.gd` | Ships at berths, cranes, tractors and lorries moving boxes by slots and machine jobs |
| `scripts/sim/rail_flow.gd`, `train.gd` | Trains on their timetable, RMG sidings and level crossings |
| `scripts/sim/road_net.gd`, `lane_network.gd`, `traffic.gd`, `drive.gd` | Roads and track as curves, the lane network over them, and vehicles driving it |
| `scripts/sim/areas.gd`, `area_layout.gd` | Areas dragged along roads, grouped into terminals, and how each lays itself out |
| `scripts/sim/handovers.gd`, `machines.gd`, `area_stacks.gd` | Handover slots, yard machines' jobs and the stacks in yard blocks |
| `scripts/sim/contracts.gd`, `ledger.gd`, `finance.gd` | Lines and services, the books, loans and the bailout |
| `scripts/sim/content.gd`, `save_file.gd` | Loading and checking the data; versioned saves and their migrations |
| `scripts/world_view.gd` | Draws the sim in 3D with MultiMeshes; reads it, never changes it |
| `scripts/hud.gd`, `hud_details.gd`, `inspect.gd`, `guide.gd` | Toolbar, panels, Inspect and the guided start |
| `scripts/main.gd` | Wires them together and turns frame time into ticks and clicks into commands |
| `bench/` | The sim bench, the endgame port and save, and the profiler |

</details>

---

<div align="center">
<sub>Built with <a href="https://godotengine.org">Godot</a>. GIFs and screenshots are captured from the game itself.</sub>
</div>
