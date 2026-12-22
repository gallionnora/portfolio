# STEP: Sensor Technology for Evaluating Pressure

IDC Foundation Scholar Project\* · Sep 2026 – Present · Advisor: Dr. David Wootton

## Goal
A pressure-sensing insole that measures plantar pressure while walking outdoors, to find which surface conditions disrupt steady walking.

## Test array
- Velostat (a piezoresistive sheet) between crossed rows and columns of copper tape, read by an Arduino Nano
- Fixed unexpected behavior by keeping the tape adhesive off the Velostat
- Response was nonlinear and variable, so it shows relative pressure patterns, not absolute pressure

![6 × 7 test array](images/sensor-matrix.jpg)
*6 × 7 test array*

![Velostat resistance vs. applied pressure](images/velostat.jpg)
*Velostat resistance vs. applied pressure*

![Color map showing a pressure point](images/display.jpg)
*Color map showing a pressure point*

## Insole
- Angled layout sized to a women's US 9 insole
- Wrote Python code to plan the wiring, fitting 24 columns and 23 rows of tape onto 13 column and 15 row wires
- Built with a 3D-printed placement guide, Kapton tape, copper tape, Velostat and ribbon cable

![Sensor placement map](images/layout.jpg)
*Sensor placement map*

![Manufactured insole array](images/insole-array.jpg)
*Manufactured insole array*

## Next steps
Add multiplexers to read every sensor, make it portable with onboard data logging, then collect walking data in the East Village.

[← Back to portfolio](../../README.md)
