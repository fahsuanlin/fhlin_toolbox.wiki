Here are simulations of the Bloch equations. Specifically, we use [Matlab ODE45](https://www.mathworks.com/help/matlab/ref/ode45.html) to solve the differential equations describing the dynamics of the magnetization under different excitation (B<sub>1</sub> field) and spatial encoding (gradient field). Simple relaxation mechanisms are incorporated into the calculation. 

## 1. Exciting the magnetization by tipping it toward the transverse plane

[This example](https://drive.google.com/open?id=17spVPc2-PYsd5WE2v1X5tUJAPNDogjo3) calculates the magnetization after transmitting an RF pulse of 0.0587 Gauss for 1 ms. The pulse starts at 1 ms after time 0. Here we calculated the magnetization dynamic between 0 and 10 ms in steps of 0.1 ms. With gyromagnetic ratio of proton (&gamma; =42.58 MHz/T), the theoretical flip angle is 1/4 cycle, i.e., 90 degrees.

This plot shows the waveforms of B<sub>1</sub>. Gradient coils were not turned on. 
[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/bloch_tip_input.png]]

This plot shows the tipping down of the magnetization from m<sub>z</sub> to m<sub>y</sub>. Note that m_x remained at 0 all the time. 

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/bloch_tip_output.png]]

## 2. Spatially selective excitation: slice selection

[This example](https://drive.google.com/open?id=1Fh7IV5GtdmPGP8ZWPVEgxC37gUA4BqYN) calculates the magnetization after transmitting a "sinc-like" RF pulse with peak strength at 0.02 Gauss and main lobe width of about 1 ms. The z-gradient with the maximal strength of 0.01 T/m was turned on for 4 ms (from 0.5 ms to 4.5 ms).

This plot shows B<sub>1</sub> and gradient waveforms.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/bloch_z_sel_input.png]]

This plot shows the spatial distribution of m<sub>x</sub>, m<sub>y</sub>, and m<sub>z</sub> as a function of the location at the z-axis. Around the center of the z-axis, the magnetization has a big component in m_y with sharp transitions of m<sub>x</sub> at both boundaries.
[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/bloch_z_sel_output.png]]

## 3. Stimulus induced rotatory saturation (SIRS)

[This example](https://drive.google.com/open?id=1oW2ysi5PY-tbmpCpZotPBOgTp8PITVO4) attempts to replicate Figure 5 in [the paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2579748/) to illustrate how the detectable magnetization varies after locking an oscillatory current source at different frequencies. Specifically, it calculates the detectable (transverse) magnetization after a spin-lock RF pulse. Here we simulated an oscillatory source at 40 Hz with the maximal strength of 50 nT and 1 s duration. The spin-locking field was swept between 1 Hz and 80 Hz in steps of 1 Hz. The spin-locking field was 1-s long. 

The simulated pulse sequence is depicted [here](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2579748/figure/F2/).

The figure below shows that the maximal attenuated magnetization was observed as the Larmor frequency of the spin-locking
field matched the frequency of the oscillatory source. 

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/bloch_sirs_output.png]]