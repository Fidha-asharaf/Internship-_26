# SYNTHESIS

RTL to gate-level netlist synthesis. Contains synthesis scripts, logs, area/timing/power reports, and the resulting gate-level netlist.

**TOOL USED: GENUS**

## What it does
Converts the RTL (Verilog) into a gate-level netlist made of actual standard cells from the
SCL 180nm library (AND/OR gates, flip-flops, muxes, etc.), guided by timing constraints (SDC).
This is where "code" becomes "logic gates" for the first time.

## Why it matters
Every later stage builds directly on this netlist. If synthesis produces a netlist that doesn't
match your RTL's intended behavior, or misses a timing constraint, that error carries forward
silently through floorplan, placement, CTS, and routing — and usually isn't caught until final
signoff or, worse, after fabrication.

## What goes wrong if this stage is bad
- **Functional mismatch**: synthesized netlist behaves differently from the RTL (e.g. due to
  unintended latches, incomplete case statements) — the chip will not do what you designed it to do.
- **Unmet timing**: if the netlist can't meet the clock period, downstream tools will struggle or
  fail to close timing, and the final chip may not run at the intended clock speed.
- **Bloated area**: poor synthesis settings can produce a netlist that's far larger than
  necessary, wasting die area and power.

## How to check it's correct
- **Gate-level simulation**: simulate the synthesized netlist with the same testbench used for
  RTL and confirm identical output (this catches synthesis/RTL mismatches).
- **Timing report**: check for negative slack (violations) — our `design_timing.rpt` shows
  positive slack (+18,015 ps), meaning timing was met on the reported path.
- **Area report**: sanity-check cell count and area are reasonable for the design's complexity
  (`design_area.rpt`: 72 cells, ~21,884 library units).
- **Formal equivalence check (LEC)**: tools can formally prove the netlist is logically equivalent
  to the RTL, which is more rigorous than simulation alone.