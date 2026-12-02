# Jonathan Molla

**Electrical Engineering at the University of Calgary** (Minor in Computer Engineering) · Analog and power design · Mixed-signal PCB layout · Embedded hardware

I design circuit boards and the analog and power electronics on them, then bring them up on the bench. My projects cover Bluetooth audio hardware, discrete power conversion, and receiver front ends for wireline links.

I'm the Power Systems Lead on the Schulich Press Start embedded hardware team, designing the power system for a handheld game console.

[All repositories](https://github.com/jonathanmolla?tab=repositories)

## At a glance

| Project | Focus | Status |
| --- | --- | --- |
| [Custom Bluetooth Headphones](#custom-bluetooth-headphones--chip-down-rf-and-audio-pcb) | RF, 4-layer PCB, audio, STM32 firmware | Rev 2 built and tested |
| [12 V → 5 V Synchronous Buck Converter](#12-v--5-v-synchronous-buck-converter--transistor-level-controller) | Power electronics, analog control loop | Complete |
| [LinkForge Wireline Receiver](#linkforge--wireline-receiver-and-link-validation-bench-in-progress) | CMOS analog, CTLE, receiver PCB | In progress |
| [Handheld Console Power System](#handheld-console-power-system--schulich-press-start-in-progress) | PMIC, charging, power budgeting | In progress |

## Selected projects

### [Custom Bluetooth Headphones — Chip-Down RF and Audio PCB](https://github.com/jonathanmolla/bluetooth-headphones-rev2)

Over-ear wireless headphones with a main audio PCB and a separate charging and power PCB. Rev 2 replaces the pre-certified Bluetooth module with a bare Microchip IS2083 SoC in a 0.5 mm-pitch BGA, a 50 Ω RF feed, and a printed inverted-F antenna on a 70 × 32 mm four-layer board. In the earcup it measured about +10 dBm transmit power, −85 dBm receive sensitivity, an antenna match below −10 dB S11 across the band, and 10 mW per channel into 39 Ω. Playback current averaged 45 mA or less, for at least 7 hours of runtime.

`KiCad` · `RF / antenna matching` · `4-layer PCB` · `STM32` · `C` · `UART` · `I²C` · `LTspice`

[Rev 2 test results](https://github.com/jonathanmolla/bluetooth-headphones-rev2/blob/main/docs/test-results.md) · [Rev 2 board files](https://github.com/jonathanmolla/bluetooth-headphones-rev2/tree/main/hardware/main) · [Rev 1: module design, power PCB, firmware and simulation](https://github.com/jonathanmolla/bluetooth-headphones)

### [12 V → 5 V Synchronous Buck Converter — Transistor-Level Controller](https://github.com/jonathanmolla/discrete-sync-buck-12v-5v)

A 2 A, 500 kHz synchronous buck converter with no controller IC and no behavioral blocks. A 30-transistor discrete controller handles the oscillator, error amplifier, PWM comparator, gate drivers, dead time, UVLO and current limit. In simulation the output holds 5 V within 1 % from 0.2 A to 2 A, with 12.5 mV p-p ripple and 90 % power-stage efficiency at full load. A load step settles within 1 % in 180 µs.

`LTspice` · `ngspice` · `Power electronics` · `Type III compensation` · `Analog design`

[Results](https://github.com/jonathanmolla/discrete-sync-buck-12v-5v#headline-results) · [Theory of operation](https://github.com/jonathanmolla/discrete-sync-buck-12v-5v#block-by-block-theory-of-operation)

### LinkForge — Wireline Receiver and Link Validation Bench *(In progress)*

A team project to measure timing and voltage margin on a 1 Mb/s wireline link and test whether equalizer presets recover a failing channel. I own the analog side. That includes a transistor-level CMOS differential amplifier and CTLE, a receiver PCB with four FPGA-selectable CTLE settings and a programmable threshold, and process and temperature corner sweeps that compare simulated and measured eye margins.

`SPICE` · `CMOS analog` · `CTLE / equalization` · `KiCad` · `Signal integrity`

### Handheld Console Power System — Schulich Press Start *(In progress)*

Power Systems Lead for an Allwinner T113-S3 handheld console. My team is designing the single-battery power tree, including USB-C input, BQ25606 charging, a BQ27441 fuel gauge, battery protection and rail sequencing. A four-subsystem peak-current budget guided the choice of regulator for each rail. The power system costs 20 % less and uses 23 % less board area while staying within a 2.5 W external power budget.

`KiCad` · `PMIC` · `Battery charging` · `Power budgeting` · `Team lead`

## Technical focus

- **Analog and power design** — Regulators and switching converters, control-loop compensation, CMOS amplifiers and equalizers, battery charging and protection
- **PCB design** — Multi-layer mixed-signal layout, 50 Ω RF feeds and antenna matching, decoupling, signal integrity, schematic capture in KiCad and Altium Designer
- **Simulation and test** — LTspice/ngspice transient, AC and corner analysis. Bench bring-up with oscilloscopes, RF testers and VNAs. DRC and LVS checks
- **Embedded systems** — C and C++ on Arm Cortex-M (STM32), UART, I²C, SPI, SWD, Python scripting
