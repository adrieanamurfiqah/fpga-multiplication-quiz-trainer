# fpga-multiplication-quiz-trainer

Digital System Design project implementing a keypad-driven multiplication quiz trainer on an Altera/Terasic FPGA board (Cyclone IV E / Cyclone V target flow in Quartus Prime Lite).

## Team
- **Adrieana Murfiqah Binti Shamsul Hamran**
- **Irene Sofiah Binti Mohammad Najman**

## Architecture Highlights
- **Random Operand Generation:** 50 kHz and 1 kHz counters latched via `#` (`load1`, `load2`) to `HEX6` and `HEX4`.
- **Keypad & Conversion:** 3x4 keypad encoder, two-digit answer registers (`ans_reg`), BCD-to-binary converter (`bcd2bin`), and `*` submission (`load3`).
- **Evaluation & Feedback:** Comparator against latched product, 7-state FSM controlling `load1`–`load4`, `sel[1:0]`, and `correct`, driving `go`/`no` on `HEX1`/`HEX0` plus LED score tally (`led_enc`).

## Visual Proof

### Hardware Demo
![FPGA Board Demo 1](fpga-demo(1).png)
![FPGA Board Demo 2](fpga-demo(2).png)

### System Architecture & Simulation
![Datapath Diagram](datapath-diagram.png)
![FSM State Diagram](state-diagram.png)
![Top-Level Simulation Waveform](top-simulation-waveform.png)

## Source Code Note
Raw Verilog RTL (`.v`), `.qsf` pin assignments, `.vwf` stimuli, and full course reports are kept in a private archive to respect ongoing course reuse; available upon request during interviews.
