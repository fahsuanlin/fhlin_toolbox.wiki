Here are routines to reconstruct MR images using an iterative solver. The purpose is to reconstruct images based on data encoded by either spatially linear or nonlinear gradient fields, including [PatLoc](https://pubmed.ncbi.nlm.nih.gov/18299913/) or [O-space](https://pubmed.ncbi.nlm.nih.gov/20665789/?from_term=o-space+mri&from_pos=6) imaging.


## Definitions

**Note**: Please refer to the [page](https://github.com/fahsuanlin/fhlin_toolbox/wiki/MRI:-generalized-iterative-image-reconstruction-(I)) for the range for k-space coordinates and the strength of spatial encoding magnetic fields (gradients).

## MRI reconstruction: MRI with off-resonance artifact

[This code](https://drive.google.com/file/d/1fHGBaSLp6kZvWxpRoUUjxLRS4XJsvBRF/view?usp=sharing) simulated the MRI reconstruction with the presence of an off-resonance field, which was described as:

```
            %_______________________________________________________________           
            %off-resonance
            [xx, yy]=meshgrid(1:matrix{m_idx}(1), 1:matrix{m_idx}(2));
            rr=sqrt((yy-round(matrix{m_idx}(1)/8)).^2+(xx-round(matrix{m_idx}(2)/2)).^2);
            dF_general=fmri_scale(exp(-1.*rr./10).^(1),1,0).*100; %max. off-renance of 100 Hz
            dFt_general=yy.*1.*1e-3; % 1-ms echo spacing
            %_______________________________________________________________           


```
The distribution of the off-resonance field was denoted by `dF_general`. Specifically, its maximal value was 200 Hz. The location of the maximal off-resonance was around the midline (x-direction) close to the anterior part of the brain. This was intended to simulate the prominent off-resonance at the orbitofrontal cortex. Its distribution is shown here. 

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_offresonance_field.png]]

During image encoding (data acquisition), we simulated an EPI trajectory. In particular, the phase encoding direction was along the y-axis (anterior-posterior direction). We simulated the acquisition with an echo spacing of 1 ms. This echo spacing led to the accumulated time for magnetizations to accrue phase due to the off-resonance field, as described by `dFt_general`.  The following codes implemented the acquisition with and without off-resonance effect.

```
            [ACC_enc]=mri_patloc_tdr_forward_op('n_freq',matrix{m_idx}(2),'n_phase',matrix{m_idx}(1),'S',b1,'flag_display',1,'K_general',K_general,'G_general',G_general,'X',x0);
            [ACC_enc_offresonance]=mri_patloc_tdr_forward_op('n_freq',matrix{m_idx}(2),'n_phase',matrix{m_idx}(1),'S',b1,'flag_display',1,'K_general',K_general,'G_general',G_general,'X',x0,'dF_general',dF_general,'dFt_general',dFt_general);


```

In reconstruction, if you consider the off-resonance in both acquisition and reconstruction, then you can **restore** the image distortion. On the other hand, if the reconstruction ignore the presence of an off-resonance field, image distortion artifact occurs.

```
            %data were NOT encoded with off-resonance; recon did NOT consider the same off-resonance 
            [recon_opt,recon_history_opt,error_opt]=itdr4_core_ktraj_cg('n_freq',matrix{m_idx}(2),'n_phase',matrix{m_idx}(1),'Y',ACC_enc,'S',b1,'flag_display',0,'K_general',K_general,'G_general',G_general,'iteration_max',50,'epsilon',1e-80);
            %data were encoded with off-resonance; recon considered the same off-resonance 
            [recon_opt_er,recon_history_opt_er,error_opt_er]=itdr4_core_ktraj_cg('n_freq',matrix{m_idx}(2),'n_phase',matrix{m_idx}(1),'Y',ACC_enc_offresonance,'S',b1,'flag_display',0,'K_general',K_general,'G_general',G_general,'iteration_max',50,'epsilon',1e-80,'dF_general',dF_general,'dFt_general',dFt_general);
            %data were encoded with off-resonance; recon did NOT consider the same off-resonance 
            [recon_opt_e,recon_history_opt_e,error_opt_e]=itdr4_core_ktraj_cg('n_freq',matrix{m_idx}(2),'n_phase',matrix{m_idx}(1),'Y',ACC_enc_offresonance,'S',b1,'flag_display',0,'K_general',K_general,'G_general',G_general,'iteration_max',50,'epsilon',1e-80);

```


When data were encoded with the presence of an off-resonance field, while the reconstruction did not account for it, there was an off-resonance artifact. The following codes had two sets of the encoded data. The first one had no off-resonance effect, while the second one included the off-resonance effect. 

```
            % time-domain recon::encoding
            tic;
            [ACC_enc]=mri_patloc_tdr_forward_op('n_freq',matrix{m_idx}(2),'n_phase',matrix{m_idx}(1),'S',b1,'flag_display',1,'K_general',K_general,'G_general',G_general,'X',x0);
            [ACC_enc_offresonance]=mri_patloc_tdr_forward_op('n_freq',matrix{m_idx}(2),'n_phase',matrix{m_idx}(1),'S',b1,'flag_display',1,'K_general',K_general,'G_general',G_general,'X',x0,'dF_general',dF_general,'dFt_general',dFt_general);
            time_encoding_matrix=toc;
            
```
Ignoring the off-resonance field led to a reconstructed image with significant distortion around the location with strong off-resonance.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_offresonance_recon_100hz_eps1ms_R1.png]]

