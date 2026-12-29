# Design Notes

## Gain
- Threshold input: 100 mV
- Stage 1: 400 mV / 100 mV = 4
- Stage 2: 1.6 V / 0.4 V = 4
- Total: 4 × 4 = 16

## Power
- Buzzer idle: 5 V × 1.6 mA = 8 mW
- Buzzer active: 5 V × 2.88 mA = 14.4 mW
- 555 remote power: not stated in the report (formula blank) – measure and add.

## Performance
- False trigger rate: 2 / 10 = 20 %
- IR carrier: 38.14 kHz (text) vs 38.26 kHz (scope capture, Fig. 1.6)
- Range 7 ft, angle < 30°

## Open items to verify before publishing results
These are inconsistencies spotted between the report text and the schematics. Worth checking against your physical build:

1. **Buzzer driver:** the text says a BC548 (NPN) drives the buzzer; Fig. 1.1 shows a BC557 (PNP) labelled Q3 with an LED.
2. **DS18B20 in Fig. 1.1:** a temperature sensor appears in the schematic but is not part of the described design or BOM (likely a simulation artifact).
3. **Supply voltage:** Fig. 1.1 shows a 12 V battery, while the power section uses 5 V.
4. **R1 value in Fig. 1.2:** labelled "21.7kk" (typo, probably 21.7k). Check that R1/R4/C values actually yield ~38 kHz for the 555 astable.
5. **Frequency mismatch:** 38.14 kHz in the text vs 38.26 kHz in Fig. 1.6.
6. **Discussion section** mentions piezoelectric sensors and accelerometers, but the built circuit uses a microphone.
7. **BOM:** the 7476 pinout and TSOP1738 receiver are listed, but the IR remote uses two LEDs (D1, D2) while the BOM lists one IR LED.
