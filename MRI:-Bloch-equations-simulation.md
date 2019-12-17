Here are simulations of the Bloch equations. Specifically, we use Matlab ODE45 to solve the differential equations describing the dynamics of the magnetization under different excitation (B_1 field) and spatial encoding (gradient field). Simple relaxation mechanisms are incorporated into the calculation. 

## 1. Exciting the magnetization by tipping it toward the transverse plane

[This example](https://drive.google.com/open?id=17spVPc2-PYsd5WE2v1X5tUJAPNDogjo3) calculates the magnetization after transmitting an RF pulse of 0.0587 Gauss for 1 ms. The pulse starts at 1 ms after time 0. Here we calculated the magnetization dynamic between 0 and 10 ms in steps of 0.1 ms. With gyromagnetic ratio of proton (\gamma =42.58 MHz/T), the theoretical flip angle is 1/4 cycle, i.e., 90 degrees.

This plot shows the waveforms of B_1. Gradient coils were not turned on. 
[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/bloch_tip_input.png]]

This plot shows the tipping down of the magnetization from m_z to m_y. Note that m_x remained at 0 all the time. 
[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/bloch_tip_output.png]]

## 2. Spatially selective excitation: slice selection

[This example](https://drive.google.com/open?id=1Fh7IV5GtdmPGP8ZWPVEgxC37gUA4BqYN) calculates the magnetization after transmitting a "sinc-like" RF pulse with peak strength at 0.02 Gauss and main lobe width of about 1 ms. The z-gradient with the maximal strength of 0.01 T/m was turned on for 4 ms (from 0.5 ms to 4.5 ms).

This plot shows B_1 and gradient waveforms.
[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/bloch_z_sel_input.png]]

This plot shows the spatial distribution of m_x, m_y, and m_z as a function of the location at the z-axis. Around the center of the z-axis, the magnetization has a big component in m_y with sharp transitions of m_x at both boundaries.
[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/bloch_z_sel_output.png]]

## 3. Stimulus induced rotatory saturation (SIRS)

[This example](https://drive.google.com/open?id=1Fh7IV5GtdmPGP8ZWPVEgxC37gUA4BqYN) calculates the magnetization after transmitting a "sinc-like" RF pulse with peak strength at 0.02 Gauss and main lobe width of about 1 ms. The z-gradient with the maximal strength of 0.01 T/m was turned on for 4 ms (from 0.5 ms to 4.5 ms).

This plot shows B_1 and gradient waveforms.
[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/bloch_z_sel_input.png]]

This plot shows the spatial distribution of m_x, m_y, and m_z as a function of the location at the z-axis. Around the center of the z-axis, the magnetization has a big component in m_y with sharp transitions of m_x at both boundaries.
[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/bloch_z_sel_output.png]]