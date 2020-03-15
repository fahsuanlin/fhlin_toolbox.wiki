# SEEG: register electrodes to MRI with the guidance by CT 

Here are steps to use CT to guide the registration of SEEG electrode contacts.

## Step 1: Working environment and file preparation 
Make sure that you have MRI (orig volume) collected before and after the implantation and CT at the same place. Here we prepared all files in the NIFTI (.nii) format.
```
% mkdir CT
% cd CT
% mri_convert $SUBJECTS_DIR/s031/mri/orig.mgz preMR_orig.nii
% mri_convert $SUBJECTS_DIR/s031_post/mri/orig.mgz postMR_orig.nii
% ls s031_postCT-0002-00001-000001.nii
```
## Step 2: CT and pre-surgery MRI registration 
We used `flirt` in FSL to do the registration.
```
% flirt -in s031_postCT-0002-00001-000001.nii -ref preMR_orig.nii -out CT_preMR.nii -omat CT_preMR.mat -dof 6
```
## Step 3: CT and post-surgery MRI registration 
We used `flirt` in FSL to do the registration. 
```
% flirt -in s031_postCT-0002-00001-000001.nii -ref postMR_orig.nii -out CT_postMR.nii -omat CT_postMR.mat -dof 6
```

Note that the post-surgery MRI can be more distorted. And the post-surgery MRI was acquired from a 1.5 T scanner, instead of from a 3T scanner as pre-surgery MRI. Thus, we initialized the registration matrix with the one from the pre-surgery MRI registration limited the registration search range.
```
% flirt -in s031_postCT-0002-00001-000001.nii -ref postMR_orig.nii -out CT_postMR.nii -omat CT_postMR.mat -dof 6 -init CT_preMR.mat -searchrx -10 10 -searchry -10 10 -searchrz -10 10

```
## Step 4: Examine the co-registration between CT and MRI 
Use the `freeview` from FreeSurfer to examine the co-registration between CT and pre-surgery MRI and between CT and post-surgery MRI, separately.

```
% tkregisterfv --s s031 --mov ./CT_preMR.nii.gz --reg identity
% tkregisterfv --s s031_post --mov ./CT_postMR.nii.gz --reg identity --surfs
```

Take the CT image as an overlay image and use the "heat" colormap, you can see locations of electrode contacts in yellow/red on top of the MRI in grayscale. Here is the snapshot of the co-registration between CT and pre-surgery MRI at a coronal slice. The reddish boundary was the skull from CT. The co-registration between CT and MRI can be verified visually.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/CT_preMR_examine.png]]

Examine the co-registration between CT and post-surgery MRI similarly. The co-registration, in this case, worked reasonably after initializing the registration matrix and limiting the search range. 

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/CT_postMR_examine.png]]

**NOTE**: 
