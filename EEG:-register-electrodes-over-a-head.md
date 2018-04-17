# EEG: register electrodes over a head

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/eeg_electrodes_head.png]]

The following code will evoke a figure showing a head, which as created by FreeSurfer using MRI and the watershed algorithm, and a few EEG electrodes. These electrodes will be marked as red dots. You can manually register between the head and EEG electrodes by a GUI after pressing "K" in the brain figure.

The purpose of `file_source_fif` was for the preparation of constructing the forward model. This source space defines the potential neuronal current locations and orientations. It will be needed if you want to do source modeling later. 

Two files `file_elec_loc` and `file_elec_name` were created by the Polhemus digitizing system. They told the names and the locations of electrodes (before co-registering to the head).
 

```
close all; clear all;

%source space
file_source_fif='../../subjects/180322_PYW/bem/180322_PYW-5-src.fif';

%BEM
surfin_osk='../../subjects/180322_PYW/bem/outer_skull.surf';
surfin_isk='../../subjects/180322_PYW/bem/inner_skull.surf';
surfin_osc='../../subjects/180322_PYW/bem/outer_skin.surf';

%electrodes
file_elec_loc='../digitizer/PYW.eps';
file_elec_name='../digitizer/PYW.ela';

%output matlab file name
output_name='fwd_prep_041018.mat';

%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
[src] = mne_read_source_spaces(file_source_fif);

[verts_isk, faces_isk] = mne_read_surface(surfin_isk);
[verts_osk, faces_osk] = mne_read_surface(surfin_osk);
[verts_osc, faces_osc] = mne_read_surface(surfin_osc);

% load electrode locations
elec.elecpos=load(file_elec_loc).*10; %load electrodes; variable 'elec'
elec.elecpos(:,2)=elec.elecpos(:,2)-32; %rough manual alignment
elec.elecpos(:,3)=elec.elecpos(:,3)-50; %rough manual alignment
elec.label=textread(file_elec_name,'%s'); 
points_label=elec.label;

points=[];
etc_render_topo('vol_vertex',verts_osc,'vol_face',faces_osc-1,'topo_aux_point_coords',elec.elecpos./1e3,'topo_aux_point_name',elec.label);
view(-60,20);


save(output_name,'faces_isk','faces_osk','faces_osc','verts_isk','verts_osk','verts_osc','points','src','points_label');


%%%%%%%%
%now use the GUI to do the registration by pressing "k". Upon completing
%the registration, click the "export and save" button (at the lower right corner). Select the file named with output_name to save th
% registered electrode locations to the matlab data file. Registered electrode locations will be also exported as the variabl 
% 'points' should in the matlab environment.
%%%%%%%


return;
```

Pressing "K" in the figure will evoke a window showing buttons to manually register between the head and the electrodes.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/register_fig.png]]

Upon completing the registration, click the "export and save" button (at the lower right corner). Select the file named with output_name to save the registered electrode locations to the matlab data file. Registered electrode locations will be also exported as the variable 'points' should in the matlab environment.