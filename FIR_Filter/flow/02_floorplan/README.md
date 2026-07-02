# FLOORPLAN

Die/core area planning, I/O pin placement, macro placement. Contains floorplan scripts, logs, utilization/aspect-ratio reports, and floorplan DEF.

**TOOL USED:** INNOVUS

# Floorplan

## What it does
Defines the physical die/core area, places the I/O pads around the chip's edge (the pad ring),
and reserves space for the core logic inside it. This is the first stage where the design gets
physical dimensions.

## Why it matters
Floorplan decisions are the foundation everything else is built on top of. A bad floorplan can't
really be "fixed" later — placement, CTS, and routing all inherit its constraints and problems.

## What goes wrong if this stage is bad
- **Off-center or unbalanced logic placement**: as we saw in this project — an asymmetric pad-ring
  arrangement pulled the core logic off-center instead of centering it within the ring.
- **Routing congestion later**: if the core area is too small or badly shaped, routing may become
  impossible to complete cleanly, causing DRC violations downstream.
- **Wasted die area / cost**: an oversized floorplan wastes silicon (and money, at scale); an
  undersized one won't fit the logic at all.
- **I/O signal integrity issues**: poor pad placement can lengthen critical I/O paths and hurt timing.

## How to check it's correct
- **Visual inspection**: does the pad ring look symmetric, and is the core area centered as intended?
- **Utilization check**: core utilization (logic area ÷ core area) should be in a sane range
  (commonly 60-80%) — too high leaves no room for routing, too low wastes area.
- **Aspect ratio check**: extreme width-to-height ratios make placement and routing harder.
- **DRC on the floorplan**: confirm no overlaps between pads, core, and blockages before moving on.