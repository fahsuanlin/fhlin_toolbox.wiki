# SEEG: register electrodes to MRI (II)

Here are further steps to use a graphical user interface (GUI) in Matlab to facilitate the process of obtaining 3D coordinates of SEEG electrode contacts.

```

## Step 6: enable electrode contact registration dialog
```
etc_render_fsbrain('surf','inflated','hemi','lh','subject','s015_post','vol',mri_post,'vol_pre_xfm',inv(xfm)*mri.vox2ras*inv(mri_post.vox2ras),'talxfm',(talxfm));
view(-90,30);
```