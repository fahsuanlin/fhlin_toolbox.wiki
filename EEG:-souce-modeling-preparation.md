# EEG: souce modeling preparation
Here we show steps to prepare the source space, to create boundary surfaces, to co-register EEG electrodes over a head, and to calculate the forward solution for EEG source modeling.

Here we use a subject `180322_PYW` as the example. FreeSurfer reconstruction of the subject's MRI (into different surfaces and volumes) and MNE packages are needed. The FreeSurfer reconstruction for `180322_PYW` can be downloaded [here](https://drive.google.com/open?id=1F1B3GHrLaqePIZVH8NsXO65d8mgjpvPs).

## prepare subject's MRI 
This is a step to prepare subject's MRI
```
mne_setup_mri --subject 180322_PYW
```
## prepare source space (5-mm spacing)
```
mne_setup_source_space --subject 180322_PYW --spacing 5
```	
## create boundaries needed for source modeling  
```
mne_watershed_bem --subject 180322_PYW (--overwrite)

cd $SUBJECTS_DIR/180322_PYW/bem
ln -s watershed/180322_PYW_inner_skull_surface inner_skull.surf
ln -s watershed/180322_PYW_outer_skin_surface outer_skin.surf
ln -s watershed/180322_PYW_outer_skull_surface outer_skull.surf

```
## co-register between electrodes and head models

Please consult the [Wiki page](https://github.com/fahsuanlin/fhlin_toolbox/wiki/EEG:-register-electrodes-over-a-head).

## calculate forward solution

Please consult the [Wiki page].

make_fwd_092917.m
