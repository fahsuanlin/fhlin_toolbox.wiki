# EEG: source modeling preparation
Here we show steps to prepare the source space, to create boundary surfaces, to co-register EEG electrodes over a head, and to calculate the forward solution for EEG source modeling.

Here we use a subject `180322_PYW` as the example. FreeSurfer reconstruction of the subject's MRI (into different surfaces and volumes) and MNE packages are needed. The FreeSurfer reconstruction for `180322_PYW` can be downloaded [here](https://drive.google.com/open?id=1F1B3GHrLaqePIZVH8NsXO65d8mgjpvPs).

## prepare subject's MRI 
This is a step to prepare subject's MRI
```
mne_setup_mri --subject 180322_PYW
```
## prepare source space (with average 5-mm spacing between neighboring current sources)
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

A forward solution is a linear transformation describing how nx3 sources (n location with 3 orthogonal components) generate EEG signal at p locations. So it is a 2D matrix of (p x 3n). With defined current source locations, boundary surfaces, and co-registered EEG electrodes, you can use [this forward solution calculation script](https://drive.google.com/open?id=1ibrO4kWbQtxkiWuoy6zKR7uewsHW3MYa) to calculate the forward solution.

This forward solution solver was made possible by Dr. Matti Stenroos at the department of Neuroscience and Biomedical Engineering at Aalto University. It is based on a [published paper](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0159595). You may contact him to get necessary functions to make the script work.

You may need to update the first few lines of the script:

* `fwd_pre_file_name='fwd_prep_041018.mat';` It sets the preparation of the Matlab data file. See steps above.

* `fwd_file_name='fwd_041018.mat';` It sets the output file for the forward solution.

## calculate minimum-norm estimate of neuronal current


