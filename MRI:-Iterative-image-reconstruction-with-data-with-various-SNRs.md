Here are routines to reconstruct MR images using an iterative solver. The purpose is to reconstruct images based on data encoded by either spatially linear or nonlinear gradient fields, including [PatLoc](https://pubmed.ncbi.nlm.nih.gov/18299913/) or [O-space](https://pubmed.ncbi.nlm.nih.gov/20665789/?from_term=o-space+mri&from_pos=6) imaging.


Data:
- [Structural image underlay](https://github.com/fahsuanlin/fhlin_toolbox/blob/master/scripts/mprage_slice160.mat)

## Definitions

**Note**: Please refer to the [page](https://github.com/fahsuanlin/fhlin_toolbox/wiki/MRI:-generalized-iterative-reconstruction) for the range for k-space coordinates and the strength of spatial encoding magnetic fields (gradients).

## MRI reconstruction: fully sampled data in a Cartesian trajectory with a volume coil; SNR changes
[This example](https://drive.google.com/file/d/1EBFwDfeXv3cXDuERfwDnelGlom2u5Oj7/view?usp=sharing) reconstructs an image using a one-channel coil with a homogeneous sensitivity map. It samples data in a rectilinear Cartesian k-space with full sampling. Synthetic noise in the k-space is added to the encoded data. 

We added the complex-valued noise following a normal distribution with unit variance to the encoded MRI data. The SNR in this example was arbitrarily set to 10.

```
            %simulate noises based on a given SNR
            noise=randn(size(ACC_enc))+sqrt(-1).*randn(size(ACC_enc));
            noise_power=sum(abs(noise(:)).^2);
            signal_power=sum(abs(ACC_enc(:)).^2);
            noise=noise./sqrt(noise_power).*sqrt(signal_power)./SNR(snr_idx);
```


The image to be simulated (ground truth) is an axial slice of the brain. The reconstructed image shows a noisy image. These were shown in the following figure left and right.

```
figure;
imagesc(x); axis off image;
figure;
imagesc(Recon_opt); axis off image;
```

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_recon_2_x0_recon.png]]

The history of the iterative reconstruction was shown below. The first reconstruction is already the final reconstruction: no much difference in the four iterative calculations.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_recon_2_recon_history.png]]




