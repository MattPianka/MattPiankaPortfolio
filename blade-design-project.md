# Small Wind Turbine Blade Design

**MAE 4272 Fluids and Heat Transfer Laboratory · Team project, Fall 2026**
*Tools and methods: Fusion 360 CAD, blade-element momentum (BEM) modeling, NeuralFoil airfoil polars, 3D printing, wind-tunnel testing, Excel data analysis*

<p align="center">
  <img src="blade_cad.png" alt="CAD model of the 3D-printed NACA 6409 wind turbine blade with tapered chord, twist and root attachment" width="260">
  <br>
  <em>Final blade in Fusion 360: 5.98 in long, NACA 6409 airfoil, chord tapering from 45 mm at the root to 16.6 mm at the tip.</em>
</p>

## Project overview

Our four-person team designed, 3D-printed and wind-tunnel tested the blades for a small three-blade wind turbine. The brief was to get the most average power out of a site whose wind speeds follow a set statistical distribution (a Weibull distribution centered near 5 m/s), while the rotor turns at one fixed speed that we chose. That mirrors simple, low-cost turbines that can't change speed, so the challenge was finding one speed and one blade shape that work across the whole range of winds. The blades also had to stay under 6 in long and under 2 in deep, fit a standard 1 in hub, stay below 2000 RPM and stay within the torque rating of the lab's brake.

## Design process

We chose 1250 RPM at a design wind speed of 5.21 m/s, the speed that carries the most wind energy at this site, using an empirical correlation for peak rotor efficiency. We picked the NACA 6409 airfoil because its thin, highly cambered shape suits the low airflow speeds of a blade this small. At 20 points along the span we set the twist and chord so each section worked at its most efficient angle. We then capped the root width at 45 mm instead of the theoretical 101 mm to stay inside the depth limit. A BEM model predicted 1.49 W of average power. The CAD went through three versions to make the part manufacturable and strong: a trailing edge thickened to 0.028 in to meet the print vendor's 0.025 in minimum, a root offset that enlarged the joint's contact area by 17%, and a fillet at the most highly stressed corner. Hand stress calculations gave a safety factor of 3.0 in the worst-case load.

## Testing summary

<p align="center">
<img src="4272_blade_pic.jpg" alt="Printed rotor mounted in the wind tunnel" width="500">
  <br>
  <em>Printed rotor mounted in the wind tunnel</em>
</p>

In the wind tunnel, a magnetic-particle brake loaded the rotor. At each wind speed from 4 to 6 m/s we raised the brake current in steps from free spin to stall, recording rotor speed, wind speed and torque. We only increased the current, because the brake reads torque differently on the way down. From these sweeps we computed efficiency curves, interpolated power at 1250 RPM and weighted it by the wind distribution. The blades met every size, structural, speed and torque limit, but they produced about 40% of the predicted power: 0.85 W at the design point and 0.54–0.66 W on average. Efficiency rose about 60% as wind speed rose 39%, far more than the model expected. That points to lift loss at the blade's very low Reynolds number (about 26,000), which the airfoil data we used did not capture. A second test session on a degraded rig (a bent shaft and a different hub) gave 30–45% less power, which showed how much a consistent test setup matters.

<p align="center">
  <img src="cp_vs_tip_speed_ratio.png" alt="Measured power coefficient against tip speed ratio at five wind speeds, compared with the model's design point and predicted peak" width="640">
  <br>
  <em>Measured efficiency (power coefficient) against tip speed ratio at five wind speeds. Efficiency rises with wind speed but stays well below the model's predictions (black triangle and grey diamond).</em>
</p>

<p align="center">
  <img src="power_at_1250rpm.png" alt="Shaft power at 1250 RPM against wind speed, measured on two test days and compared with the 2.2 W model prediction" width="640">
  <br>
  <em>Shaft power at the 1250 RPM operating speed. The rotor delivered 0.85 W at the 5.21 m/s design point against a predicted 2.2 W.</em>
</p>

| Metric | Predicted | Measured |
|---|---|---|
| Average power over the wind distribution | 1.49 W | 0.54–0.66 W |
| Power at the design point (5.21 m/s) | 2.2 W | 0.85 W |
| Wind speed to reach 1250 RPM unloaded | 4.0 m/s | 3.4 m/s |
| Peak brake torque (limit 3.5 N·cm) | 3.2 N·cm | 1.37 N·cm |

## My contribution

I helped design the blade, including the choice of operating point, airfoil and blade geometry. After testing, I worked on the data analysis to determine why performance fell short and why the two test days differed. From that analysis I defined the second iteration. It calls for an airfoil with measured wind-tunnel data at the blade's true Reynolds number, a wider outer blade section to design for different Reynolds number, and a lower operating speed of about 1000–1050 RPM, which our data show would add about 16% more average power with the current blade. It also calls for a keyed, counterbored hub and a tighter test protocol, so every session runs on the same setup.
