Here are routines to reconstruct MR images using an iterative solver. The purpose is to reconstruct images based on data encoded by either spatially linear or nonlinear gradient fields, including [PatLoc](https://pubmed.ncbi.nlm.nih.gov/18299913/) or [O-space](https://pubmed.ncbi.nlm.nih.gov/20665789/?from_term=o-space+mri&from_pos=6) imaging.


## Definitions

**Note**: Please refer to the [page](https://github.com/fahsuanlin/fhlin_toolbox/wiki/MRI:-generalized-iterative-image-reconstruction-(I)) for the range for k-space coordinates and the strength of spatial encoding magnetic fields (gradients).

## MRI reconstruction: accelerated imaging with a spatial prior
[This example](https://drive.google.com/file/d/177T7xLqxY4wzQEq8PXEvff96rRV3JbMc/view?usp=sharing) reconstructs an image using an eight-channel coil array with the 2x2-fold acceleration and relatively low SNR (10). Without any other prior knowledge, the reconstructed image can be noisy. However, if a correct spatial prior is provided, the reconstructed image can have a higher quality.

We first specified the acceleration rate and SNR for this simulation.

```
R={
    [2 2],
    };

...

SNR=[10]; %amplitude SNR

```
When incorporating a spatial prior, a regularization constant is needed to trade-off between the discrepancy between measured and modeled data and the 'prior cost'. Estimating a good regularization constant is not an easy job. Typically it involves trials and errors. However, it has been suggested that the largest singular value of the system relating between the measurements and the unknown image to be solved can be a good hint. Here we use the power iteration approach to estimate the largest singular value.

```
            [lambda_est,lambda_est_history]=itdr6_core_ktraj_itr('n_freq',matrix{m_idx}(2),'n_phase',matrix{m_idx}(1),'Y',ACC_enc,'S',b1,'flag_display',1,'X0',x0,'K_general',K_general,'G_general',G_general,'iteration_max',20,'epsilon',1e-80);

```

The regularization parameter in the following was arbitarily set to the 1/10 of this `lambda_est`.

To bias the reconstruction toward a specified prior, we need to set this prior explicitly. Here, we provided a spatial prior `x0`, the true answer that generated the simulated measurements, to see how this information "guide" the reconstruction. For comparison, we also reconstructed an image without any prior information.

```
            [recon_opt_no_reg,recon_history_opt_no_reg,error_opt_no_reg]=itdr6_core_ktraj_cg('n_freq',matrix{m_idx}(2),'n_phase',matrix{m_idx}(1),'Y',ACC_enc,'S',b1,'flag_display',1,'K_general',K_general,'G_general',G_general,'iteration_max',20,'epsilon',1e-80);
            [recon_opt_reg_x0,recon_history_opt_reg_x0,error_opt_reg_x0]=itdr6_core_ktraj_cg('n_freq',matrix{m_idx}(2),'n_phase',matrix{m_idx}(1),'Y',ACC_enc,'S',b1,'flag_display',1,'X0',x0,'lambda',lambda_est./10,'K_general',K_general,'G_general',G_general,'iteration_max',20,'epsilon',1e-80);


```
The reconstruction `recon_opt_no_reg` is not biased by the spatial prior. The reconstruction `recon_opt_reg_x0` is regularized to the provided spatial prior `x0`. 


The other reconstruction did not have any spatial prior. The left, middle, and right images are reconstructions of data **without** any noise, with noise such that SNR = 10, and with noise (SNR = 10) but a spatial prior about the exact solution is provided, respectively. Providing a correct prior suppresses the noise at the center of the FOV (comparing between the middle and right image).

Reconstructed images are shown here. 

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_recon_prior_orig_noprior_priorlambda1en7.png]]

Here we provided the **exact** solution as the spatial prior. However, this situation should never happen in the real world. A common spatial prior in practice is an image of 'zeros'. 

```
         [recon_opt_reg_0,recon_history_opt_reg_0,error_opt_reg_0]=itdr6_core_ktraj_cg('n_freq',matrix{m_idx}(2),'n_phase',matrix{m_idx}(1),'Y',ACC_enc,'S',b1,'flag_display',1,'X0',zeros(size(x0)),'lambda',lambda_est./10,'K_general',K_general,'G_general',G_general,'iteration_max',20,'epsilon',1e-80);
```

The spatial prior can be represented in other domains. Two common choices are measuring the `sparsity` of the reconstructed image in the wavelet domain or the `smoothness` of the reconstructed image.

```
         [recon_opt_reg_wavelet_0,recon_history_opt_reg_wavelet_0,error_opt_reg_wavelet_0]=itdr6_core_ktraj_cg('n_freq',matrix{m_idx}(2),'n_phase',matrix{m_idx}(1),'Y',ACC_enc,'S',b1,'flag_display',1,'X0',zeros(size(x0)),'lambda',lambda_est./10,'K_general',K_general,'G_general',G_general,'iteration_max',20,'epsilon',1e-80,'sparse_tx','cs');
         [recon_opt_reg_del2_0,recon_history_opt_reg_del2_0,error_opt_reg_del2_0]=itdr6_core_ktraj_cg('n_freq',matrix{m_idx}(2),'n_phase',matrix{m_idx}(1),'Y',ACC_enc,'S',b1,'flag_display',1,'X0',zeros(size(x0)),'lambda',lambda_est./10,'K_general',K_general,'G_general',G_general,'iteration_max',20,'epsilon',1e-80,'sparse_tx','del2');

```



 Providing a prior deviating from the true solution causes biases. It is essential to choose your prior and the regularization parameter (&lambda) wisely. 



 


