# ROUTING

Global and detailed routing, DRC/LVS closure. Contains routing scripts, logs, DRC reports, and final routed DEF/GDS.



# Routing

## What it does
Connects every placed cell to every other cell it needs to talk to, using the actual metal layers
available in the SCL 180nm process — first coarse "global routing" to plan paths, then "detailed
routing" to lay down exact wire geometry.

## Why it matters
This is where the design becomes a literal, physical circuit. All the electrical connections
implied by the netlist have to actually exist as metal wires, without breaking any manufacturing
design rules.

## What goes wrong if this stage is bad
- **DRC violations**: wires too close together, wrong widths, or illegal overlaps — these must
  be fixed before the design can be manufactured. A chip cannot be fabricated with open DRC
  violations.
- **Unrouted nets ("opens")**: if the router can't find a legal path for a connection, that signal
  is simply missing on the chip — a hard functional failure.
- **Timing degradation**: real wire routes are rarely as short as the placement stage estimated,
  so timing can still slip here even if it looked fine after placement.
- **Crosstalk / signal integrity**: wires routed too close in parallel for too long can couple
  noise into each other.

## How to check it's correct
- **DRC (Design Rule Check)**: must come back completely clean — zero violations — before signoff.
- **LVS (Layout vs. Schematic)**: confirms the routed layout's connectivity exactly matches the
  netlist — catches opens, shorts, and missing connections.
- **Post-route timing (STA)**: final, most accurate timing check using real extracted wire
  parasitics — this is the number that actually matters for whether silicon will work at speed.