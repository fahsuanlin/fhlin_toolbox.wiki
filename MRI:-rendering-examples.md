## Show both surface and volume images

```
close all; clear all;

targ=MRIread('/Applications/freesurfer/subjects/fsaverage/mri/orig.mgz');
subject='fsaverage';

targ_reg=eye(4);
etc_render_fsbrain('surf','orig','vol_reg',targ_reg,'vol',targ,'subject',subject,'hemi','rh');
return;
```

## Show registration between fMRI and structural MRI

```
close all; clear all;

targ=MRIread('/Users/fhlin_admin/workspace/7t_music_skku/subjects/SUB4A/mri/orig.mgz');
subject='SUB4A';

targ_reg=eye(4);

f=MRIread('../unpack/bold/009/fmcprstc.nii.gz');


% do registration between pre- and post-OP by the following command:
%
% cd /Users/fhlin_admin/workspace/seeg/subjects/s057/tmp
% bbregister --s s057 --mov ../../../s057/DTI/nodif_brain.nii.gz --init-coreg --reg register.dat --t2
% 
% %check registration
% tkregisterfv --mov ../../../s057/DTI/nodif_brain.nii.gz --reg register.dat --surfs

f_reg=etc_read_xfm('file_xfm','bb_register_009.dat');

f_t=MRIvol2vol(f,targ,f_reg);

%load the Talairach transformation matrix from the "pre-OP" data
talxfm=etc_read_xfm('file_xfm','/Users/fhlin_admin/workspace/7t_music_skku/subjects/SUB4A/mri/transforms/talairach.xfm'); %for MAC/Linux
%talxfm=etc_read_xfm('file_xfm','D:\fhlin\Users\fhlin_admin\workspace\7t_music_skku\subjects\SUB4A\mri\transforms\talairach.xfm'); %for PC

etc_render_fsbrain('surf','orig','hemi','rh','subject',subject,'vol',targ,'overlay_vol',f_t,'overlay_threshold',[20 50]); 

return;
```