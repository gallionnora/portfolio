# AVF Flow Simulation and Compliance Chamber

ESC 340 Fluid Mechanics, Team project · Dec 2026

## Overview
Arteriovenous fistula (AVF) simulators often use roller pumps, which add unwanted flow fluctuations. We designed, simulated and tested a compliance chamber to smooth them.

## Model
<figure class="photo wide">
<a href="images/simulink.jpg"><img src="images/simulink.jpg" alt="Simulink block diagram of the flow model"></a>
<figcaption>Simulated roller pump (<code>Q_RP</code>) and piston pump (<code>Q_PP</code>) input flows are summed into <code>Q_in</code>, which passes through a first-order RC transfer function to give <code>Q_out</code>.</figcaption>
</figure>

## Simulation results

<div class="plot-grid">
<figure><img src="images/q-rp.jpg" alt="Q_RP over time" width="360"><figcaption>Simulated roller pump input flow <code>Q_RP</code></figcaption></figure>
<figure><img src="images/q-pp.jpg" alt="Q_PP over time" width="360"><figcaption>Simulated piston pump input flow <code>Q_PP</code></figcaption></figure>
<figure><img src="images/q-in.jpg" alt="Q_IN over time" width="360"><figcaption>Combined input flow <code>Q_in</code></figcaption></figure>
<figure><img src="images/q-out.jpg" alt="Q_OUT over time" width="360"><figcaption>Output flow <code>Q_out</code></figcaption></figure>
</div>

## Experiment
We built a rigid chamber from a water bottle and ran a roller pump at 840 mL/min with five different trapped air volumes.

<figure class="photo">
<a href="images/flow-setup.jpg"><img src="images/flow-setup.jpg" alt="Compliance chamber and pump test setup"></a>
<figcaption>Compliance chamber and pump test setup</figcaption>
</figure>

## Findings
- In simulation, the chamber smoothed the roller pump fluctuations while keeping the piston pump pulse
- Measured steady-state pressure (about 120–130 kPa) showed no consistent trend with air volume
- Measured outlet resistance was 4.5 times the laminar-flow estimate
- We could not measure the fluctuations directly, so the smoothing is not yet confirmed experimentally

[← Back to portfolio](../../README.md)
