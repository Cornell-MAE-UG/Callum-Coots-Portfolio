---
layout: project
title: Wind Turbine Design
description: design and power generation testing of a model wind turbine
technologies: [Autodesk Fusion, MATLAB, ANSYS Fluent (CFD), 3D Printing]
permalink: /10-Wind-Turbine-Design/
---

This project is for MAE 4272: Fluids and Heat Transfer Laboratory.  In a group of four, we designed a wind turbine blade using Autodesk Fusion, controlling chord length, pitch angle, and airfoil geometry at every point on the blade.  We then printed three of our blades out of the material Accura 25 and then attached them to a center hub for form a completed miniature wind turbine.  Next, we tested our wind turbine in a wind tunnel, performing rotation rate sweeps at multiple wind speeds by increasing brake voltage periodically and calculating shaft power at each increment.  We were then able to generate a power curve for each wind speed, and compare our results to simulated data and data from other blades, allowing us to evaluate the design choices of our blade.

<img src="{{ '/assets/images/WT-asset-1.png' | relative_url }}" alt="Blade CAD" width="600" height="300">

Figure 1: Our designed wind turbine blade in Autodesk Fusion

During our design process, we utilized a NACA 4412 airfoil cross section for our wind turbine blades.  This airfoil is cambered, and was chosen for its relatively high lift a low angles of attack, which is optimal for a small-scale, low windspeed environment such as our test environment.  We chose a quadratic pitch distribution from tip to tail in order to optimize angle of attack along the blade and focused on a decreasing chord length from base to tip to optimize the structural integrity of the blade.

<img src="{{ '/assets/images/WT-asset-2.png' | relative_url }}" alt="Blade in Tunnel" width="300" height="400">

Figure 2: Our wind turbine being tested in a wind tunnel

In order to test the turbine, we performed brake voltage sweeps at 4.0, 4.5, and 5.0 m/s wind speeds.  Then, we built power curves for each of the tested wind speeds, resulting in a max shaft power generation of 1.47 W at a wind speed of 5.0 m/s.  This was higher than the competing model blade in the lab, which achieved a max power of 0.38 W at 4.5 m/s wind speed.  Even at 4.5 m/s, our blade still outperformed the model blade with a max power of 0.98 W.  Therefore, we accomplished our goal of improving on the model blade design, which we did by 158 % at 4.5 m/s wind speed and 287 % using our true max shaft power.

<img src="{{ '/assets/images/WT-asset-3.png' | relative_url }}" alt="Power Curves" width="450" height="300">

Figure 3: Power curves for our wind turbine at 4.0, 4.5, and 5.0 m/s wind speeds (built using MATLAB)

My individual contributions to this project included designing the turbine based on aerodynamic calculations, modeling a blade using ANSYS Fluent, designing the experimental protocol for testing the turbine, and processing the data and generating the power curves for the turbine.
