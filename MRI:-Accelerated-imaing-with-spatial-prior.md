Here are routines to reconstruct MR images using an iterative solver. The purpose is to reconstruct images based on data encoded by either spatially linear or nonlinear gradient fields, including [PatLoc](https://pubmed.ncbi.nlm.nih.gov/18299913/) or [O-space](https://pubmed.ncbi.nlm.nih.gov/20665789/?from_term=o-space+mri&from_pos=6) imaging.


## Definitions

**Note**: Please refer to the [page](https://github.com/fahsuanlin/fhlin_toolbox/wiki/MRI:-generalized-iterative-image-reconstruction-(I)) for the range for k-space coordinates and the strength of spatial encoding magnetic fields (gradients).

## MRI reconstruction: accelerated imaging with a spatial prior
[This example]() reconstructs an image using an eight-channel coil array. It samples the k-space data sparsely by skipping one sample in both k<sub>x</sub> and k<sub>y</sub> in a rectilinear Cartesian k-space.  


### Reconstruction
The history of the iterative reconstruction was shown below. It took 16 iterations to converge. A significant difference can be found between the first (upper left) and the last (lower right) reconstruction.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_recon_8ch_history.png]]


 


