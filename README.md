# 6T SRAM Read Stability: Butterfly Curves, SNM and Monte Carlo Mismatch (SKY130, ngspice)

Pre-layout SPICE study of a 6T SRAM bit cell using the open-source SkyWater SKY130 1.8 V transistor models and ngspice, with the Static Noise Margin (SNM) extracted and analysed in Python. Includes a Monte Carlo study of threshold-voltage mismatch whose coefficients are read from the PDK model files, plus supply, cell-ratio, mismatch-severity and process-corner sweeps.

## Circuit

```
                     VDD
          +-----------+-----------+
          |                       |
        MP1 (PU)                MP2 (PU)
   G=QB  |  D=Q             G=Q  |  D=QB
 BL --MA1-- Q ---- cross ---- QB --MA2-- BLB
 (G=WL)   |        coupled       |   (G=WL)
        MN1 (PD)                MN2 (PD)
          |                       |
         GND                     GND
```

| Device | Model | Width (um) | Length (um) |
|---|---|---|---|
| Pull-up (PU) | `sky130_fd_pr__pfet_01v8` | 0.42 | 0.15 |
| Pull-down (PD) | `sky130_fd_pr__nfet_01v8` | 0.84 | 0.15 |
| Access (AX) | `sky130_fd_pr__nfet_01v8` | 0.42 | 0.15 |

Cell ratio beta = W(PD) / W(AX) = 2. Read condition: WL = BL = VDD. Hold condition: WL = 0.

## Method

1. **Butterfly curves**: the two half-cells are simulated separately with a DC sweep of the input node (feedback loop opened), and the two voltage-transfer curves are plotted against each other.
2. **SNM extraction**: curves are rotated by 45 degrees, and the largest inscribed square is found from the separation of the curves along the rotated axis. The result is the smaller of the two eyes, and a negative value means the cell is no longer bistable. The method is checked in the notebook against a brute-force square search on ideal inverters (agreement within the 6 mV grid of the search).
3. **Monte Carlo**: an independent Gaussian Vth shift is applied to each of the 6 transistors (voltage source in series with the gate), with sigma = A_VT / sqrt(W x L) (Pelgrom). **A_VT is taken from the PDK's own mismatch files**: NMOS 3.356 mV·um, PMOS 7.356 mV·um (bins covering these device sizes). Resulting sigma(Vth): PU 29.3 mV, PD 9.5 mV, AX 13.4 mV. Many samples are packed into each ngspice run for speed.
4. Sweeps: supply voltage, cell ratio, mismatch severity (multiplying the PDK mismatch) and process corners.

## Results

### Nominal SNM (typical corner, 1.8 V, 27 C)
| Mode | SNM |
|---|---|
| Hold | 707 mV |
| Read | 416 mV |

![Butterfly curves](outputs/01_butterfly_hold_vs_read)

### Monte Carlo, read SNM at 1.8 V (1,000 samples)
Mean 410.7 mV, sigma 5.4 mV, minimum 392.7 mV, skewness -0.45, mu/sigma = 75.8, **0 failures out of 1,000**. The distribution is slightly skewed because the SNM is the minimum of two eyes, so a Gaussian tail extrapolation is not quoted at this margin.

![SNM histogram](outputs/02_snm_histogram.png.png)

### Supply sweep (200 samples per point, PDK mismatch)

| VDD (V) | Mean read SNM (mV) | Sigma (mV) | mu / sigma | Failures |
|---|---|---|---|---|
| 0.5 | 137.3 | 6.7 | 20.4 | 0 / 200 |
| 0.6 | 170.2 | 6.3 | 26.9 | 0 / 200 |
| 0.7 | 191.7 | 7.2 | 26.7 | 0 / 200 |
| 0.8 | 208.2 | 7.4 | 28.2 | 0 / 200 |
| 1.0 | 241.6 | 7.2 | 33.6 | 0 / 200 |
| 1.2 | 285.1 | 6.8 | 42.1 | 0 / 200 |
| 1.5 | 356.0 | 5.8 | 61.3 | 0 / 200 |
| 1.8 | 410.4 | 5.2 | 78.6 | 0 / 200 |

With the PDK's Vth mismatch, the read margin stays at mu/sigma of 20 or more down to 0.5 V, so **read SNM mismatch is not the limiter of minimum supply in this model**. Hold SNM is larger than read SNM at every supply tested (in the notebook output).

![VDD sweep](outputs/04_vdd_sweep.png.png)

### Cell ratio at 1.8 V (200 samples each)

| beta | Relative total width | Nominal SNM (mV) | MC mean (mV) | Sigma (mV) | mu / sigma |
|---|---|---|---|---|---|
| 1.0 | 0.75 | 306.7 | 299.1 | 7.1 | 41.9 |
| 1.5 | 0.875 | 374.9 | 368.7 | 5.7 | 64.2 |
| 2.0 | 1.00 | 416.4 | 410.9 | 5.1 | 81.4 |

Raising beta from 1 to 2 gains about 110 mV of nominal read SNM for 33% more total transistor width (relative to the beta = 1 cell). At low supply the effect is much smaller, because the access transistor is weak when VDD approaches its threshold.

![Cell ratio](outputs/05_cell_ratio.png.png)

### Mismatch severity
To see where failure would begin, the PDK mismatch was multiplied by 1, 5 and 10 (150 samples each) and the multiplier at which mu/sigma falls to a target of 4.5 was interpolated:

| VDD | Multiplier of PDK mismatch at mu/sigma = 4.5 |
|---|---|
| 0.6 V | about 4.4x |
| 1.0 V | about 6.2x |
| 1.8 V | not reached within 10x |

These are interpolated from three points with modest sample sizes, so they are estimates. The target of 4.5 is a chosen design criterion, not a TSMC specification.

![Mismatch severity](outputs/06_mismatch_severity.png.png)

### Process corners (nominal devices, no mismatch)
Across 5 corners x 3 supplies x 2 temperatures, the lowest read SNM is **264 mV at the sf corner, 1.62 V, 125 C**.

![Corners](outputs/07_corner_read_snm.png.png)

![Low-VDD Monte Carlo butterflies](outputs/03_mc_butterflies_lowvdd.png)
*(mismatch drawn at 3x the PDK value for visibility)*

## Limitations
- Only **threshold-voltage mismatch** is modeled (Pelgrom), plus corner files for global variation. Other mismatch sources are ignored, so real variation would be larger.
- SKY130 is an open-source 130 nm process, not a foundry-proprietary technology, and the simulation is pre-layout (no parasitics).
- Static metrics only: no dynamic read/write margin, write-ability or read-current analysis.
- The mismatch-severity and Vmin conclusions depend on the chosen target (mu/sigma = 4.5) and on the PDK mismatch coefficients.

## Reproduce
1. Open `sram_snm_project.ipynb` in Google Colab (free) and run all cells (about 10 minutes). Set `FAST = True` in the settings cell for a quick trial.
2. It installs ngspice, downloads only the two transistor model folders from the SkyWater PDK repository, runs the simulations and writes plots, CSV files and `results.json` to `outputs/`.

## Tools
ngspice, SkyWater SKY130 PDK, Python (NumPy, SciPy, pandas, Matplotlib), Google Colab.

## Next steps
- Add write margin and read current analysis.
- Add other mismatch parameters from the PDK (tox, Voff).
- Compare against post-layout extracted parasitics.
