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
```
case 'tkr'
            if(~isempty(findstr(filename,'tkr')))
                name=sprintf('%s_tkr',fstem);
            else
                name=sprintf('%s',fstem);
            end;
        case 'mni'
            if(~isempty(etc_render_fsbrain.talxfm))
                coords=etc_render_fsbrain.vol.tkrvox2ras*inv(etc_render_fsbrain.vol.vox2ras)*inv(etc_render_fsbrain.vol_pre_xfm)*inv(etc_render_fsbrain.talxfm)*coords;
            else
                fprintf('no ''talxfm'' for etc_render_fsbrain global variable. error!\n'); return;                
            end;
            name=sprintf('%s',fstem);

        case 'tal'
            if(~isempty(etc_render_fsbrain.talxfm))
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
                        coords(:,ii)=inv(M2T.rotn * M2T.downZ) * coords(:,ii);
                    else
                        coords(:,ii)=inv(M2T.rotn * M2T.upZ) * coords(:,ii);
                    end;
                    coords(:,ii)=etc_render_fsbrain.vol.tkrvox2ras*inv(etc_render_fsbrain.vol.vox2ras)*inv(etc_render_fsbrain.vol_pre_xfm)*inv(etc_render_fsbrain.talxfm)*coords(:,ii);
                end;
                name=sprintf('%s',fstem);
            else
                fprintf('no ''talxfm'' for etc_render_fsbrain global variable. error!\n'); return;
            end;
```