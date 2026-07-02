# PLACEMENT

Standard cell placement and optimization. Contains placement scripts, logs, congestion/timing reports, and placed DEF.
 **TOOL USED: INNOVUS**

## What it does
Takes every standard cell from the synthesized netlist and assigns it a physical (x, y) location
inside the core area defined by the floorplan, trying to minimize wire length and meet timing.

## Why it matters
Placement directly determines how far signals have to travel, which drives both timing (delay)
and power (switching capacitance). A placement tool optimizes this automatically, but it can only
do as well as the floorplan and constraints it's given.

## What goes wrong if this stage is bad
- **Timing violations**: cells on a critical timing path placed far apart increase wire delay,
  potentially breaking the clock period the netlist was synthesized to meet.
- **Congestion**: if cells are packed too densely in one area, there may not be enough routing
  space left, causing routing to fail or leave DRC violations.
- **Excess power**: longer wires between cells increase switching capacitance, increasing power
  consumption.

## What goes wrong if this stage is bad, and how it cascades
Since CTS builds a clock tree on top of the placed cells, and routing connects the placed cells
exactly where they sit, a bad placement makes both of those stages harder or impossible to close
cleanly — this is often where a bad floorplan (Stage 2) shows its real consequences.

## How to check it's correct
- **Placement congestion report**: flags areas where routing demand exceeds available routing
  resources.
- **Timing report post-placement**: check slack hasn't gone negative compared to post-synthesis
  timing.
- **Visual inspection**: cells should be reasonably evenly distributed, without dense clumps or
  large empty gaps, unless intentionally reserved (e.g. for macros).