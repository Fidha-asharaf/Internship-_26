# Team 11 — Project Report

**Design:** Finite Impulse Response (FIR) Filter — ASIC Physical Design
**Programme:** 14-Day Summer Internship on Digital IC Design using Cadence Tools
**Organized by:** IEEE Circuits and Systems Society (CSS), Kerala Chapter
**Venue:** Model Engineering College, Thrikkakara
**Date:** June 2026

---

## 1. Project Overview

The objective of this project was to design and implement a **Finite Impulse Response (FIR) filter**
architecture in Verilog HDL and carry it through the complete **RTL-to-GDSII ASIC design flow** using
the **SCL 180nm PDK** and Cadence EDA tools.

- **Functionality verified:** multiplication, delay, and accumulation operations that combine to
  produce the filtered output signal.
- **Technology / PDK:** SCL 180nm
- **Tools used:**
  - Functional verification — Cadence Xcelium
  - Logic synthesis — Cadence Genus
  - Physical design (floorplan → signoff) — Cadence Innovus
  - Physical verification concepts (DRC, LVS) — Cadence Virtuoso

## 2. Design Methodology

The flow followed the standard digital ASIC path from RTL to a signed-off layout:

1. **RTL Design & Functional Verification** — the FIR filter (top module `filter_main`) was written
   in Verilog and functionally verified with a testbench in Cadence Xcelium.
2. **Logic Synthesis** — the RTL was synthesized to a gate-level netlist in Cadence Genus against the
   `tsl18fs120_scl` / `tsl18cio150` SCL 180nm libraries, producing the area, power, and timing reports
   below.
3. **Floorplanning** — die/core area and I/O pad-ring layout were defined.
4. **Power Planning** — the power grid (rings/straps) was generated in Innovus.
5. **Placement** — standard cells were placed and optimized.
6. **Clock Tree Synthesis (CTS)** — the clock tree was built and balanced.
7. **Routing** — global and detailed routing were performed to close the layout.
8. **Signoff** — final physical design checks were completed to close the flow.

**Key challenge — floorplanning:** the pad-ring arrangement was asymmetric, which pulled the logic
placement off-center rather than the intended centered layout. This was a useful lesson in how much
pad-ring planning and floorplan optimization matter early in the physical design flow, since the
choices made there constrain every later stage.

The internship also introduced Cadence Virtuoso and physical verification concepts such as DRC and
LVS, which strengthened understanding of the broader semiconductor design workflow beyond this
specific project.

## 3. Results

### 3.1 RTL — Verilog Top Module

`filter_main` is the top-level module implementing the FIR filter's multiply-delay-accumulate
datapath.

![RTL top module](screenshots/rtl_top_module.jpg)

### 3.2 Functional Simulation

Functional simulation in Cadence Xcelium confirming the filter's input/output waveform behavior.

![Simulation waveform](screenshots/simulation_waveform.jpg)

### 3.3 Synthesis — Gate-Level Schematic

Gate-level schematic of `filter_main` generated after synthesis, showing the delay flip-flops,
multiplier/adder logic, and output register stage.

![Synthesized schematic](screenshots/synthesized_netlist.jpg)

### 3.4 Synthesis Reports

**Area report** (Genus 21.14-s082_1, `tsl18cio150_max` worst-case corner):

| Metric | Value |
|---|---|
| Module | `filter_main` |
| Cell count | 72 |
| Cell area | 21,861.861 |
| Net area | 22.777 |
| **Total area** | **21,884.638** |
| Wireload mode | enclosed (35000, auto-selected) |

![Area report](screenshots/area_report.jpg)

**Timing report** — representative path, register `y_out_reg[0]` to output pad `y_out_pad[0]`:

| Metric | Value |
|---|---|
| Clock period (capture edge) | 30,000 ps |
| Data path delay | 4,985 ps |
| Required time | 26,000 ps |
| Arrival time | 7,985 ps |
| **Slack** | **+18,015 ps (MET)** |

