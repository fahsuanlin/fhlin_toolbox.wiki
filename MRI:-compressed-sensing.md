Here are routines to reconstruct MR images using an iterative solver. The purpose is to reconstruct images based on data encoded by either spatially linear or nonlinear gradient fields, including [PatLoc](https://pubmed.ncbi.nlm.nih.gov/18299913/) or [O-space](https://pubmed.ncbi.nlm.nih.gov/20665789/?from_term=o-space+mri&from_pos=6) imaging.


## Definitions

**Note**: Please refer to the [page](https://github.com/fahsuanlin/fhlin_toolbox/wiki/MRI:-generalized-iterative-image-reconstruction-(I)) for the range for k-space coordinates and the strength of spatial encoding magnetic fields (gradients).

## MRI reconstruction: compressed sensing
[This example](https://drive.google.com/file/d/177T7xLqxY4wzQEq8PXEvff96rRV3JbMc/view?usp=sharing) uses the compressed sensing (CS) method to reconstruct an image using an eight-channel coil array with the 2x2-fold acceleration and relatively low SNR (10). Specifically, CS-MRI takes the L-1 norm of the sparse transformed (such as wavelet transform) image as the regularizer in the image reconstruction to recover "compressible" image with reduced data samples. The L-1 norm minimization is implemented by iteratively re-weighted least squares.






We first specified the acceleration rate and SNR for this simulation.

```
R={
    [2 2],
    };

...

SNR=[10]; %amplitude SNR

```

Then the simulated acquisition and image reconstruction followed other examples. However, we provide a spatial prior `x0` to see how this information is going to change the outcome.

```
[recon_opt_x0,recon_history_opt_x0,error_opt_x0]=itdr4_core_ktraj_cg('n_freq',matrix{m_idx}(2),'n_phase',matrix{m_idx}(1),'Y',ACC_enc,'S',b1,'flag_display',1,'X0',x0,'lambda',1e-7,'K_general',K_general,'G_general',G_general,'iteration_max',50,'epsilon',1e-80);
[recon_opt,recon_history_opt,error_opt]=itdr4_core_ktraj_cg('n_freq',matrix{m_idx}(2),'n_phase',matrix{m_idx}(1),'Y',ACC_enc,'S',b1,'flag_display',1,'K_general',K_general,'G_general',G_general,'iteration_max',50,'epsilon',1e-80);

```

The reconstruction `recon_opt_x0` is regularized to the provided spatial prior `x0`. 

**Note**: A regularization parameter must be provided. Here we chose it to be 10<sup>-7</sup>. Tuning this number can impact the reconstruction significantly. 

The other reconstruction did not have any spatial prior. The left, middle, and right images are reconstructions of data **without** any noise, with noise such that SNR = 10, and with noise (SNR = 10) but a spatial prior about the exact solution is provided, respectively. Providing a correct prior suppresses the noise at the center of the FOV (comparing between the middle and right image).

Reconstructed images are shown here. 

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_recon_prior_orig_noprior_priorlambda1en7.png]]

**Note**: Here we provide the **exact** solution as the spatial prior. However, this situation should never happen in the real world. Providing a prior deviating from the true solution causes biases. It is essential to choose your prior and the regularization parameter (&lambda) wisely. 



 


