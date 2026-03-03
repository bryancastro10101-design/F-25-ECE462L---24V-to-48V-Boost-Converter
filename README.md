# ECE 462L — Synchronous Boost Converter

**UT Austin | Power Electronics Lab | Fall 2025**  
Bryan Castro · Margaret Lambert · Devin Chaky

A 4-layer KiCad PCB design and C2000-based firmware for a **~335 kHz synchronous boost converter** stepping up ~24 V to ~48 V at up to ~10 A, achieving >90% peak efficiency. Built and tested as part of UT Austin's ECE 462L Power Electronics Lab.

---

## Table of Contents

- [System Overview](#system-overview)
- [Design Parameters](#design-parameters)
- [Hardware Architecture](#hardware-architecture)
- [PCB Design](#pcb-design)
- [Firmware (C2000 / TI CCS)](#firmware-c2000--ti-ccs)
- [Experimental Results](#experimental-results)
- [Efficiency](#efficiency)
- [Repository Structure](#repository-structure)

---

## System Overview

This project implements a **synchronous half-bridge boost converter** with the following signal chain:

```
Vg (24V) ──► [Custom Wound Inductor] ──► [Sync Half-Bridge (IRFB7545PBF)] ──► Vo (48V)
                                                      │
                                             [IR2010 Gate Driver]
                                                      │
                                       [C2000 LaunchPad (F28P55X)]
                                       PWM + ADC sensing
```

Key features:
- **Custom-wound EFD-25 inductor** (target 2.456 µH, measured ~3.05 µH) with N=3 turns, 18 AWG, 144.36 mm air gap
- **IR2010 half-bridge gate driver** with bootstrap topology for high-side switch
- **Synchronous rectification** using two IRFB7545PBF N-channel MOSFETs (R_on = 4.9 mΩ)
- **C2000 F28P55X LaunchPad** generating complementary PWM with 50 ns dead time
- **12-bit ADC** sampling V_in, V_out, and I_L in real time via voltage dividers and a current transducer

---

## Design Parameters

| Parameter | Target / Selected | Notes |
|---|---|---|
| MOSFET | IRFB7545PBF | R_on = 4.9 mΩ, C_oss = 370 pF |
| Gate Driver | IR2010 | Bootstrap high-side drive |
| Switching Frequency | 335 kHz | ePWM7 trigger |
| Ripple Ratio (R_L) | 0.7 | Aggressive ripple for inductor size |
| Target Inductance | 2.456 µH | EFD-25 core |
| Measured Inductance | ~3.05 µH | LCR meter @ 100 kHz |
| Core Geometry | EFD 25 | — |
| Air Gap | 144.36 mm | — |
| Wire Gauge | 18 AWG | — |
| Turns | N = 3 | — |
| Input Voltage (V_g) | ~24 V | — |
| Output Voltage (V_o) | ~48 V | D ≈ 0.5 |
| Peak Inductor Current | ~12 A | Measured via CT416 transducer |

### Inductor Design Rationale

The ripple ratio of 0.7 was selected to keep the inductor physically small (EFD-25 core, N=3 turns) while maintaining continuous conduction mode at all tested load points. The actual wound inductance of 3.05 µH exceeded the 2.456 µH target; this slightly reduced the actual ripple ratio but improved CCM margin.

---

## Hardware Architecture

### Power Stage

| Reference | Part | Function |
|---|---|---|
| Q1, Q2 | IRFB7545PBF (N-MOS) | Synchronous half-bridge switches |
| D2 | PMEG10020ELR | Body diode / catch diode |
| L1 | Custom wound EFD-25 | Boost inductor |
| C6, C16 | 100 µF electrolytic | Input / output bulk capacitance |
| C10, C13, C17 | 10 µF ceramic | High-frequency decoupling |
| F1 | Fuse | Input overcurrent protection |
| RV1 | Varistor | Transient voltage suppression |
| HS1, HS2 | Heatsink | MOSFET thermal management |

### Control & Gate Drive

| Reference | Part | Function |
|---|---|---|
| U1 | IR2010 | Half-bridge gate driver (bootstrap) |
| U3 | LAUNCHXL-F28P55X | C2000 MCU — PWM + ADC |
| U2 | CT416-HSN820DR | Current transducer for I_L sensing |
| PS1 | R-78E3.3-1.0 | 3.3 V switching regulator (MCU supply) |
| PS2 | R-78E12-0.5 | 12 V switching regulator (gate driver VCC) |
| SW1 | SW_Push_DPDT | Enable switch |

### Sensing Network

- **V_out sensing:** Resistor divider R1 (47 kΩ) / R2 (3.3 kΩ) → ADC pin A0
- **V_in sensing:** Resistor divider R5 (22 kΩ) / R6 (3.3 kΩ) → ADC pin A4
- **I_L sensing:** CT416 current transducer → ADC pin A9

---

## PCB Design

The board is a **4-layer KiCad design** (`Lab2_rev4/`):

| Layer | Role |
|---|---|
| F_Cu (Top) | Signal routing, gate drive traces |
| In1_Cu | Ground plane |
| In2_Cu | Power plane |
| B_Cu (Bottom) | Power stage, high-current paths |

### Key Layout Decisions

- **High-current loop minimization:** Q1, Q2, and the output capacitors are placed in a tight loop on B_Cu to minimize parasitic inductance in the switching loop.
- **Bootstrap capacitor placement:** C_boot placed directly adjacent to U1 (IR2010) HB and VS pins.
- **Gate drive trace length:** Short, matched gate traces to Q1 and Q2 with dedicated return paths to minimize ringing.
- **ADC input filtering:** 1 nF capacitors (C8, C11, C14) on each ADC input for anti-aliasing.
- **Bypass caps on ICs:** 0.1 µF caps (C2, C4, C12, C20) placed at each IC supply pin per layout notes in schematic.
- **Test points:** TP1 (V_sw), TP2 (V_boot), TP3 (V_g), TP5 (V_o), TP7, TP11, TP13 for scope probing during bring-up.
- **Inductor connectors:** J5/J6 bring the hand-wound inductor onto the board via connectors (L_In and V_sw nets), since the bobbin is off-board.

### Gerber Files

Production-ready Gerbers are in `Lab2_rev4/out/`:

```
Lab2_smaller_2-F_Cu.gtl       ← Top copper
Lab2_smaller_2-B_Cu.gbl       ← Bottom copper
Lab2_smaller_2-In1_Cu.g2      ← Inner ground plane
Lab2_smaller_2-In2_Cu.g3      ← Inner power plane
Lab2_smaller_2-F_Mask.gts     ← Top solder mask
Lab2_smaller_2-B_Mask.gbs     ← Bottom solder mask
Lab2_smaller_2-F_Silkscreen.gto
Lab2_smaller_2-B_Silkscreen.gbo
Lab2_smaller_2-PTH.drl        ← Plated drill file
Lab2_smaller_2-NPTH.drl       ← Non-plated drill file
Lab2_smaller_2-Edge_Cuts.gm1  ← Board outline
gerbers.zip                    ← All gerbers bundled for fab
```

---

## Firmware (C2000 / TI CCS)

Written in C for the **TI C2000 F28P55X** using Code Composer Studio.

### PWM Generation

- ePWM7 configured at **335 kHz** with complementary outputs EPWM7A / EPWM7B
- **Dead time:** Set to **50 ns** (reduced from initial 100 ns after gate driver output verification)
- Complementary signals verified on oscilloscope before connecting gate driver

### ADC Initialization (`initADCSOC()`)

```c
// SOC0 — A0 — V_out sensing
AdcaRegs.ADCSOC0CTL.bit.CHSEL  = 0;
AdcaRegs.ADCSOC0CTL.bit.ACQPS  = 14;   // 15-cycle sample window
AdcaRegs.ADCSOC0CTL.bit.TRIGSEL = 0x11; // Trigger on ePWM7

// SOC1 — A4 — V_in sensing
AdcaRegs.ADCSOC1CTL.bit.CHSEL  = 4;
AdcaRegs.ADCSOC1CTL.bit.ACQPS  = 14;
AdcaRegs.ADCSOC1CTL.bit.TRIGSEL = 0x11;

// SOC2 — A9 — I_L sensing (challenge: added CT416 channel)
AdcaRegs.ADCSOC2CTL.bit.CHSEL  = 9;
AdcaRegs.ADCSOC2CTL.bit.ACQPS  = 14;
AdcaRegs.ADCSOC2CTL.bit.TRIGSEL = 0x11;
```

### ADC Result Collection (`adcA1ISR()`)

```c
adcResult[0] = AdcaResultRegs.ADCRESULT0;  // V_out raw
adcResult[1] = AdcaResultRegs.ADCRESULT1;  // V_in raw
adcResult[2] = AdcaResultRegs.ADCRESULT2;  // I_L raw

for (i = 0; i < NUM_INPUTS; i++) {
    adcAResults[i][index[i]++] = adcResult[i];
}
```

### Physical Unit Conversion (`main()`)

```c
float vinDivider  = R6 / (R5 + R6);     // 3.3k / (22k + 3.3k)
float voutDivider = R2 / (R1 + R2);     // 3.3k / (47k + 3.3k)
float maxV = powf(2, ADCBits) - 1;      // 4095 for 12-bit ADC

while (1) {
    vinSense  = (adcResult[0] / maxV) * VREF;
    voutSense = (adcResult[1] / maxV) * VREF;

    vin  = vinSense  / vinDivider;
    vout = voutSense / voutDivider;

    // CT416: G = 0.1 V/A, dc_offset = 0.65 V
    // i_est = (1/G) * ((adc_val * 3.3V / maxV) - dc_offset)
    iL = 10 * (((adcResult[2] * VREF) / maxV) - 0.65);
}
```

**Verified CCS Watch Window values at full load:**
- `vout`: 49.23 V
- `vin`: 23.63 V
- `iL`: 8.14 A

---

## Experimental Results

### Gate Driver Bring-Up

| Measurement | Observation |
|---|---|
| V_PWMA / V_PWMB frequency | 326.1 kHz (target 335 kHz) |
| Gate drive outputs V_gs,low / V_gs,high | Clean square waves, ~15 V swing |
| Dead time (PWM input) | ~57 ns measured |
| Dead time (gate driver output) | ~50 ns after IR2010 propagation |
| Bootstrap voltage V_boot | Charges correctly; ripple visible at switching transitions |
| Switch node V_sw | Clean transitions, peak ~46 V, mean ~23.8 V |

### Full-Load Under-Load Test

| Signal | Measured Value |
|---|---|
| V_g (input) | ~24 V, 3.40 V peak-peak ripple |
| V_o (output) | ~48 V, 560 mV peak-peak ripple |
| V_sw (switch node) | Peak-peak 44.3 V, mean 23.8 V, frequency 326.1 kHz |
| I_L (inductor current) | Mean −9.00 A, peak-peak ~12 A |

The inductor current waveform showed clean triangular CCM ripple at the expected switching frequency, confirming the design is operating in continuous conduction mode across all tested loads.

---

## Efficiency

Peak efficiency exceeded **90%** at approximately 70–80% of full load power:

| Load Point | Approximate η |
|---|---|
| 10% | ~73% |
| 30% | ~90% |
| 70% | ~91% (peak) |
| 100% | ~91% |

Efficiency dips at light load due to fixed switching losses (C_oss charging, gate drive) dominating over conduction losses. At full load, conduction losses in R_DS(on) become more significant but the converter remains in an efficient operating region.

Primary loss mechanisms:
- **Switching losses:** ~C_oss × V_o² × f_sw per cycle (C_oss = 370 pF significant at 335 kHz)
- **Conduction losses:** I²R_ds(on) in Q1/Q2 (mitigated by 4.9 mΩ R_on)
- **Inductor copper loss:** DCR of 18 AWG winding
- **Gate drive power:** Q_g × V_gs × f_sw

---

## Repository Structure

```
.
├── README.md
├── Lab2_rev4/                        ← KiCad project
│   ├── Lab2_smaller_2.kicad_pcb      ← PCB layout
│   ├── Lab2_smaller_2.kicad_sch      ← Schematic
│   ├── Lab2_smaller_2.kicad_pro      ← Project file
│   ├── lib/                          ← Custom footprint/symbol libraries
│   └── out/                          ← Gerber production files
│       ├── gerbers.zip
│       ├── *.gtl / *.gbl / *.g2 / *.g3
│       ├── *.gts / *.gbs
│       ├── *.gto / *.gbo
│       ├── *.gm1
│       └── *.drl
└── report/
    └── ECE462L_Fall_Report2.pdf      ← Full lab report with oscilloscope captures
```

---

## Tools Used

| Tool | Purpose |
|---|---|
| KiCad 7 | Schematic capture and PCB layout |
| TI Code Composer Studio | C2000 firmware development |
| TI ControlSUITE / SysConfig | Peripheral initialization |
| Agilent 4263B LCR Meter | Inductor measurement |
| Tektronix Oscilloscope | Waveform capture and verification |
| MATLAB | Efficiency curve plotting |

---

## References

- [IR2010 Gate Driver Datasheet](https://www.infineon.com/cms/en/product/power/gate-driver-ics/ir2010/)
- [IRFB7545PBF MOSFET Datasheet](https://www.infineon.com/cms/en/product/power/mosfet/n-channel/irfb7545pbf/)
- [PMEG10020ELR Schottky Datasheet](https://www.nexperia.com/products/rectifiers/schottky-rectifiers/PMEG10020ELR.html)
- [TI C2000 F28P55X Technical Reference Manual](https://www.ti.com/product/TMS320F28P550SJ)
- Erickson & Maksimovic, *Fundamentals of Power Electronics*, 3rd Ed.
