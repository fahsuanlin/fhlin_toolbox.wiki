Spatially registered electrodes should be saved in the following file format.

## 1. Variable 'electrode' is a structure array. 
The variable `electrode` is a structure array with _n_ element, where _n_ denotes the number of electrode

## 2. Fields inside the structure
The following fields should be supplied:
- name: the name of one electrode (string)
- spacing: distance between neighboring contacts on an electrode in millimeter (double)
- n_contact: number of contacts on an electrode (integer)
- coord: _v_ x 3 array of coordinates of _v_ contacts in the MRI surface coordinate (double). We have been using post-surgery MRI to define contact positions and thus the MRI in such cases should be post-surgery MRI.


## 3. Coordinate transformation.
To transform electrode contact coordinates among different systems:

### 3.1 no transformation is needed for freesurfer surface coordinate system

### 3.2 MNI coordinates. If provided coordinates are in MNI space, use this conversion:

```
coords_tkr=vol.tkrvox2ras*inv(vol.vox2ras)*inv(talxfm)*coords_mni;
```

Here `vol` is the MRI volume structure. `talxfm` is the Talairach transformation provided by FreeSurfer. `coord_tkr` and `coord_mni` are coordinates of FreeSurfer surface and MNI coordinates, respectively.

### 3.2 Talairach coordinates. If provided coordinates are in Talirach space, use this conversion:



```
                M2T.rotn  = [      1         0         0         0;
                    0    0.9988    0.0500         0;
                    0   -0.0500    0.9988         0;
                    0         0         0    1.0000 ];
                
                M2T.upZ   = [ 0.9900         0         0         0;
                    0    0.9700         0         0;
                    0         0    0.9200         0;
                    0         0         0    1.0000 ];
                M2T.downZ = [ 0.9900         0         0         0;
                    0    0.9700         0         0;
                    0         0    0.8400         0;
                    0         0         0    1.0000 ];
                for ii=1:size(coords,2)
                    if(coords(3,ii)<0)
                        coords(:,ii)=inv(M2T.rotn * M2T.downZ) * coords_tal(:,ii);
                    else
                        coords(:,ii)=inv(M2T.rotn * M2T.upZ) * coords_tal(:,ii);
                    end;
                    coords_tkr(:,ii)=vol.tkrvox2ras*inv(vol.vox2ras)*inv(talxfm)*coords(:,ii);
                end;

```

Here `vol` is the MRI volume structure. `talxfm` is the Talairach transformation provided by FreeSurfer. `coord_tkr` and `coord_tal` are coordinates of FreeSurfer surface and Talairach coordinates, respectively.

