# Testbench

- `tb_fir_filter.v` — drives `x_in` with a sequence of test values on a 10ns clock and
  exercises reset, used for functional simulation in Cadence Xcelium.


# Testbench — FIR Filter

`tb_fir_filter.v` is a simple stimulus-driven testbench for `fir_filter`. It applies a fixed
sequence of inputs and lets you observe the output waveform — it does **not** automatically check
correctness (more on that below).

## What it does

**1. Instantiates the DUT (Device Under Test)**

```verilog
fir_filter DUT (
    .clk(clk), .rst(rst), .x_in(x_in), .y_out(y_out)
);
```

**2. Generates a clock**

```verilog
always #5 clk = ~clk;
```

Toggles `clk` every 5 time units → a 10ns period (100MHz), so `clk` value inverts at 5, 10, 15... ns.

**3. Applies reset, then a sequence of test inputs**

```verilog
clk = 0;
rst = 1;
x_in = 0;

#10 rst = 0;
x_in = 4'd1;  #10;
x_in = 4'd3;  #10;
x_in = 4'd5;  #10;
x_in = 4'd7;  #10;
x_in = 4'd4;  #10;
x_in = 4'd9;  #10;
x_in = 4'd12; #10;
#20;
$finish;
```

- Holds `rst = 1` for the first 10ns to clear all internal registers and the output.
- Releases reset, then feeds a new `x_in` value every clock cycle: 1, 3, 5, 7, 4, 9, 12.
- Waits 20ns after the last input (to let the pipeline flush through) before ending simulation.

## How to read the results

Because the filter has a 3-cycle delay chain, the output `y_out` at any given cycle depends on the
*current and previous 3* input samples — so the first couple of output values won't reflect the
full FIR equation yet (the delay registers are still filling up with zeros from reset). Once enough
samples have passed through, `y_out[n]` should equal: