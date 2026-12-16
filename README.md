# ECG front-end signal conditioning in LTspice

How do you pick out a 1 mV pulse when two interfering signals are just as large? This simulation-only LTspice project uses five OP07 op-amps, a 60 Hz notch and an active low-pass filter to explore that question.

[LTspice circuit](circuit/analogmain1.asc) · [Full-size schematic](images/schematic.png)

![LTspice circuit with a three-op-amp input stage, an LC notch, a buffer and an active low-pass filter](images/schematic.png)

## Signal path

| Stage | Components | Function |
| --- | --- | --- |
| Input amplifier | U1, U5 and R11 | Amplify the differential input. R11 connects the two feedback networks. |
| Difference amplifier | U2, R6, R7, R8 and R10 | Combine the two amplifier outputs into a single signal. |
| 60 Hz notch | L1, C6 and R13 | The parallel LC branch sits in series with the signal path. Its impedance peaks near resonance, reducing the voltage across R13. |
| Buffer | U3 | Isolate the notch network from the next stage. |
| Active low-pass filter | U4, R1, R2, C1 and C2 | Reduce high-frequency interference at the output. |

The op-amps use ±15 V supplies. With L1 = 703.6 mH and C6 = 10 µF, the ideal LC resonance is **1 / (2π√(LC)) ≈ 60.00 Hz**. This calculation locates the notch. Its depth depends on the circuit response.

## Test signals

The schematic uses synthetic sources to study the front end. The pulse is a simplified input for circuit testing.

| Source | Signal | Role |
| --- | --- | --- |
| V11 | 0–1 mV pulse, 750 ms period, 100 ms rise and fall | Repeatable input |
| V60_noise | 1 mV peak at 60 Hz | Interference near the notch frequency |
| VHF_noise | 1 mV peak at 10 kHz | High-frequency interference |

## Explore the circuit

1. Open [analogmain1.asc](circuit/analogmain1.asc) in LTspice and check that the OP07 model is available.
2. Run the 10-second transient analysis. Probe the outputs of U2, U3 and U4 to compare the signal before the notch, after the buffer and after the low-pass filter.
3. For a closer look at the 10 kHz component, use a working copy with a shorter run and a 5 µs maximum timestep. Zoom into a 1 ms interval after startup to inspect ten cycles. Reduce the timestep again to check for convergence.
4. Repeat with one interference source set to zero at a time. Keep the same vertical scale and time window when comparing traces.

All inputs are synthetic. The project covers circuit design and simulation only. No hardware prototype was built.
