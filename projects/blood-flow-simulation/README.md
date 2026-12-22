# AVF Flow Simulation and Compliance Chamber

ESC 340 Fluid Mechanics, with Joon Kim and Neola Low · Dec 2026

## Overview
Arteriovenous fistula (AVF) simulators often use roller pumps, which add unwanted flow fluctuations. We designed, simulated and tested a compliance chamber to smooth them.

## Model
![Simulink block diagram of the flow model](images/simulink.jpg)

Simulated roller pump (`Q_RP`) and piston pump (`Q_PP`) input flows are summed into `Q_in`, which passes through a first-order RC transfer function to give `Q_out`.

## Simulation results

<div class="plot-grid">
<figure><img src="images/q-rp.jpg" alt="Q_RP over time" width="360"><figcaption>Simulated roller pump input flow <code>Q_RP</code></figcaption></figure>
<figure><img src="images/q-pp.jpg" alt="Q_PP over time" width="360"><figcaption>Simulated piston pump input flow <code>Q_PP</code></figcaption></figure>
<figure><img src="images/q-in.jpg" alt="Q_IN over time" width="360"><figcaption>Combined input flow <code>Q_in</code></figcaption></figure>
<figure><img src="images/q-out.jpg" alt="Q_OUT over time" width="360"><figcaption>Output flow <code>Q_out</code></figcaption></figure>
</div>

## Experiment
We built a rigid chamber from a water bottle and ran a roller pump at 840 mL/min with five different trapped air volumes.

![Compliance chamber and pump test setup](images/flow-setup.jpg)
*Compliance chamber and pump test setup*

## Findings
- In simulation, the chamber smoothed the roller pump fluctuations while keeping the piston pump pulse
- Measured steady-state pressure (about 120–130 kPa) showed no consistent trend with air volume
- Measured outlet resistance was 4.5 times the laminar-flow estimate
- We could not measure the fluctuations directly, so the smoothing is not yet confirmed experimentally

[← Back to portfolio](../../README.md)
