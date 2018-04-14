# Render brain
These are Matlab codes to show a 3D brain model reconstructed by FreeSurfer. Here we assume that all files were organized in folders specified by FreeSurfer. To make this work, you need to set the environment variable `SUBJECTS_DIR` correctly.
```
setenv('SUBJECTS_DIR','/my/path/to/freesurfer/subjects');
```

## Show a brain surface (default)

This simple line in Matlab shows the brain surface. The default values are set to show the inflated left hemisphere surface of the subject "fsaverage".

```
etc_render_fsbrain;
```

 