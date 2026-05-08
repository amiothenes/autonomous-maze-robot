# Autonomous Maze Robot, HCS12 Assembly

A bumper-driven roaming robot that navigates obstacles using a 6-state finite state machine running on an HCS12 microcontroller, written entirely in assembly for the eebot platform.

## Demo

Includes preliminary failed runs and the final successful navigation:

<a href="https://youtube.com/shorts/LvF5cUN0QiM">
  <img src="https://img.youtube.com/vi/LvF5cUN0QiM/0.jpg" width="400" alt="Demo — preliminary failures and final run"/>
</a>

## Track

<img src="https://i.imgur.com/WAtrsUu.jpeg" width="600" alt="Track diagram"/>

## How It Works

### State Machine

The main loop calls `DISPATCHER` every iteration, which chains `CMPA`/`BNE`/`JSR` comparisons against the current state value in `CRNT_STATE` to call the appropriate handler:

| State | Value | Behavior |
|-------|-------|----------|
| START | 0 | Waits for forward bumper to clear, then transitions to FWD |
| FWD | 1 | Drives forward; bumper hit -> REV, rear bump -> ALL_STP, timeout -> FWD_TRN |
| REV | 2 | Reverses; timer expires -> REV_TRN |
| ALL_STP | 3 | Both motors off; waits for bumper to clear -> START |
| FWD_TRN | 4 | Differential turn (starboard reversed, port forward); timer -> FWD |
| REV_TRN | 5 | Reverse turn; rear bump -> ALL_STP, timer -> FWD_TRN |

### Timing

All state durations are enforced by the **Timer Overflow interrupt** (`TOF_ISR` at vector `$FFDE`), which fires at ~23 Hz (24 MHz bus ÷ prescaler 16 ÷ 65536). Each `INIT_*` routine snapshots `TOF_COUNTER + interval` into a deadline register (`T_FWD`, `T_REV`, etc.). State handlers poll this register each loop iteration, no blocking delays anywhere in the state machine.

FWD/REV timeouts are 69 ticks (~3 s); turns are 46 ticks (~2 s).

### Motor Control

- `PORTA` bits 0–1: direction for port and starboard motors (0 = forward, 1 = reverse)
- `PTT` bits 4–5: motor enable (PWM on/off)
- FWD: both direction bits clear, both enable bits set
- Differential turn: starboard direction bit set, port direction bit clear, pivots the robot in place

### Sensors

- `PORTAD0` bits 2–3 configured as digital inputs via `ATDDIEN`, forward and rear bumper switches
- `ATDDR0L` channel 0: battery voltage, scaled as `reading × 39 + 600` mV, displayed as X.XX volts

### LCD Display

4-bit interface: data on `PORTB`, E and RS signals on `PTJ`. Timing is a hand-counted 50 µs loop using push/pop pairs as cycle-accurate delay. Line 1 shows battery voltage; line 2 shows the current state name looked up from a fixed 8-byte-per-entry string table (`tab`) indexed as `CRNT_STATE × 8` (three `LSLB` shifts).

### BCD / ASCII Conversion

`int2BCD` extracts decimal digits via repeated `IDIV` by 10 (algorithm by Peter Hiscocks). `BCD2ASC` applies leading-zero suppression using a `NO_BLANK` flag, the units digit is never suppressed.

## Key Implementation Details

- **Dispatcher as jump table alternative**: Rather than a computed branch, the dispatcher is a linear chain of compare-and-branch instructions. Adds a state by inserting one `CMPA`/`BNE`/`JSR` triplet, readable and predictable in assembly.
- **Non-blocking timing**: State timeouts are set once at transition time and compared once per main-loop iteration. The TOF ISR is a single `INC` + flag clear, minimal interrupt overhead.
- **Differential turn**: `INIT_FWD_TRN` only flips the starboard motor direction bit without touching port, creating a pivot turn without needing separate speed control.
- **State display via stride-8 table**: State name strings are padded to exactly 7 characters + null = 8 bytes, making `ABX` after `LSLB` × 3 a direct O(1) lookup with no division.

## Hardware

- **MCU**: Freescale HCS12 (9S12C) on the eebot platform
- **Sensors**: Bumper switches on `PORTAD0` bits 2–3
- **Motors**: Two DC motors (port + starboard) for differential drive
- **Display**: HD44780-compatible LCD in 4-bit mode
- **Power monitoring**: ATD channel 0 reads battery voltage

## Tools

- CodeWarrior IDE
- HCS12 assembly (Freescale assembler)

## Course

COE538, Microprocessor Systems, Toronto Metropolitan University, 2024
