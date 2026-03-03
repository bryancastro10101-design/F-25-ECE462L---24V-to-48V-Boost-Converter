# ECE 462L — Synchronous Boost Converter

**UT Austin | Power Electronics Lab | Fall 2025**  
Bryan Castro · Margaret Lambert · Devin Chaky

A 4-layer KiCad PCB and C2000 firmware implementation of a **335 kHz synchronous boost converter**, stepping 24 V up to 48 V at up to 10 A with >90% peak efficiency.

---

## Overview

The converter uses a synchronous half-bridge topology with a custom-wound inductor, an IR2010 bootstrap gate driver, and a TI C2000 F28P55X LaunchPad for PWM generation and real-time ADC sensing. The full design was built from scratch — from inductor winding to PCB layout to firmware — and verified on the bench across the full load range.

```
Vg (24V) ──► [Custom EFD-25 Inductor] ──► [Sync Half-Bridge] ──► Vo (48V)
                                                   │
                                          [IR2010 Gate Driver]
                                                   │
                                      [C2000 F28P55X — PWM + ADC]
```

---

## Design Decisions & Constraints

### Switching Frequency — 335 kHz

335 kHz was chosen to keep the inductor physically small while staying within the practical switching limits of the IRFB7545PBF. Higher frequency reduces required inductance but increases switching losses — at 335 kHz, the C_oss charging loss (~C_oss × V_o² × f_sw) is already non-trivial at 370 pF, which is visible in the light-load efficiency dip. Going higher would have hurt peak efficiency without meaningfully shrinking the inductor further given the EFD-25 core constraint.

### Inductor Design — Ripple Ratio 0.7, EFD-25, N=3

A ripple ratio of 0.7 was intentionally aggressive. The tradeoff: a higher ripple ratio means a smaller inductor (fewer turns, smaller core), but pushes the converter closer to the boundary of discontinuous conduction mode at light load. With a target inductance of 2.456 µH and N=3 turns on an EFD-25 core, the air gap was calculated at 144.36 mm to achieve the desired L. The measured inductance came out to ~3.05 µH — slightly over target, which tightened the ripple and added CCM margin at light load rather than hurting anything.

### MOSFET Selection — IRFB7545PBF

The primary constraint here was R_DS(on). At 10 A, conduction loss scales as I²·R_on, so minimizing on-resistance directly improves full-load efficiency. The IRFB7545PBF's 4.9 mΩ R_on is extremely low for a 75 V device, making it well-suited for this 48 V output application. The tradeoff is C_oss = 370 pF, which is moderate — acceptable at 335 kHz but a consideration for any future frequency scaling.

### Gate Drive & Dead Time

The IR2010 was chosen for its bootstrap architecture, which lets a single supply drive both the high-side and low-side N-channel MOSFETs without an isolated supply rail. Dead time was initially set to 100 ns and reduced to 50 ns after verifying the gate driver output waveforms on the oscilloscope — 50 ns provides enough margin to prevent shoot-through while minimizing the body diode conduction interval that hurts efficiency in synchronous rectification.

### PCB Stack-Up — 4 Layers

The 4-layer stack (signal / GND plane / power plane / power stage) was driven by two competing needs: keeping high-current switching loops tight, and isolating sensitive ADC traces from high dv/dt and di/dt nodes.

- **Critical switching loop** (input cap → low-side MOSFET → high-side MOSFET → output cap) is kept entirely on the bottom copper layer with minimal loop area to reduce parasitic inductance. Parasitic loop inductance causes voltage spikes at switch transitions proportional to L_par · (di/dt), which at ~12 A peak and fast switching edges can easily damage the MOSFETs.
- **Gate drive loops** are kept short and returned directly to their respective source pins rather than a shared ground point, preventing ground bounce from coupling into gate signals.
- **High dv/dt node (V_sw)** oscillates between 0 V and ~48 V at 335 kHz. Any capacitive coupling from V_sw to ADC traces injects noise directly into the sensing signals. ADC traces are routed on the top layer, away from the bottom-layer switching node, and cross under the inner ground plane which acts as a shield.
- **High di/dt node (inductor current path)** sees fast-changing current during switching transitions. ADC traces avoid running parallel to or near the inductor connectors and the high-current bottom-layer traces for the same reason.

### Sensing Design

