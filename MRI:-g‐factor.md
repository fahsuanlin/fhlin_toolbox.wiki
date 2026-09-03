This page describes a matlab script that calculate the explicit encoding matrix in parallel MRI. Then g-factor (and 1/g-factor) map is derived. The acceleration rate can be one- or two-dimensional.

Because the encoding matrix is calculate explicitly, the matrix can be large, particularly for cases using more channels in the coil array and a higher spatial resolution. Use this code cautiously. I'd recommend using 8-channel array and 64x64 image matrix first.

## Codes

Please download the [script]()

## Examples  

The code above calculates g-factor maps for 1D 2x, 3x, and 4x accelerations and also 2D 2x2, 2x3 accelerations. These g-factor maps were masked. 

We used [simulated 8-channel coil array sensitivity maps]() in this calculation. The SNR of this simulation was arbitrarily set to 100.

