# SEEG: register electrodes to MRI (II)

Here are further steps to use a graphical user interface (GUI) in Matlab to facilitate the process of obtaining 3D coordinates of SEEG electrode contacts.

## Step 6: load the data and start the process in Matlab
```
etc_render_fsbrain('surf','inflated','hemi','rh','subject','s036_post','vol',mri_post,'vol_pre_xfm',inv(xfm)*mri.vox2ras*inv(mri_post.vox2ras),'talxfm',(talxfm),'alpha',0.03,'surf','pial');
```
This process will start a window showing the right hemisphere pial surface in almost-transparent texture. This texture was meant to make the following visualization of electrodes and contacts easier.

Clicking anywhere in the brain will evoke another window showing 3D MRI orthogonal slices (we call it "MRI slice window" in the following description). In the window showing the 3D brain model (we call it "brain surface window" in the following description), click "w" will bring up another window showing coordinates of the clicked location.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_init.png]]

Now click "e" in the brain surface window, a GUI window about electrodes and contacts adjustment will show up.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_electrode_contact_adjust_gui.png]]

## Step 7: add a new electrode
Click the "+" button next to the electrode list box at the upper left part of electrodes and contacts adjustment GUI. It will bring up another dialog box to ask for information about the new electrode to be included in the analysis. This includes the name of the electrode, the number of contacts in this electrode (default value: 8), and the spacing between neighboring contacts (in millimeter; default value: 5) in this electrode. This example uses the name "sT" for the new electrode. 

**NOTE**: The name for the electrode cannot be empty. It cannot duplicate the name of other electrodes, either.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode.png]]

After clicking the "ok" button in the window, the new electrode with name "sT" should appear in the electrodes and contacts adjustment GUI. There should also be 8 contacts (from "1" to "8") in the contact list box.
Now click any of the contact in the list box will bring an electrode with 8 contacts in the brain surface window. The chosen contact (the one clicked in the contact list box) will be shown with a larger ball in green.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode_after.png]]

Now you can click other contacts. The location of that contact in the brain surface will be updated by showing the new location of the green ball. Here is the result of clicking the 5th contact.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode_after2.png]]

However, you may find that window showing MRI slices did not update slices as you click new contact. To link between the window showing MRI slices and the electrode contacts, you need to check the small box at the upper right corner of the contact list box. Now click "5" in the contact list box again, the MRI slices will be updated.

**NOTE**: The check box at the upper right corner of the contact list box links (and un-links) the selected electrode contact in the brain surface window and MRI slice window. Sometimes you may want to keep both unlinked during the electrode contact registration process (see below).

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode_after3.png]]

## Step 8: register one contact of an electrode

The locations of all contacts of electrodes were random then they were created in the GUI. Now we need to perform the registration. Let's start by register the first contact "1". First click the "1" contact in the contact list box. At the same time also **uncheck** the box locking between the selected contact and MRI slice window. Now, at the MRI slice window, you can click among three orthogonal slices to find the location of this contact. 
You do not need to worry too much about weather it is the location of the "1" contact or "2". We can adjust it easily later.
Here is the what we found as the tentative location of contact "1" in the electrode "sT". Note that in brain surface window, the selected location will be also indicated by a cyan/magenta circle.

**NOTE**: Both cyan and magenta circles in the brain surface window indicate the location on the brain surface closest to the selected location in MRI slices window. These two circles should overlap here.

**NOTE**: In the MRI slice window, there are cyan circle "o" and magenta cross "x". "x" indicates the clicked location on MRI slices. "o" indicates the location on brain surface (pial surface in this example) closest the clicked location on MRI slices. They may differ between each other. 

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode_after4.png]]

Click the "G" button at the lower right corner of the contact list box. This will align the first contact in electrode "sT" to the selected location in the MRI slice window. Thus we complete the rough registration of the first contact.
[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode_after5.png]]

## Step 9: register another contact of the chosen electrode

After deciding the location of one contact of an electrode, we need to "rotate around" its location to align other contacts. This is done by enabling the "R" check box at the bottom of the contact list box. After doing this, the rotation of the electrode will be around this chosen contact "1". 

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode_after6.png]]

Next, go to MRI slice window and click around to find another contact of the selected electrode. You search around until you find the location of another contact of the electrode "sT". In this process, you will find that whenever you click one point in the MRI slice window, there will be a cyan/magenta circle in the brain surface window. 

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode_after7.png]]

Now, your job is to use the buttons to rotate ("<<" for counter-clockwise rotation and ">>" for clockwise rotation; indicated by red arrows) and shift all contacts in the electrode. As you have checked "R", now the rotation shall be applied with respect to the first contact. At the same time, you can also move the whole electrode around by clicking four buttons indicating moving in four directions ("<", ">", "v", and "^"; indicated by red arrows). In this process, you can use the rotation button in the brain surface window to visualize the cyan/magenta circle as you move/rotate around. You do this repetitively until you find that one contact of the electrode coincide with the cyan/magenta circle. This indicates that the electrode is "almost" registered.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode_after8.png]]