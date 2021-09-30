# SEEG: view registered electrodes 

Registered electrodes can be visualized in both cortical surfaces and brain volumes and surfaces reconstructed by FreeSufer. The example script can be [downloaded here](https://drive.google.com/open?id=1vi45llm326fmjTUF2auN2mq7X4IKk70e). This script shows electrodes on the template subject "fsaverage"

```
close all; clear all;
clear global  etc_render_fsbrain;

setenv('SUBJECTS_DIR','/Users/fhlin/workspace/seeg/subjects/');

surf='orig';
hemi='lh';
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
targ=MRIread('/Applications/freesurfer/subjects/fsaverage/mri/orig.mgz');

targ_talxfm=etc_read_xfm('file_xfm','/Applications/freesurfer/subjects/fsaverage/mri/transforms/talairach.xfm'); %for MAC/Linux
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
etc_render_fsbrain('surf',surf,'hemi',hemi,'subject','fsaverage','vol',targ,'talxfm',(targ_talxfm));

```