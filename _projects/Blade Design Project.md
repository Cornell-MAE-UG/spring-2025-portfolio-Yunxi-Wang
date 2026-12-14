---
layout: project
title: Blade Design Project
description: Blade Design for Maximum Power Extraction in Constrained Wind Tunnel Operating Conditions

image: /assets/images/Screenshot 2026-12-14 114810.png
---
Project Overview: 

Our team was tasked with designing and testing a small-scale wind turbine blade. Our main objective was to outperform blade 7 at all wind speeds. More specifically, our objective was to produce the most power possible given the design constraints. 

Design process: 

We looked at three main considerations when designing our blade: blade geometry, airfoil performance values, and historical performance. Cambered airfoils generate more lift for the same angle of attack compared to a symmetrical airfoil, so we considered only airfoils with camber. Among those, we evaluated the lift and drag curves vs angle of attack on airfoil tools for our chosen Reynolds numbers of 50,000 and 100,000. Finally, the airfoil that we chose, HAM-STD HSI-708 is part of the Hamilton Standard family, which is commonly used in propellers, providing an established basis for its performance. 

Once we had a preliminary design (Figure 1), we tested the feasibility with a MATLAB script. This script had the airfoil characteristics as a function of the length along the blade. We were able to use thin airfoil theory to calculate the lift and drag at each point of the blade, using the coefficients from airfoiltools. From this, we were able to calculate the torque along the blade. Finally, we approximated the blade as a rectangular beam in bending and calculated the maximum bending stress. We found that it was far lower than the maximum flexural stress, so our beam wouldn’t break. This validated our design, and we moved on to the CAD. 

Figure 1

<img src="{{ '/assets/images/Screenshot%202026-12-14%20114810.png' | relative_url }}"
     alt="Project image"
     style="width: 500px; max-width: 100%;">

Testing Summary:

We tested our blades in the wind tunnel to obtain power curves for comparison with blade 7’s performance. We looked at 3 different frequencies, each corresponding to a different wind velocity in the wind tunnel: target operating speed (3.8 m/s), free-spin speed (4.8 m/s), and a low speed we did not design our blade for (1.8 m/s). We then plotted Power vs. Rotation Rate graphs for comparison with Blade 7 and found that our blade produced a maximum measured power of approximately 2 W at 5 m/s and 1.2 W at 4 m/s, compared to Blade 7’s maximum power output of approximately 0.38 W at 4.6 m/s. Despite operating at a lower wind speed of 4 m/s, our blade generated approximately 216% more power than Blade 7. 


My Contributions:

Our group worked together as a collective across the design process. I was mainly in charge of modeling our blade using MATLAB and evaluating our design experimentally.  
