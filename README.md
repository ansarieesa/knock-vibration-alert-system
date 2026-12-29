# Knock & Vibration Alert System

A low-cost analog/digital alarm that detects knocks and physical vibrations with a microphone, amplifies the signal, latches an alert on a **7476 JK flip-flop**, and sounds a buzzer until it is cleared with an **IR remote reset** (555 timer @ ~38 kHz + TSOP1738).

> **Course:** ECE 2200 – Electronics Circuit Design Laboratory
> **Institution:** Department of Electronics and Communication Engineering, Khulna University of Engineering & Technology (KUET), Khulna
> **Submitted:** 12 December 2024

## Team

| Name | Roll |
|---|---|
| Ali Ahmed Sadik | 2109047 |
| Tahsin Kabir Akib | 2109048 |
| Eesa Ruhullah Ansari | 2109049 |
| Sumaiya Haque Maliha | 2109050 |

**Supervisors:** Dr. A. B. M. Aowlad Hossain (Professor) and Mushfiqur Rahman Masuk (Lecturer), Dept. of ECE, KUET.

## How it works

```
Microphone ─► BC547 (stage 1, ×4) ─► BC547 (stage 2, ×4) ─► 7476 JK CLK ─► Q ─► BC548 ─► Buzzer
   ▲                                                              ▲
 Pot (sensitivity)                      TSOP1738 ─► CLR (active low reset)
                                              ▲
                              IR LED ◄─ 555 astable (38 kHz) ◄─ push button
```

1. **Detection** – A microphone converts vibration into an electrical signal; a potentiometer sets sensitivity.
2. **Amplification** – Two BC547 stages give a total gain of 16 (4 × 4).
3. **Latching logic** – The amplified pulse clocks a 7476 JK flip-flop, whose Q output goes high.
4. **Alert** – Q drives a transistor that turns on the buzzer, which stays on until the flip-flop is reset.
5. **Remote reset** – Pressing the button on the remote makes a 555 timer drive an IR LED at ~38 kHz. The TSOP1738 receiver pulls CLR low and clears the flip-flop.

## Key specifications

| Parameter | Value |
|---|---|
| Threshold input voltage | 100 mV |
| Gain (stage 1 / stage 2 / total) | 4 / 4 / 16 |
| Microphone sensitivity range | 50 mV (min threshold) – 1.2 V (max) |
| IR carrier frequency (measured) | 38.14 kHz (report text) / 38.26 kHz (Fig. 1.6) |
| Remote range | up to 7 ft |
| Remote angle | < 30° |
| False trigger rate | 2 / 10 observations = 20 % |
| Buzzer power, idle | 5 V × 1.6 mA = 8 mW |
| Buzzer power, active | 5 V × 2.88 mA = 14.4 mW |
| Total BOM cost | Tk 495 |

### JK flip-flop states

| CLR | PRE | J | K | Q |
|:-:|:-:|:-:|:-:|:-:|
| 1 | 1 | 0 | 1 | 0 |
| 0 | 1 | X | X | 0 |
| 1 | 1 | 1 | 0 | 1 |

## Repository layout

```
.
├── README.md
├── LICENSE
├── docs/
│   ├── Project_Report.pdf      # original submitted report
│   ├── design_notes.md         # parameters, calculations, open issues
│   └── images/                 # oscilloscope captures (Figs 1.3–1.8)
└── hardware/
    ├── bom/BOM.csv             # bill of materials
    └── schematics/             # Fig 1.1 (detector + receiver), Fig 1.2 (IR remote)
```

## Schematics

| Vibration detector & IR receiver | IR remote |
|---|---|
| ![Detector](hardware/schematics/fig1.1_vibration_detector_and_ir_receiver.jpg) | ![Remote](hardware/schematics/fig1.2_ir_remote.jpg) |

## Measurements

| Microphone input | Stage 1 output | Stage 2 output |
|---|---|---|
| ![](docs/images/fig1.3_microphone_input.jpg) | ![](docs/images/fig1.4_stage1_amplification.jpg) | ![](docs/images/fig1.5_stage2_amplification.jpg) |

| 555 output (~38 kHz) | Flip-flop clock input | IR receiver output |
|---|---|---|
| ![](docs/images/fig1.6_555_timer_output_38kHz.jpg) | ![](docs/images/fig1.7_clock_input_after_trigger.jpg) | ![](docs/images/fig1.8_ir_receiver_output.jpg) |

## Building it

1. Assemble the detector/receiver board per Fig. 1.1 and the remote per Fig. 1.2 (see `hardware/bom/BOM.csv`).
2. Adjust the potentiometer until a normal knock triggers the buzzer but ambient noise does not.
3. Press the remote's push button, aimed at the TSOP1738 within 7 ft and 30°, to reset.

## Future work

- Add filtering and tune gain to reduce the 20 % false-trigger rate.
- Evaluate piezoelectric sensors or accelerometers in place of the microphone.
- Reduce power draw and integrate a microcontroller.

## License

Released under the [MIT License](LICENSE).
