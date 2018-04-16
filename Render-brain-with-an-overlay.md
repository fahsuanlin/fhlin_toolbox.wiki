# Render brain with an overlay

In neuroimaging studies, it is common to overlay some values over brain structures. Here we show how to do that with a few examples. Again, remember to set the environment variable `SUBJECTS_DIR` correctly before trying these examples.

**Note**: without the loss of generality, here we save values corresponding to different locations in a brain with the "stc" format, which was a format to store two-dimensional space (rows) x time (columns) values. Functions `inverse_read_stc.m` and `inverse_write_stc.m` are two means to read and write these values. You may use other file formats.

**Note** two example overlay value files [render_example_overlay-lh.stc](https://drive.google.com/open?id=1z7Y4BOTBEhGPw7rfF8TBDkw4gPswAqMi) and [render_example_overlay-lh.stc](https://drive.google.com/open?id=1z7Y4BOTBEhGPw7rfF8TBDkw4gPswAqMi) can be dowloaded.

## An image of overlay value

The overlay vales are fist loaded and then displayed.

```
[value_lh,v_lh]=inverse_read_stc('render_example_overlay-lh.stc');
etc_render_fsbrain('overlay_value',value_lh(:,1),'overlay_vertex',v_lh,'overlay_threshold',[0.5 0.8]);

```