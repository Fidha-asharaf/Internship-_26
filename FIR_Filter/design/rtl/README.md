# RTL Source

- `d_ff.v`       — 4-bit D flip-flop used to build the delay chain
- `fir_filter.v` — top module (`fir_filter`): multiply-delay-accumulate FIR datapath

# RTL — FIR Filter Logic

This folder contains the RTL for a 4-tap FIR (Finite Impulse Response) filter.

- `fir_filter.v` — top module implementing the filter
- `d_ff.v` — 4-bit D flip-flop, used as the building block for the delay chain

## What a FIR filter does

A FIR filter produces each output sample as a weighted sum of the *current* input and a few
*past* inputs. For this design, with 4 taps and coefficients `h0=1, h1=2, h2=3, h3=4`:


`x[n-1]`, `x[n-2]`, `x[n-3]` are just the input value delayed by 1, 2, and 3 clock cycles.

## How the RTL implements this

**1. Delay chain (`d1`, `d2`, `d3`)**
Three `d_ff` instances are chained together, each one registering the previous stage's value on
every clock edge:

```verilog
d_ff d1(.d(x_in), ..., .q(q1));   // q1 = x[n-1]
d_ff d2(.d(q1),   ..., .q(q2));   // q2 = x[n-2]
d_ff d3(.d(q2),   ..., .q(q3));   // q3 = x[n-3]
```

So at any given clock, `x_in` is the current sample, and `q1`, `q2`, `q3` hold the last three
samples — exactly the `x[n-1]`, `x[n-2]`, `x[n-3]` terms the FIR equation needs.

**2. Multipliers (`m0`–`m3`)**
Each delayed value is multiplied by its corresponding coefficient:

```verilog
assign m0 = x_in * h0;   // 1 · x[n]
assign m1 = q1   * h1;   // 2 · x[n-1]
assign m2 = q2   * h2;   // 3 · x[n-2]
assign m3 = q3   * h3;   // 4 · x[n-3]
```

**3. Accumulator (`sum`)**
The four weighted terms are added together combinationally:

```verilog
always @(*) begin
    sum = 8'd0;
    sum = sum + m0;
    sum = sum + m1;
    sum = sum + m2;
    sum = sum + m3;
end
```

This gives `sum = m0 + m1 + m2 + m3`, which is the full FIR equation.

**4. Output register**
`sum` is registered into `y_out` on the next clock edge (with synchronous reset), so the output
updates once per clock cycle:

```verilog
always @ (posedge clk) begin
    if (rst)
        y_out <= 8'd0;
    else
        y_out <= sum;
end
```

## ⚠️ A quirk worth knowing about

The module also computes `y0`, `y1`, `y2`, `y3` using conditional comparisons
(e.g. `y0 = (x_in > q1) ? m0 : 8'd0`). **These wires are never actually used** — the accumulator
adds `m0`–`m3` directly, not `y0`–`y3`. This block of logic is effectively dead code: it doesn't
affect `y_out` at all. It's harmless (synthesis tools will likely optimize it away), but if you're
reading the code expecting those comparisons to gate the sum, they don't — worth cleaning up or
removing if you revise the design.

## Latency

Because `x[n-1]`, `x[n-2]`, `x[n-3]` come from registered flip-flops and `y_out` is itself
registered, there's a pipeline delay between when a sample enters the filter and when its full
contribution appears at the output — visible in the simulation waveform
(`report/screenshots/simulation_waveform.jpg`) as the first few output values ramping up before
settling into the steady-state pattern.