# POWERPLAN

Power grid (VDD/VSS rings, straps, rails) generation. Contains powerplan scripts, logs, IR-drop reports, and power-grid DEF.

**TOOL USED:INNOVUS**



## What it does
Builds the power delivery network — rings and straps of VDD/VSS metal — that distributes power
from the pads to every standard cell in the core.

## Why it matters
Every gate in the design needs a reliable, low-resistance connection to power and ground. This
stage isn't "logic" — it's the electrical infrastructure everything else depends on to actually
function.

## What goes wrong if this stage is bad
- **IR drop**: if the power grid is too sparse or too thin, voltage sags across the chip, causing
  cells far from the pads to run slower or behave unreliably.
- **Electromigration failures**: undersized power straps can carry more current than they're
  rated for, degrading and failing over the chip's operating lifetime.
- **Ground bounce / noise**: poor grounding can inject noise into sensitive digital signals.
- **Placement/routing conflicts**: if power straps aren't planned before placement, they can block
  space needed for signal routing later.

## How to check it's correct
- **IR drop analysis**: run a power/IR-drop report (like `design_power.rpt` in
  `flow/01_synthesis/reports/`, though a full IR-drop analysis is normally power-domain-specific)
  and confirm voltage drop stays within the library's allowed tolerance.
- **Visual DRC on the grid**: check rings/straps connect properly with no gaps or shorts.
- **Power/ground pin connectivity check**: confirm every standard cell instance is actually tied
  to the power grid (no floating power pins).