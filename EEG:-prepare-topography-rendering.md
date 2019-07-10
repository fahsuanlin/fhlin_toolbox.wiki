# EEG: prepare topography rendering

## 1. Prepare a Matlab data file

Use [[this script file](https://github.com/fahsuanlin/fhlin_toolbox/blob/master/scripts/toposcalp_prep.m)] to show a head surface, where electrodes will be manually registered on the scalp. The electrodes are named in the variable "electrode" in the script. This script generates a Matlab mat file `toposcalp_prep.mat`.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/eeg_topo_prepare_init.png]]


## 2. Enable the electrode registration GUI

Over the figure, press 'b' to enable the electrode registration GUI. 

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/eeg_topo_prepare_reg.png]]

Click the button "l" to load a variable `electrode` into the GUI. Now the list box should include all electrodes.


[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/eeg_topo_prepare_reg2.png]]