The path meets timing with a comfortable positive slack, indicating the synthesized netlist satisfies
the output-delay constraint on this corner.

![Timing report](screenshots/timing_report.jpg)

**Power report** (total across `filter_main`):

| Category | Leakage (W) | Internal (W) | Switching (W) | Total (W) | % |
|---|---|---|---|---|---|
| Register | 1.574e-08 | 4.100e-05 | 1.940e-05 | 6.041e-05 | 3.12% |
| Logic | 2.179e-08 | 1.102e-05 | 6.197e-06 | 1.724e-05 | 0.89% |
| Clock | 0 | 0 | 3.095e-04 | 3.095e-04 | 15.98% |
| Pad | 5.495e-06 | 1.363e-03 | 1.811e-04 | 1.549e-03 | 80.01% |
| **Subtotal** | **5.532e-06** | **1.415e-03** | **5.162e-04** | **1.936e-03** | **100%** |

Total power is **≈1.94 mW**, dominated by the I/O pads (80%) — expected for a small filter core where
pad drive strength outweighs the internal logic switching power.

![Power report](screenshots/power_report.jpg)

### 3.5 Floorplan

Die/core area and pad-ring layout, from Cadence Innovus (`filter_main`, run directory
`FIR_FILTER/4_Floorplan`). As noted above, the pad-ring's asymmetric arrangement shifted the core
logic off-center rather than centering it within the ring.

![Floorplan — view 1](screenshots/floorplan_1.jpg)
![Floorplan — view 2](screenshots/floorplan_2.jpg)

### 3.6 Power Plan

Power grid (rings and vertical straps) generated in Innovus
(`FIR_FILTER/5_Powerplan/PowerPlanning/filter_main_fp_powerplan.enc.dat`).

![Power plan](screenshots/powerplan.jpg)

### 3.7 Placement

Standard cell placement result.

![Placement](screenshots/placement.jpg)

### 3.8 Clock Tree Synthesis (CTS)

Balanced clock tree after CTS.

![CTS](screenshots/cts.jpg)

### 3.9 Routing

Global and detailed routing result.

![Routing](screenshots/routing.jpg)

### 3.10 Signoff

Final signoff view of the completed physical design.

![Signoff](screenshots/signoff.jpg)

## 4. Summary of Final Metrics

| Metric | Value |
|---|---|
| Cell count | 72 |
| Total area | 21,884.638 (library units) |
| Timing slack (representative path) | +18,015 ps (MET) |
| Total power | ≈1.94 mW |
| Technology | SCL 180nm |

## 5. Team

| Name | College | Contribution |
|---|---|---|
| Fidha Fathima M A | Albertian Institute of Science and Technology, Kochi | RTL design, verification, physical design flow (synthesis → signoff) |
| Ananya Varghese | Sahrdaya College of Engineering and Technology | RTL design, verification, physical design flow (synthesis → signoff) |
| Megha Murphy Reghunath | Model Engineering College, Thrikkakara | RTL design, verification, physical design flow (synthesis → signoff) |

**Mentorship:** Sreenivas S Pai and Anjaly Joseph T are gratefully acknowledged for their guidance
and support throughout the internship.

## 6. Conclusion

Team 11 successfully carried an FIR filter design through the complete RTL-to-GDSII flow on the SCL
180nm PDK, from Verilog RTL and functional verification through synthesis, floorplanning, power
planning, placement, CTS, routing, and signoff. The synthesized netlist met timing with significant
positive slack, and the floorplanning challenge around pad-ring symmetry provided hands-on insight
into how early physical design decisions constrain the rest of the flow.

## 7. References

- IEEE Circuits and Systems Society, Kerala Chapter — 14-Day Summer Internship on Digital IC Design
  using Cadence Tools, Model Engineering College, Thrikkakara.
- SCL 180nm PDK documentation.
- Cadence Genus, Innovus, Xcelium, and Virtuoso user guides.