Voltage sensing uses resistor dividers scaled to fit within the 3.3 V ADC reference. Divider ratios were chosen to maximize resolution (scale as close to 3.3 V as possible at max expected input/output) without risking ADC overvoltage. Current sensing uses the CT416 transducer, which outputs a voltage proportional to inductor current with a DC offset that is subtracted out in firmware. Anti-aliasing capacitors on each ADC input filter high-frequency switching noise before it reaches the ADC sample-and-hold.

---

## Firmware

Written in C for the TI C2000 F28P55X using Code Composer Studio. The ePWM7 peripheral generates complementary PWM at 335 kHz and also triggers ADC conversions synchronously, ensuring samples are taken at a consistent phase relative to the switching waveform — avoiding the noisiest part of the switching transient.

### ADC Initialization

```c
// V_out, V_in, and I_L all triggered synchronously on ePWM7
AdcaRegs.ADCSOC0CTL.bit.CHSEL  = 0;   // V_out
AdcaRegs.ADCSOC1CTL.bit.CHSEL  = 4;   // V_in
AdcaRegs.ADCSOC2CTL.bit.CHSEL  = 9;   // I_L (CT416 transducer)

// 15-cycle acquisition window on all channels
AdcaRegs.ADCSOC0CTL.bit.ACQPS  = 14;
AdcaRegs.ADCSOC1CTL.bit.ACQPS  = 14;
AdcaRegs.ADCSOC2CTL.bit.ACQPS  = 14;
```

### Physical Unit Conversion

```c
// Voltage divider ratios set by sensing resistor network
float vinDivider  = R6 / (R5 + R6);
float voutDivider = R2 / (R1 + R2);
float maxV = powf(2, ADCBits) - 1;    // 4095 for 12-bit

vin  = (adcResult[0] / maxV * VREF) / vinDivider;
vout = (adcResult[1] / maxV * VREF) / voutDivider;

// CT416: gain = 0.1 V/A, dc_offset = 0.65 V
// i_est = (1/G) * (V_sense - V_offset)
iL = 10 * ((adcResult[2] * VREF / maxV) - 0.65);
```

**Verified at full load:** V_in = 23.63 V, V_out = 49.23 V, I_L = 8.14 A

---

## Measured Results

| Signal | Result |
|---|---|
| Switching frequency | 326.1 kHz (target 335 kHz) |
| V_out ripple | 560 mV peak-peak |
| V_in ripple | 3.40 V peak-peak |
| I_L peak-peak | ~12 A — confirmed CCM throughout |
| Switch node peak | ~46 V |
| Dead time (output) | ~50 ns |

The inductor current waveform showed clean triangular ripple across all load points, confirming continuous conduction mode was maintained. The switch node transitions were clean with no anomalous ringing, validating the tight layout of the critical power stage loop.

---

## Efficiency

Peak efficiency of ~91% was reached at around 70% load and held flat to full load. The light-load rolloff to ~73% at 10% load is dominated by fixed switching losses that don't scale with output power.

| Loss Mechanism | Dominant Load Region |
|---|---|
| C_oss charging loss (~C_oss · V_o² · f_sw) | Light load |
| Gate drive dissipation (Q_g · V_gs · f_sw) | Light load |
| MOSFET conduction loss (I² · R_DS(on)) | Full load |
| Inductor DCR loss (I² · R_DCR) | Full load |

---

## Repository Structure

```
.
├── README.md
├── Lab2_rev4/                   ← KiCad project
│   ├── Lab2_smaller_2.kicad_pcb
│   ├── Lab2_smaller_2.kicad_sch
│   ├── Lab2_smaller_2.kicad_pro
│   ├── lib/
│   └── out/                     ← Production Gerbers + drill files
└── report/
    └── ECE462L_Fall_Report2.pdf
```

---

## References

- [IR2010 Gate Driver Datasheet](https://www.infineon.com/cms/en/product/power/gate-driver-ics/ir2010/)
- [IRFB7545PBF MOSFET Datasheet](https://www.infineon.com/cms/en/product/power/mosfet/n-channel/irfb7545pbf/)
- [TI C2000 F28P55X Technical Reference Manual](https://www.ti.com/product/TMS320F28P550SJ)
- Erickson & Maksimovic, *Fundamentals of Power Electronics*, 3rd Ed.
