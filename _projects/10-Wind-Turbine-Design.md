---
layout: project
title: Wind Turbine Design
description: design and power generation testing of a model wind turbine
technologies: [Autodesk Fusion, MATLAB, ANSYS CFD, 3D Printing]
permalink: /10-Wind-Turbine-Design/
---

This project is for MAE 4272: Fluids and Heat Transfer Laboratory.  In a group of four, we designed a wind turbine blade using Autodesk Fusion, controlling chord length, pitch angle, and airfoil geometry at every point on the blade.  We then printed three of our blades out of the material Accura 25 and then attached them to a center hub for form a completed miniature wind turbine.  Next, we tested our wind turbine in a wind tunnel, performing rotation rate sweeps at multiple wind speeds by increasing brake voltage periodically and calculating shaft power at each increment.  We were then able to generate a power curve for each wind speed, and compare our results to simulated data and data from other blades, allowing us to evaluate the design choices of our blade.

During our design process, we utilized a NACA 4412 airfoil cross section for our wind turbine blades.  This airfoil is cambered, and was chosen for its relatively high lift a low angles of attack, which is optimal for a small-scale, low windspeed environment such as our test environment.  We chose a quadratic pitch distribution from tip to tail in order to optimize angle of attack along the blade and focused on a decreasing chord length from base to tip to optimize the structural integrity of the blade.

In order to test the blade, we performed brake voltage sweeps at 4.0, 4.5, and 5.0 m/s wind speeds.  Then, we built power curves for each of the tested wind speeds, resulting in a max shaft power generation of 1.47 W at a wind speed of 5.0 m/s.  This was higher than the competing model blade in the lab, which achieved a max power of 0.38 W at 4.5 m/s wind speed.  Even at 4.5 m/s, our blade still outperformed the model blade with a max power of 0.98 W.  Therefore, we accomplished out goal of improving on the model blade design, which we did by 158 % at 4.5 m/s wind speed and 287 % using our true max shaft power.



This project is for MAE 3260: System Dynamics.  It involves dissecting an RC car and analyzing its system dynamics.  I decided to examine
its disturbance torque and system response, modeling my findings in MATLAB and eventually finding a steady state frequency, rise time, time constant, and overshoot.

<img src="{{ '/assets/images/RC-asset-1.png' | relative_url }}" alt="RC Insides" width="200" height="225">
<img src="{{ '/assets/images/RC-asset-2.png' | relative_url }}" alt="RC Circuit Board" width="200" height="225">
<img src="{{ '/assets/images/RC-asset-3.png' | relative_url }}" alt="RC Gears" width="200" height="250">

Feedback Control:
The system is an open loop system, with no feedback control.  The car takes an input signal from the remote control, uses it to dispense voltage from the battery, which powers the motors.  These motors allow the RC car to move, where it experiences a disturbance input from wheel resistance and other factors.  The result is the system output, which manifests as the final motion of the car.  There is no feedback control in this system, so the car is not adjusting any parameters to meet a final desired output.  Rather, it is taking a standard input and producing an output from that.

Disturbance Torque:
“no disturbance torque” conditions were measured when the car was held off of the ground and the wheels were allowed to spin freely.  There is probably still some disturbance torque here, but I am focused on the disturbance torque due to frictional contact with the ground.  “with disturbance torque” conditions were measured when the car was driving on the ground.  I measured wheel rotations directly, so I did not need to account for potential slippage with the ground.  These values were measured after the motor had fully ramped up in speed, at steady state.

<img src="{{ '/assets/images/RC-asset-4.png' | relative_url }}" alt="RC Disturbance Calcs" width="800" height="400">

<img src="{{ '/assets/images/RC-asset-5.png' | relative_url }}" alt="RC Disturbance Plot" width="500" height="400">

Figure 1:  We can see a decrease in wheel angular velocity when introduced to disturbance torque in the form of friction with the ground.

System Response:
To measure the system response of the RC car over time, I ran two trials of the car on the ground from rest, with full forward acceleration.  I measured the timestamp of each rotation of the wheels, and then found the difference between each rotation timestamp to find the period of each rotation.  2*pi was then divided by this value to get the frequency in radians per second of each rotation, which was then plotted vs time.  The result is a frequency vs time graph for the RC car.

<img src="{{ '/assets/images/RC-asset-6.png' | relative_url }}" alt="RC Response Plots" width="800" height="350">

Figure 2: Plots of ramp up (rotation angle vs time) and frequency response (frequency vs time).  MATLAB was used to synthesize values and generate plots.

To find the rise time for each trial, I averaged the last 5 values to find steady state.  This was 52.76 rad/s for trial 1 and 50.60 rad/s for trial 2.  These steady state values are pretty close to those found in the disturbance section above.  Then the rise time to go from 10% to 90% of steady state was found, resulting in 0.296s for trial 1 and 0.445s for trial 2.  Time constant (time for 63.2% rise) was 0.449s for trial 1 and 0.159s for trial 2.  The overshoot (using peak value vs ss for each trial) was 6.82% for trial 1 and 5.45% for trial 2.

<img src="{{ '/assets/images/RC-asset-7.png' | relative_url }}" alt="RC Response Calcs" width="600" height="250">
