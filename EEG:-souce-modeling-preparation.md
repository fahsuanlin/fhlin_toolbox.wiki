# EEG: souce modeling preparation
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
