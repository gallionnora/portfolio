# STEP: Sensor Technology for Evaluating Pressure

IDC Foundation Scholar Project\* · Sep 2026 – Present · Advisor: Dr. David Wootton

## Goal
A pressure-sensing insole that measures plantar pressure while walking outdoors, to find which surface conditions disrupt steady walking.

## Test array
- Velostat (a piezoresistive sheet) between crossed rows and columns of copper tape, read by an Arduino Nano
- Fixed unexpected behavior by keeping the tape adhesive off the Velostat
- Response was nonlinear and variable, so it shows relative pressure patterns, not absolute pressure

<div class="photo-row">
<figure class="photo">
<a href="images/sensor-matrix.jpg"><img src="images/sensor-matrix.jpg" alt="6 × 7 test array"></a>
<figcaption>6 × 7 test array</figcaption>
</figure>
<figure class="photo">
<a href="images/velostat.jpg"><img src="images/velostat.jpg" alt="Velostat resistance vs. applied pressure"></a>
<figcaption>Velostat resistance vs. applied pressure</figcaption>
</figure>
<figure class="photo">
<a href="images/display.jpg"><img src="images/display.jpg" alt="Color map showing a pressure point"></a>
<figcaption>Color map showing a pressure point</figcaption>
</figure>
</div>

## Insole
- Angled layout sized to a women's US 9 insole
- Wrote Python code to plan the wiring, fitting 24 columns and 23 rows of tape onto 13 column and 15 row wires
- Built with a 3D-printed placement guide, Kapton tape, copper tape, Velostat and ribbon cable

<div class="photo-row">
<figure class="photo">
<a href="images/layout.jpg"><img src="images/layout.jpg" alt="Sensor placement map"></a>
<figcaption>Sensor placement map</figcaption>
</figure>
<figure class="photo">
<a href="images/insole-array.jpg"><img src="images/insole-array.jpg" alt="Manufactured insole array"></a>
<figcaption>Manufactured insole array</figcaption>
</figure>
</div>

## Next steps
Add multiplexers to read every sensor, make it portable with onboard data logging, then collect walking data in the East Village.

[← Back to portfolio](../../README.md)
