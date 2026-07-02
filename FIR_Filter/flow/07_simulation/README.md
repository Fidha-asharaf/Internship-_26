# SIMULATION

Functional and/or post-layout timing simulation. Contains simulation scripts, waveforms, and simulation logs.



## What it does
Runs the design's testbench against either the RTL (functional simulation) or the post-layout
netlist with real extracted delays (timing/gate-level simulation) to confirm it behaves correctly.

## Why it matters
Simulation is the primary way to catch *functional* bugs — cases where the design does the wrong
thing — as opposed to physical bugs like DRC violations. All the physical design work in this repo
is only meaningful if the underlying logic is actually correct.

## What goes wrong if this stage is skipped or done badly
- **Functional bugs ship silently**: a chip can pass every DRC, LVS, and timing check and still be
  functionally wrong if it was never properly simulated and verified against expected behavior.
- **False confidence from partial testing**: our testbench (`design/testbench/tb_fir_filter.v`)
  only exercises a handful of input values (1, 3, 5, 7, 4, 9, 12) — it demonstrates the filter
  works for those cases, but doesn't prove correctness for the full input space (e.g. edge cases
  like x_in = 15, or specific reset-timing scenarios).
- **Post-layout-only bugs**: some issues (like hold violations introduced by real routing delays)
  only show up in gate-level timing simulation, not RTL simulation — skipping this step can hide
  real silicon bugs.

## How to check it's correct
- **Compare expected vs. actual output**: manually compute `y[n] = 1·x[n] + 2·x[n-1] + 3·x[n-2] +
  4·x[n-3]` for the testbench's input sequence and confirm the waveform (`y_out`) matches — our
  waveform shows outputs like `6C` (hex) = 108 for the final input.
- **RTL vs. gate-level vs. post-layout simulation should all agree**: running the same testbench
  at each stage and getting identical results is strong evidence nothing was broken along the way.
- **Corner-case testing**: add test vectors for boundary values, back-to-back resets, and
  simultaneous input changes, not just a single "typical" sequence.