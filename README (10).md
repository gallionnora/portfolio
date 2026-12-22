# Blood Flow Simulation

*MATLAB and Simulink*

## Overview
A MATLAB model and simulation of blood flow for use in arteriovenous fistula research.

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

## Experimental setup
![Flow experiment setup](images/flow-setup.jpg)

Flow experiment setup

[← Back to portfolio](../../README.md)
