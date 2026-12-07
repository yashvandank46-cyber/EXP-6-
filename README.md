# EXPERIMENT NO. 6 – CHARACTERISTICS OF LVDT

| **Name:** | YASHVANDAN K | **Reg. No.:** | 212225100060 |
|---|---|---|---|
| **Date:** | 07-12-2026 | **Batch / Section:** | 26OD2248 |

---

## AIM

To measure the output voltage with respect to the displacement of the core of an LVDT (in both positive and negative directions) using the Virtual Lab, and to find the graphical relationship between the two.

## APPARATUS REQUIRED

| S. No. | Apparatus | Quantity |
|:---:|:---:|:---:|
| 1 | LVDT kit | 1 |
| 2 | Multimeter | 1 |
| 3 | Virtual Lab – LVDT experiment | 1 |

## THEORY

The Linear Variable Differential Transformer (LVDT) is a mutual-inductance type transformer with variable coupling between one primary coil and two secondary coils. Its operation is similar to that of an E-pick-off, except that the reluctance of the magnetic path is mostly due to the air path.

The primary coil is uniformly wound over a certain length of the transducer, and two identical secondary coils are wound symmetrically on either side of the primary. A soft-iron core (armature) is free to move inside the coils in either direction from the null (centre) position.

When the primary is excited by an AC supply, EMFs are induced in both secondaries. The secondaries are connected in series opposition, so that when the core is at the null position the induced EMFs are equal and the resultant output voltage is zero. When the core is displaced in either direction from the null position, the induced EMF of one secondary increases and that of the other decreases, giving an output voltage proportional to the displacement. The phase of the output tells the direction of movement (positive or negative).

In practice, a small residual voltage is observed at the null position due to capacitive coupling between the primary and secondary windings. The output-versus-displacement characteristic is linear only over a limited range of displacement.

## PROCEDURE (VIRTUAL LAB)

1. Open the LVDT experiment in the Virtual Lab.
2. Set the input (excitation) voltage and frequency to the given values and keep them fixed throughout the experiment.
3. Keep the core at the null (zero) position and note the output (residual) voltage.
4. Move the core in the positive direction in equal steps (e.g. 1 mm) up to the maximum displacement, and note the output voltage for each step.
5. Bring the core back to the null position.
6. Move the core in the negative direction in equal steps up to the maximum displacement, and note the output voltage for each step.
7. Tabulate the readings and plot the graph of displacement (x-axis) versus output voltage (y-axis) for both directions.

## PRECAUTIONS

1. The output voltage readings should be noted carefully.
2. The input voltage and frequency must be kept constant throughout the experiment.
3. The core displacement should not exceed the maximum range of the LVDT.
4. Always start each set of readings from the null position.

## CIRCUIT DIAGRAM

<img width="1536" height="1024" alt="Transformer Circuit Schematic with Voltage Labels" src="https://github.com/user-attachments/assets/64a3c706-6bfb-47c0-97ad-6f4332c7226d" />

**Figure 1:** LVDT – construction and circuit diagram

## SIMULATION USING VIRTUAL LAB

### A. Positive displacement of core

<img width="820" height="487" alt="f2" src="https://github.com/user-attachments/assets/8b575be1-4971-4b1a-b9ad-1d6365269a54" />


**Figure 2:** Virtual Lab – positive displacement of core

### B. Negative displacement of core

<img width="904" height="528" alt="f3" src="https://github.com/user-attachments/assets/f93d361f-c569-4a33-963f-641afcb1efd3" />


**Figure 3:** Virtual Lab – negative displacement of core

## FORMULA

- **Sensitivity S = ΔVo / Δx (V/mm)**
- ΔVo – change in output voltage; Δx – corresponding change in core displacement.
- RMS voltage: \(V_{\mathrm{rms}}=\frac{V_m}{\sqrt{2}}\)
- Peak voltage: \(V_m=\sqrt{2}V_{\mathrm{rms}}\)
- Time period: \(T=\frac{1}{f}\)
- Frequency: \(f=\frac{1}{T}\)
- Angular frequency: \(\omega=2\pi f\)
- Instantaneous voltage: \(v=V_m\sin(\omega t)\)
- Peak-to-peak voltage: \(V_{pp}=2V_m\)
- Phase difference: \(\phi=\frac{\Delta t}{T}\times360^\circ\)

## MODEL GRAPH

### Displacement vs output voltage (positive and negative directions)

<img width="1199" height="1312" alt="Engineering Waveform Calculations Notebook" src="https://github.com/user-attachments/assets/c6f81b30-fba7-44c5-a17a-cd2446e68355" />

**Figure 4:** LVDT characteristics

## RESULT

Thus, the characteristics of the LVDT were obtained using the Virtual Lab. The output voltage varies linearly with the displacement of the core in both positive and negative directions over a limited range, with a small residual voltage at the null position.
