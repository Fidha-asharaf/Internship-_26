# Team 11 — FIR Filter: RTL to GDSII Physical Design Project

A Finite Impulse Response (FIR) filter (top module `filter_main`) taken from Verilog RTL through the
complete RTL-to-GDSII flow — synthesis, floorplan, powerplan, placement, CTS, routing, and signoff —
on the SCL 180nm PDK using Cadence tools (Xcelium, Genus, Innovus, Virtuoso). Completed as part of the
14-Day Summer Internship on Digital IC Design using Cadence Tools, organized by IEEE CSS Kerala
Chapter at Model Engineering College, Thrikkakara.

## 📁 Repository Structure

```
.
├── design/                # All source design files
│   ├── rtl/                # Verilog / SystemVerilog source
│   ├── testbench/           # Testbenches
│   └── constraints/         # SDC / timing constraints
├── inputs/                 # Project input files (lib, lef, def, config, etc.)
├── flow/                    # Implementation flow, one folder per stage
│   ├── 01_synthesis/
│   ├── 02_floorplan/
│   ├── 03_powerplan/
│   ├── 04_placement/
│   ├── 05_cts/
│   ├── 06_routing/
│   └── 07_simulation/
│       each stage contains: scripts/ logs/ reports/ outputs/
└── report/                  # Final project report
    ├── TEAM_1.md             (or TEAM_1.pdf)
    └── screenshots/
```

## 🧩 Design

| Item              | Details                          |
|--------------------|-----------------------------------|
| Design name        | FIR Filter (`filter_main`)        |
| Technology / PDK    | SCL 180nm                         |
| Tools used          | Cadence Xcelium (simulation), Genus (synthesis), Innovus (physical design), Virtuoso (physical verification) |
| Clock period (capture edge) | 30,000 ps                 |
| Cell count / area   | 72 cells / 21,884.638 (library units) |
| Total power         | ≈1.94 mW                          |

## Outputs from each stage

| Stage         | Folder                  | Key outputs                          |
|----------------|--------------------------|----------------------------------------|
| Synthesis      | `flow/01_synthesis`      | Gate-level netlist, synthesis reports  |
| Floorplan      | `flow/02_floorplan`      | Floorplan DEF, utilization reports     |
| Powerplan      | `flow/03_powerplan`      | Power grid DEF, IR drop reports        |
| Placement      | `flow/04_placement`      | Placed DEF, placement congestion report|
| CTS            | `flow/05_cts`            | Clock tree DEF, skew/latency reports   |
| Routing        | `flow/06_routing`        | Routed DEF/GDS, DRC report             |
| Simulation     | `flow/07_simulation`     | Waveforms, functional/timing sim logs  |

## 📸 Project Snapshots

**4-Tap FIR Filter — Block Diagram**
![Block diagram](report/screenshots/design_flow.jpg)

**Floorplan**
![Floorplan](report/screenshots/floorplan_1.jpg)

**Power Plan**
![Power plan](report/screenshots/powerplan.jpg)

**Signoff**
![Signoff](report/screenshots/signoff.jpg)

## Tools Used

- Functional verification: Cadence Xcelium
- Logic synthesis: Cadence Genus
- Physical design (floorplan → signoff): Cadence Innovus
- Physical verification: Cadence Virtuoso

Run scripts and tool logs are not included in this repository.

## 📄 Report

The final write-up is in [`report/TEAM_1.md`](report/TEAM_1.md) (export to PDF as `TEAM_1.pdf`
before submission). It covers project overview, methodology, results with screenshots, and
individual team member contributions.

## 👥 Team

| Name | College | Role / Contribution |
|------|---------|----------------------|
| Fidha Fathima M A | Albertian Institute of Science and Technology, Kochi | RTL design, verification, physical design flow (synthesis → signoff) |
| Ananya Varghese | Sahrdaya College of Engineering and Technology | RTL design, verification, physical design flow (synthesis → signoff) |
| Megha Murphy Reghunath | Model Engineering College, Thrikkakara | RTL design, verification, physical design flow (synthesis → signoff) |

**Mentors:** Sreenivas S Pai, Anjaly Joseph T
**Resource Person :** Jagadeesh Kumar P


## 📜 License

Academic project — no license applies.
