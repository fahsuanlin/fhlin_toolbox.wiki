Here are routines to reconstruct MR images using an iterative solver. The purpose is to reconstruct images based on data encoded by either spatially linear or nonlinear gradient fields, including [PatLoc](https://pubmed.ncbi.nlm.nih.gov/18299913/) or [O-space](https://pubmed.ncbi.nlm.nih.gov/20665789/?from_term=o-space+mri&from_pos=6) imaging.


## Definitions

**Note**: Please refer to the [page](https://github.com/fahsuanlin/fhlin_toolbox/wiki/MRI:-generalized-iterative-image-reconstruction-(I)) for the range for k-space coordinates and the strength of spatial encoding magnetic fields (gradients).

## MRI reconstruction: accelerated imaging in a non-Cartesian trajectory 

### Radial trajectory

[This code]() simulated the MRI acquisition and reconstruction using a radial trajectory. 

The k-space coordinates were specified here.
```
            %sampling of gradient-field encoded data
            for g_idx=1:1
                rr=[1:R{r_idx}(1):n_phase1];
                k_r=((rr-1)-n_phase1./2)./n_phase1.*2;
                theta=[0:R{r_idx}(2):(n_freq-1)]./n_freq.*pi;
                k_freq=[];
                k_phase1=[];
                for theta_idx=1:length(theta)
                    k_freq=cat(2,k_freq,k_r.*cos(theta(theta_idx)));
                    k_phase1=cat(2,k_phase1,k_r.*sin(theta(theta_idx)));
                end;
                K_general=[k_phase1(:) k_freq(:)];
            end;
```
This corresponds to the k-space sampling pattern shown below.
[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/recon_8ch_radial.gif]]


```
Here is the result of the reconstructed image over iterations.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_recon_radial_k_full.png]]

Specifying the acceleration rate to be 2x2 down-samples the k-space data along both radial and angular directions by 2.
```
R={
    [2 2],
    };
```

Here is the result of the reconstructed image over iterations.
[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/recon_8ch_radial_2x2.gif]]

### Spiral trajectory



### Sensitivity maps
The sensitivity map for each coil was loaded from the data `b1_8ch.mat`. The complex-valued coil sensitivity maps were calculated based on [simulations using Biot-Savart's law](https://github.com/fahsuanlin/fhlin_toolbox/wiki/MRI:-magnetic-field-distributions-by-Biot-Savart%E2%80%99s-law).

```
load b1_8ch.mat; %coil sensitivity maps
```
The coil sensitivity maps were complex-valued. The absolute values and phases are displayed.
[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_recon_8ch_b1_abs.png]]
[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_recon_8ch_b1_phase.png]]

Then the underlying image `x` was spatially modulated by coil sensitivity maps.

```
        %setting up sensitivity maps
        for i=1:8
            b1_tmp=imresize(b1(:,:,i),matrix{1});
            B1(:,:,i)=b1_tmp;
        end;
        b1=B1;
...
        for i=1:8
            ORIG(:,:,i)=imresize(x.*b1(:,:,i),matrix{m_idx});
        end;
        
```

### k-space sampling pattern
The sampling in the k-space was simulated to skip one sample in both k<sub>x</sub> and k<sub>y</sub>.

```
            %sampling of gradient-field encoded data
            for g_idx=1:1
                K{g_idx}=zeros(n_phase1,n_freq);
                K{g_idx}(1:R{r_idx}(1):end,1:R{r_idx}(2):end)=1;
                
                [k_phase1,k_freq, k_phase2]=ind2sub(matrix{1},find(K{g_idx}));
                
                k_phase1=((k_phase1-1)-n_phase1./2)./n_phase1.*2;
                k_freq=((k_freq-1)-n_freq./2)./n_freq.*2;
                K_general=[k_phase1(:) k_freq(:)];
            end;
``` 
### Reconstruction
The history of the iterative reconstruction was shown below. It took 16 iterations to converge. A significant difference can be found between the first (upper left) and the last (lower right) reconstruction.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_recon_8ch_history.png]]


### Noise amplification
As the image reconstruction can be considered as an estimation process, there is uncertainty in the reconstructed image due to the estimation procedure. This uncertainly can be analytically quantified because image reconstruction is a linear process. Furthermore, the uncertainty in the image reconstruction can be represented as a map to illustrate how the uncertainty varies across locations. The **'geometry factor' (g-factor)** can be expressed by the encoding matrix, <b>E</b>. We use <b>y</b> to represent the encoded MRI signal by the spatial encoding magnetic fields and a k-space sampling pattern. We use <b>x</b> to express the magnetization distribution. Together we have the following linear equation.

<b>y</b> = <b>E</b><b>x</b>.

The g-factor is

g<sub>r</sub> = sqrt(diag(<b>E<sup>T</sup>E</b>))<sub>r</sub> * sqrt(diag((<b>E<sup>T</sup>E</b>)<sup>-1</sup>)<sub>r</sub>),

where the subscript r is an index to the image voxel. diag(.)<sub>r</sub> indicates the operation to take the diagonal entries from a matrix operand and then to extract the value corresponding to the location indexed by r. The subscript T represents the Hermittian operation (complex conjugate and trnaspose) of a matrix.

Without any regularization, g-factor is equal or larger than 1. The larger the g-factor, the worse the signal-to-noise ratio (SNR). Sometimes people use 1/g-factor to quantify the efficiency of the accelerated imaging as a smaller value corresponds to a lower efficiency (SNR).

### g-factor calculation in practice
In our calculation, there are two ways to derive the g-factor map. The first one is to explicitly calculate the encoding matrix <b>E</b>. This is done by the following codes.


```
            %_______________________________________________________________          
            % g-factor 
            tic;
            [ACC_enc, E_enc]=mri_patloc_tdr_forward('n_freq',matrix{m_idx}(2),'n_phase',matrix{m_idx}(1),'S',b1,'flag_display',1,'K_general',K_general,'G_general',G_general,'X',x0);
            time_encoding_matrix=toc;
            E_matrix=E_enc'*E_enc;
            En_matrix=eye(size(E_matrix));
            power_signal=trace(E_matrix);
            power_noise=trace(En_matrix);
            lambda=power_signal./power_noise.*En_matrix./SNR./SNR;
            E_matrx=E_matrix+lambda.*En_matrix;
            gfactor=sqrt(real(diag(E_matrix)).*real(diag(inv(E_matrix))));
            gfactor=reshape(gfactor,matrix{1});
            time_gfactor=toc;
            %_______________________________________________________________          

```
[This script](https://drive.google.com/file/d/1ZheAq3lqr2UzZ2Y8ovEkYhgxsSnkYRfQ/view?usp=sharing) implements the codes above. If you run it, you will find that it takes quite a while, because the matrix size is large: the size of the encoding matrix will be (N x N / R x N<sub>ch</sub>)-by-(N x N), where N is the image matrix, R is the acceleration rate, and N<sub>ch</sub> denotes the number of channels in a receiver coil array. 
**Note**: We used a smaller image matrix (64 x 64) here in order to accelerate the g-factor calculation. The other trick is to separate image voxels into mutually exclusive sets. In other words, instead of estimating the g-factor across the whole FOV at once, you may repetitively calculate g-factors at each set of image voxels that are aliased together because of sub-sampling. Such a set should be much smaller than the whole image. This is feasible mostly for Cartesian sampling with the acceleration rate in integer multiples. Other trajectories, such as radial and spiral, may not work.
  
**Note**: Here the encoding matrix was calculated explicitly by the function `mri_patloc_tdr_forward`, which is different from the function `mri_patloc_tdr_forward_op` at the beginning of this page. The difference was that `mri_patloc_tdr_forward_op` **did NOT** calculate the encoding matrix. Instead, it implemented the encoding process by calculations.

If you run the codes with patience, a g-factor map (`gfactor`) can be calculated and displayed.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_recon_8ch_gfactor.png]]

The other approach to calculate the g-factor is to use the iterative solver. Here is the trick:

```
            g_1=zeros(matrix{1});
            g_2=zeros(matrix{1});
            mm=zeros(matrix{1});
            %only calculate a fraction of image voxels because the
            %computation is slow!
            mm(1:4:end,1:4:end)=1;
            ll=find(mm(:));
            tic;
            g_1_tmp=zeros(length(ll),1);
            g_2_tmp=zeros(length(ll),1);
            parfor v_idx=1:length(ll)
                fprintf('[%04d|%04d]:: %1.1f%%...\r',v_idx,length(ll),v_idx./length(ll).*100);
                b=zeros(matrix{1});
                b(ll(v_idx))=1;
                [recon,recon_history_optd0,d0,g2]=itdr4_core_ktraj_cg('n_freq',matrix{m_idx}(2),'n_phase',matrix{m_idx}(1),'Y',{b},'S',b1,'flag_display',0,'K_general',K_general,'G_general',G_general,'iteration_max',20,'epsilon',1e-80,'flag_cg_gfactor',1);
                g_1_tmp(v_idx)=recon(ll(v_idx));
                g_2_tmp(v_idx)=g2(ll(v_idx));
            end;
            g_1(ll)=g_1_tmp(:);
            g_2(ll)=g_2_tmp(:);
            t_cpu=toc;
            fprintf('\n');
            gfactor=sqrt(real(g_1).*real(g_2));
```

Namely, g-factor is calculated pixel-by-pixel. Therefore, NxN image reconstructions are needed to calculate the g-factor map. While this takes a long time, the advantage is that you do NOT need to provide the encoding matrix explicitly. [This code](https://drive.google.com/file/d/1ZrOxK3_Ok3hTrf0yplZBMRXNWWTxyoon/view?usp=sharing) implements the iterative approach for g-factor calculation.

 


