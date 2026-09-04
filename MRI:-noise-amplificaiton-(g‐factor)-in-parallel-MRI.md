This page describes a matlab script that calculate the explicit encoding matrix in parallel MRI. Then g-factor (and 1/g-factor) map is derived. The acceleration rate can be one- or two-dimensional.

Because the encoding matrix is calculate explicitly, the matrix can be large, particularly for cases using more channels in the coil array and a higher spatial resolution. Use this code cautiously. I'd recommend using 8-channel array and 64x64 image matrix first.

## Codes

Please download the following codes:

- [Explicit encoding matrix](https://github.com/fahsuanlin/fhlin_toolbox/blob/master/scripts/recon_8ch_gfactor_direct.m)

This code derives the whole encoding matrix and calculate the g-factor directly. It is straightforward by the encoding matrix can be large.

- [G-factor via an iterative solver](https://github.com/fahsuanlin/fhlin_toolbox/blob/master/scripts/recon_8ch_gfactor_itr.m)

This codes uses an iterative solver (conjugated-gradient based) to derive the g-factor map. It takes time but avoids the required memory for the encoding matrix.

## Examples  

The code above calculates g-factor maps for 1D 2x, 3x, and 4x accelerations and also 2D 2x2, 2x3 accelerations. These g-factor maps were masked. 

We used [simulated 8-channel coil array sensitivity maps](https://github.com/fahsuanlin/fhlin_toolbox/blob/master/scripts/b1_8ch.mat) in this calculation. The brain structure was simulated by [MPRAGE data](https://github.com/fahsuanlin/fhlin_toolbox/blob/master/scripts/mprage_slice160.mat). The SNR of this simulation was arbitrarily set to 100.

The following shows g-factor and 1/g-factor maps for 2x2 acceleration.

![8ch gfactor in 2x2 acceleration](https://raw.githubusercontent.com/fahsuanlin/fhlin_toolbox/master/images/8ch_gfactor_%5B2x2%5D.png)
![8ch 1/gfactor in 2x2 acceleration](https://raw.githubusercontent.com/fahsuanlin/fhlin_toolbox/master/images/8ch_gfactor_inv_%5B2x2%5D.png)



