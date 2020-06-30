Here are routines to reconstruct MR images using an iterative solver. The purpose is to reconstruct images based on data encoded by either spatially linear or nonlinear gradient fields, including [PatLoc](https://pubmed.ncbi.nlm.nih.gov/18299913/) or [O-space](https://pubmed.ncbi.nlm.nih.gov/20665789/?from_term=o-space+mri&from_pos=6) imaging.


## Definitions
To satisfy the Nyquist sampling, the range of the (linear) gradient field and the k-space coordinates must be within the following ranges. Note that the maximum and the minimum of the (linear) gradient field depends on the image matrix size.

For an image matrix of n-by-n, the ranges for (linear) gradient fields and k-space coordinates are:
* Linear gradient fields: [-n/2 n/2-1]
* K-space coordinate: [-1 1)

For example, for an image of 128-by-128 pixels, the minimum and the maximum of the (linear) gradient fields are -64 and 63, respectively. The minimum and the maximum of the k-space coordinates are -1 and 0.9844 (1 - 1/64), respectively. 

## MRI reconstruction: fully sampled data in a Cartesian trajectory with a volume coil
[This example](https://drive.google.com/file/d/1Yt5a1h7sODBq7s2_TchD_rgU_8x-5LYw/view?usp=sharing) reconstructs an image using a one-channel coil with a homogeneous sensitivity map. It samples data in a rectilinear Cartesian k-space with full sampling.

The following shows the linear gradient fields along the x (left-right) and y (up-down) directions. Note that the maximum and the minimum values matches the requirement of Nyquist sampling ([-64 +63] for an image matrix of 128-by-128 pixels).

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_linear_g.png]]

The k-space sampling pattern can be shown by the following.

```
plot(K_general(:,1),K_general(:,2),'b.')
```
[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_full_kspace.png]]

The zoom-in figure better illustrates the discrete sampling of the k-space in k<sub>x</sub> (left-right) and k<sub>y</sub> (up-down) directions.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_full_kspace_zoom.png]]

The image to be simulated (ground truth) is an axial slice of the brain. The reconstructed image shows a  visually identical image. These were shown in the following figure left and right.

```
figure;
imagesc(x); axis off image;
figure;
imagesc(Recon_opt); axis off image;
```


[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_x0_recon.png]]

The history of the iterative reconstruction was shown below. The first reconstruction is already the final reconstruction: no much difference in the four iterative calculations.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_recon_1_recon_history.png]]

The reconstruction shows 


