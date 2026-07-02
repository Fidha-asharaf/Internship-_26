# Clock Tree Synthesis (CTS)

Clock Tree Synthesis — clock buffer insertion and balancing. Contains CTS scripts, logs, skew/latency reports, and clock-tree DEF.

- `scripts/`  — run scripts for this stage
- `logs/`     — tool run logs
- `reports/`  — QoR / timing / power / DRC reports
- `outputs/`  — generated netlist / DEF / GDS artifacts

# TOOL USED: INNOVUS

## What it does
Builds a balanced tree of clock buffers/inverters that distributes the clock signal from its
source to every flip-flop in the design, aiming for all flip-flops to receive the clock edge at
nearly the same time.

## Why it matters
Every synchronous element in the design depends on the clock arriving predictably. If the clock
arrives at wildly different times at different flip-flops, the assumptions the whole timing
analysis was built on fall apart.

## What goes wrong if this stage is bad
- **Clock skew**: if the clock arrives at different flip-flops at very different times, data can
  arrive at a flip-flop before or after the clock edge it's supposed to be captured on — causing
  setup or hold violations.
- **Hold violations are especially dangerous**: unlike setup violations (which just mean the chip
  runs slower than intended), hold violations mean the chip can malfunction at *any* clock speed,
  including very slow ones. This is one of the few DEF-level physical design bugs that a slower
  clock cannot fix.
- **Excess clock power**: clock nets toggle every cycle, so an inefficient clock tree can dominate
  total chip power — in our power report, clock power alone is ~16% of total power despite driving
  no logic itself.

## How to check it's correct
- **Skew report**: check the reported clock skew is within the design's tolerance (typically a
  small fraction of the clock period).
- **Latency report**: check clock insertion delay is reasonable and consistent.
- **Post-CTS timing report**: re-check setup *and* hold timing — CTS is the stage where hold
  violations are most likely to appear or get fixed.