### Acceleration reduces the distortion

One way to reduce the image distortion due to off-resonance is to use accelerated acquisition. Namely, the phase accrued along a read-out train due to off-resonance is reduced. Therefore the distortion artifact can be suppressed. This is done by specifying the acceleration rate
```
R={
    [1 1],
    [2 1], %acceleration by 2x 
    [3 1], %acceleration by 3x 
    };
```

Without changing any other codes, the reconstructed image had much reduced distortion. This was because the **effective echo spacing** was reduced by half in R=[2 1].

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_offresonance_recon_100hz_eps0p5ms_R2.png]]

Further increase the acceleration rate to 3-fold (R=[3 1]) reduces the image distortion at the frontal region.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_offresonance_recon_100hz_eps0p33ms_R3.png]]

For a better comparison visually, reconstructions with no acceleration, 2-fold, and 3-fold accelerations are display with the image **without** off-resonance artifact in the following from the left to the right column. Visually the "compressed" brain in the frontal region becomes less prominent in higher accelerations (reduced effective echo-spacing).

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_offresonance_recon_100hz_blipup_R1R2R3orig.png]]

### Blipped-up and Blipped-down

One way to correct the image distortion due to off-resonance is to collect two sets of data. One set has the phase-encoded data from the "bottom" of the k-space, and the other set has the phase-encoded data from the "top" of the k-space. These two sets are referred as "blipped-up" and "blipped-down", respectively. In fact, these two sets of data have different ways to accrue the magnetization phase due to off-resonance. Therefore they had different effects.

To illustrate this phenomenon, [this code](https://drive.google.com/file/d/1ARzqJ7kSmicfz1vtcXuINWixL8V5lqZs/view?usp=sharing) simulated data sets with blipped up and blipped down. The following codes first simulated the trajectories and then acquisitions and reconstructions.

```
                k_phase_t_up=(k_phase-1)./R{r_idx}(1); %this is for the time integral of the off-resonance; in accelerated acquisitions, the effective time for phase accruel is reduced by R-multiple, where R is the acceleration rate
                k_phase_t_dn=(matrix{m_idx}(1)-k_phase)./R{r_idx}(1); %this is for the time integral of the off-resonance; in accelerated acquisitions, the effective time for phase accruel is reduced by R-multiple, where R is the acceleration rate

            ...

            dFt_general_up=k_phase_t_up(:).'.*1.*1e-3; % 1-ms echo spacing
            dFt_general_dn=k_phase_t_dn(:).'.*1.*1e-3; % 1-ms echo spacing

            ...

            [ACC_enc_offresonance_up]=mri_patloc_tdr_forward_op('n_freq',matrix{m_idx}(2),'n_phase',matrix{m_idx}(1),'S',b1,'flag_display',0,'K_general',K_general,'G_general',G_general,'X',x0,'dF_general',dF_general,'dFt_general',dFt_general_up);
            [ACC_enc_offresonance_dn]=mri_patloc_tdr_forward_op('n_freq',matrix{m_idx}(2),'n_phase',matrix{m_idx}(1),'S',b1,'flag_display',0,'K_general',K_general,'G_general',G_general,'X',x0,'dF_general',dF_general,'dFt_general',dFt_general_dn);

            ...


            [recon_opt_up,recon_history_opt_up,error_opt_up]=itdr4_core_ktraj_cg('n_freq',matrix{m_idx}(2),'n_phase',matrix{m_idx}(1),'Y',ACC_enc_offresonance_up,'S',b1,'flag_display',0,'K_general',K_general,'G_general',G_general,'iteration_max',50,'epsilon',1e-80);
            [recon_opt_dn,recon_history_opt_dn,error_opt_dn]=itdr4_core_ktraj_cg('n_freq',matrix{m_idx}(2),'n_phase',matrix{m_idx}(1),'Y',ACC_enc_offresonance_dn,'S',b1,'flag_display',0,'K_general',K_general,'G_general',G_general,'iteration_max',50,'epsilon',1e-80);


```

You can see images were either "compressed" or "stretched".  The image at the right is the reconstruction **without** any off-resonance artifact, while the images at left and middle are reconstructions with a blipped-up and blipped-down trajectory, respectively. The blipped-up and blipped-down trajectories cause compression and inflation of the image in the frontal region, respectively.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_offresonance_recon_100hz_blipup_down_none.png]]