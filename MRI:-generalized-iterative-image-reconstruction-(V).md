Here are routines to reconstruct MR images using an iterative solver. The purpose is to reconstruct images based on data encoded by either spatially linear or nonlinear gradient fields, including [PatLoc](https://pubmed.ncbi.nlm.nih.gov/18299913/) or [O-space](https://pubmed.ncbi.nlm.nih.gov/20665789/?from_term=o-space+mri&from_pos=6) imaging.


## Definitions

**Note**: Please refer to the [page](https://github.com/fahsuanlin/fhlin_toolbox/wiki/MRI:-generalized-iterative-image-reconstruction-(I)) for the range for k-space coordinates and the strength of spatial encoding magnetic fields (gradients).

## MRI reconstruction: MRI by nonlinear spatial encoding magnetic fields

### PatLoc

[This code](https://drive.google.com/file/d/1Pdpnrabu8fO9JoKzjda7yEgD5fBNvB5O/view?usp=sharing) simulated the MRI acquisition and reconstruction using a PatLoc spatial encoding magnetic (SEM) fields.

The SEM's were specified here.
```
        load('patloc_8ch.mat');
        b1_z=squeeze(b1_z(:,:,3,:));;

        ......

        for i=1:8
            bz_tmp=imresize(b1_z(:,:,i),matrix{1},'bilinear');
            Bz(:,:,i)=bz_tmp;
        end;
        bz=Bz;
        %patloc SEMs
        for i=1:8
            b(:,i)=reshape(bz(:,:,i),[size(bz,1)*size(bz,2),1]);
        end;
        [v,s,u]=svd(b,0);
        for g_idx=1:8
            gg=zeros(size(bz,1),size(bz,2));
            for i=1:8
                gg=gg+u(i,g_idx).*bz(:,:,i);
            end;
            G_general(:,:,g_idx)=reshape(fmri_scale(gg(:),ceil(n_freq/2)-1,-floor(n_freq/2),mask_circle(:)),[matrix{m_idx}(1) matrix{m_idx}(2)]);
        end;
        G_general=G_general(:,:,[4:5]);

```

Two sets of SEMs are shown here.
[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_recon_patloc_sem.png]]


Here is the result of the reconstructed image over iterations.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/recon_patloc.gif]]

Specifying the acceleration rate to be 2x2 down-samples the k-space data along at two dimensions by 2.
```
R={
    [2 2],
    };
```

Here is the result of the reconstructed image over iterations.
[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/recon_patloc_2x2.gif]]

### O-space

[This code](https://drive.google.com/file/d/1UVgn4lM2JKEP4FrnmIL9VPOV-z1lC9HF/view?usp=sharing) simulated the MRI acquisition and reconstruction using a radial trajectory. 

The k-space coordinates were taken from [here](https://web.stanford.edu/class/rad229/Matlab.html). We arbitrarily took the first leave of the spiral and scaled it by 0.6.

```
            %spiral trajectory from https://web.stanford.edu/class/rad229/Matlab.html
            load('spiral.mat');
            k_traj=ksp(:,1); %only the first leaf
 
            ...

            %sampling of gradient-field encoded data
            for g_idx=1:1
                
                kx=real(k_traj);
                ky=imag(k_traj);
                               
                kx=kx/(max(abs(real(k_traj)))).*.6;
                ky=ky./(max(abs(imag(k_traj)))).*.6;
                
                K_general=[kx(:) ky(:)];
            end;

```

This corresponds to the k-space sampling pattern shown below.
[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_recon_spiral_k_full.png]]


Here is the result of the reconstructed image over iterations.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/recon_8ch_spiral.gif]]


 


