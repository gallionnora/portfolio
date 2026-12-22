# AVF Flow Simulation and Compliance Chamber

*ESC 340 Fluid Mechanics, with Joon Kim and Neola Low | Dec 2026*

## Overview
Arteriovenous fistula (AVF) simulators often use roller pumps, which add unwanted flow fluctuations. We designed, simulated and tested a compliance chamber to smooth them.

## Model
![Simulink block diagram of the flow model](images/simulink.jpg)

Simulated roller pump (`Q_RP`) and piston pump (`Q_PP`) input flows are summed into `Q_in`, which passes through a first-order RC transfer function to give `Q_out`.

## Simulation results
![Roller pump input flow over time](images/q-rp.jpg)

Simulated roller pump input flow `Q_RP`

![Piston pump input flow over time](images/q-pp.jpg)

Simulated piston pump input flow `Q_PP`

![Q_in over time](images/q-in.jpg)

Combined input flow `Q_in`

![Q_out over time](images/q-out.jpg)

Output flow `Q_out`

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
