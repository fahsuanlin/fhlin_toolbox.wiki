# SEEG: register electrodes to MRI with the guidance by CT 

Here are steps to use CT to guide the registration of SEEG electrode contacts. The same procedure can be used to visualize the overlap between images before and after brain resection for epilepsy patients.

## Step 1: Prepare working environment and files 
Make sure that you have MRI (orig volume) collected before and after the implantation and CT at the same place. Here we prepared all files in the NIFTI (.nii) format.
```
% mkdir CT
% cd CT
% mri_convert $SUBJECTS_DIR/s031/mri/orig.mgz preMR_orig.nii
% mri_convert $SUBJECTS_DIR/s031_post/mri/orig.mgz postMR_orig.nii
% ls s031_postCT-0002-00001-000001.nii
```
## Step 2: Co-register between CT and pre-surgery MRI  
We used `flirt` in FSL to do the registration.
```
% flirt -in s031_postCT-0002-00001-000001.nii -ref preMR_orig.nii -out CT_preMR.nii -omat CT_preMR.mat -dof 6
```
## Step 3: Co-register between CT and post-surgery MRI  

We used `flirt` in FSL to do the registration. 

```
flirt -in s031_postCT-0002-00001-000001.nii -ref postMR_orig.nii -out CT_postMR.nii -omat CT_postMR.mat -dof 6
```

**NOTE:** This method has been working with data from Sickkids (May 2026).

```
flirt -in postop_ct.nii.gz -ref preop_mri.nii.gz -omat ct_to_mri.mat -cost mutualinfo -searchcost mutualinfo -dof 6 -out ct_in_mri_space.nii.gz
```

Then convert FSL mat to FreeSurfer register.dat format

```
lta_convert --infsl ct_to_mri.mat --src postop_ct.nii.gz --trg preop_mri.nii.gz --outreg register_fsl.dat
```

### 3.1  limit search range

The post-surgery MRI can be more distorted. And the post-surgery MRI was acquired from a 1.5 T scanner, instead of from a 3T scanner as pre-surgery MRI. Thus, we initialized the registration matrix with the one from the pre-surgery MRI registration limited the registration search range.
```
% flirt -in s031_postCT-0002-00001-000001.nii -ref postMR_orig.nii -out CT_postMR.nii -omat CT_postMR.mat -dof 6 -init CT_preMR.mat -searchrx -10 10 -searchry -10 10 -searchrz -10 10
```

### 3.2 bb_register in FreeSurfer

FreeSurfer's bb_register can be quite helpful when sometimes flirt does not work.
```
% bbregister --s s031 --mov s031_postCT-0002-00001-000001.nii --init-best-rr --reg ./register.dat --t1
```

bbregister can be buggy if initial registration is supplied. When providing an initial registration matrix in lta format, it will be useful to convert it to classical dat format:

```
lta_convert --inlta ./register_init.dat.lta --outreg ./register_init_fixed.dat --subject SK-15 
```

Then run bbregster:

```
bbregister --s SK-15 --mov ../CT/SEEG-SK-15_1.30_4yrs-10yrs_HEAD_HELICAL_-_MAR_Nick_20200113123835_6.nii.gz --init-reg ./register_init_fixed.dat --reg ./register.dat --t1
```

Always examine the result:

```
tkregisterfv --mov ../CT/SEEG-SK-15_1.30_4yrs-10yrs_HEAD_HELICAL_-_MAR_Nick_20200113123835_6.nii.gz --reg ./register.dat --surfs --sd /Users/fhlin/workspace/seeg_sickkids/subjects/
```


## Step 4: Examine the co-registration between CT and MRI 
Use the `freeview` from FreeSurfer to examine the co-registration between CT and pre-surgery MRI and between CT and post-surgery MRI, separately.

```
% tkregisterfv --s s031 --mov ./CT_preMR.nii.gz --reg identity
% tkregisterfv --s s031_post --mov ./CT_postMR.nii.gz --reg identity --surfs
```
**NOTE**: If you use bb_register,  here is the command to examine results.

```
% tkregisterfv --mov s031_postCT-0002-00001-000001.nii  --reg register.dat --surfs
```
Take the CT image as an overlay image and use the "heat" colormap, you can see locations of electrode contacts in yellow/red on top of the MRI in grayscale. Here is the snapshot of the co-registration between CT and pre-surgery MRI at a coronal slice. The reddish boundary was the skull from CT. The co-registration between CT and MRI can be verified visually.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/CT_preMR_examine.png]]

Examine the co-registration between CT and post-surgery MRI similarly. The co-registration, in this case, worked reasonably after initializing the registration matrix and limiting the search range. 

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/CT_postMR_examine.png]]


## Step 5: Label electrodes in Matlab 

Use the following script to incorporate CT as an overlay for MRI to guide the localization of electrodes in Matlab.

```
close all; clear all;
clear global  etc_render_fsbrain;

setenv('SUBJECTS_DIR','/Users/fhlin_admin/workspace/seeg/subjects/');

mri=MRIread('/Users/fhlin_admin/workspace/seeg/subjects/s031/mri/orig.mgz'); %for MAC/Linux
%mri=etc_MRIread('D:\My\path\to\subjects\s031\mri\orig.mgz'); %for PC

mri_post=MRIread('/Users/fhlin_admin/workspace/seeg/subjects/s031_post/mri/orig.mgz'); %for MAC/Linux
%mri_post=etc_MRIread('D:\My\path\to\subjects\s031_post\mri\orig.mgz'); %for PC

mri=MRIread('/Users/fhlin_admin/workspace/seeg/subjects/s031/mri/orig.mgz'); %for MAC/Linux
%mri=etc_MRIread('D:\My\path\to\subjects\s031\mri\orig.mgz'); %for PC

CT=MRIread('/Users/fhlin_admin/workspace/seeg/s031/CT/CT_postMR.nii.gz');
%CT=etc_MRIread('D:\My\path\to\s031\CT\CT_postMR.nii.gz'); %for PC

xfm=etc_read_xfm('file_xfm','/Users/fhlin_admin/workspace/seeg/subjects/s031_post/tmp/register.dat'); %for MAC/Linux
%xfm=etc_read_xfm('file_xfm','D:\My\path\tosubjects\s031_post\tmp\register.dat'); %for PC

%load the Talairach transformation matrix from the "pre-OP" data
talxfm=etc_read_xfm('file_xfm','/Users/fhlin_admin/workspace/seeg/subjects/s031/mri/transforms/talairach.xfm'); %for MAC/Linux
%talxfm=etc_read_xfm('file_xfm','D:\My\path\to\subjects\s031\mri\transforms\talairach.xfm'); %for PC

%without specified electrode
etc_render_fsbrain('surf','orig','hemi','rh','subject','s031_post','vol',mri_post,'vol_pre_xfm',(mri.vox2ras)*inv(mri.tkrvox2ras)*inv(xfm)*(mri_post.tkrvox2ras)*inv(mri_post.vox2ras),'talxfm',(talxfm),'alpha',0.03,'overlay_vol',CT,'overlay_threshold',[1500 2000]);
```
Load/localizae electrodes and adjust the colors of electrodes. Here is an example of showing the T electrode with location suggested by CT (in yellow overlay) with the registered electrode contacts (in green) on top of the post-surgery MRI in the grayscale.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/CT_postMR_register.png]]

**NOTE**: You can switch off the CT guidance by ignoring the CT "overlay". This is done by enabling the `truncate positive overlay` option in the display GUI (by pressing "g" in the brain surface window).

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/CT_postMR_register_ignoreCT_guisetup.png]]