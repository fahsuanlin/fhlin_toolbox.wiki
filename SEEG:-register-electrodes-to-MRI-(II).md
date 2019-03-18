# SEEG: register electrodes to MRI (II)

We use brain volumes and surfaces reconstructed by FreeSufer to visualize and check the coordinates of electrodes in SEEG experiment. Because the MRI taken after electrode implantation can be quite distorted, we rely on the MRI before electrode implantation to get the accurate location. The example script can be [download here](https://drive.google.com/open?id=1vi45llm326fmjTUF2auN2mq7X4IKk70e).

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/sEEG_register_electrodes.png]]


```

## Step 6: enable electrode contact registration dialog
```
etc_render_fsbrain('surf','inflated','hemi','lh','subject','s015_post','vol',mri_post,'vol_pre_xfm',inv(xfm)*mri.vox2ras*inv(mri_post.vox2ras),'talxfm',(talxfm));
view(-90,30);
```