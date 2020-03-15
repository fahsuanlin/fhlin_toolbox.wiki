# SEEG: register electrodes to MRI (III)

Here are further steps to use a graphical user interface (GUI) in Matlab to facilitate the process of getting 3D coordinates of SEEG electrode contacts.

## Step 6: load the data and start the process in Matlab
```
etc_render_fsbrain('surf','orig','hemi','rh','subject','s036_post','vol',mri_post,'vol_pre_xfm',(mri.vox2ras)*inv(mri.tkrvox2ras)*inv(xfm)*(mri_post.tkrvox2ras)*inv(mri_post.vox2ras),'talxfm',(talxfm),'alpha',0.03);
```
This process will start a window showing the right hemisphere pial surface in a almost-transparent texture. This texture was meant to make the following visualization of electrodes and contacts easier. The opacity of the brain surface can be adjusted.

Clicking anywhere on the brain surface will evoke a window showing 3D MRI orthogonal slices. We call it "MRI slice window" in the following description. In the window showing the 3D brain surface model, which is called "brain surface window" in the following description, click "w" will bring up a window showing coordinates of the clicked location.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_init.png]]

Now click "e" in the brain surface window, a GUI window about localizing electrodes and contacts will show up.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_electrode_contact_adjust_gui.png]]

## Step 7: add a new electrode
Click the "+" button next to the electrode list box at the upper left part of electrodes and contacts adjustment GUI. It will bring up a dialog box to ask for the information about the new electrode to be included in the analysis. This includes the name of the electrode, the number of contacts in this electrode (default value: 8), and the spacing between neighboring contacts (in millimeter; default value: 5) in this electrode. This example uses the name "T" for the new electrode with 6 contacts. 

**NOTE**: The name for the electrode cannot be empty. It cannot duplicate the name of other electrodes, either.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode.png]]

After clicking the "ok" button in the window, the new electrode with the name "sT" should appear in the electrodes and contacts adjustment GUI. There should also be 8 contacts (from "1" to "8") in the contact list box.
Now click any of the contact in the contact list box will bring an electrode with 8 contacts in the brain surface window. The chosen contact (the one clicked in the contact list box) will be shown with a larger ball in green.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode_after.png]]

Now you can click other contacts in the contact list box. The location of that contact in the brain surface will be updated by showing the new location of the green ball corresponding to the selected contact. Here is the result of clicking the 5th contact.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode_after2.png]]

However, you may find that window showing MRI slices did not update slices as you click the new contact. To link between the window showing MRI slices and the selected electrode contacts, you need to check the small box at the upper right corner of the contact list box (see the image below with the red circle). Now click "5" in the contact list box again, the MRI slices will be updated.

**NOTE**: The checkbox at the upper right corner of the contact list box links (and un-links) the selected electrode contact in the brain surface window and MRI slice window. Sometimes you may want to keep both un-linked during the electrode contact registration process (see below).

Here we also un-check the "mark the nearest brain surface" option. So we can focus on the location of each mouse click, which will be indicated by magenta "x" and circle in MRI slice and brain surface window, respectively.

**NOTE**: In the brain surface window, there can be cyan and magenta points. The magenta point indicates the clicked location on MRI slices. The cyan point indicates the location on brain surface (pial surface in this example) closest the clicked location on MRI slices. They may differ between each other. 

**NOTE**: In the MRI slice window, there can be cyan circle "o" and magenta cross "x". "x" indicates the clicked location on MRI slices. "o" indicates the location on brain surface (pial surface in this example) closest the clicked location on MRI slices. They may differ between each other. 

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode_after3.png]]

## Step 8: register one contact of an electrode

The locations of all contacts of electrodes were random then they were created in the GUI. Now we need to perform the registration. Let's start by registering the first contact "1". First, click the "1" contact in the contact list box. At the same time also **uncheck** the box locking between the selected contact and MRI slice window. Now, at the MRI slice window, you can click among three orthogonal slices to find the location of this contact. 

You do not need to worry too much about whether the clicked location is the location of the contact "1" or "2". We can adjust it easily later. Here is the what we found as the tentative location of contact "1" in the electrode "T". Note that in brain surface window, the selected location will be also indicated by a magenta circle.


[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode_after4.png]]

Click the "G" button at the lower right corner of the contact list box. This will align the first contact in electrode "T" to the selected location in the MRI slice window. Thus we complete the rough registration of the first contact.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode_after5.png]]

## Step 9: register another contact of the chosen electrode

After deciding the location of one contact of an electrode, we need to "rotate around" its location to align other contacts. This is done by enabling the "R" checkbox at the bottom of the contact list box. After doing this, the rotation of the electrode will be around this chosen contact "1". 

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode_after6.png]]

Next, go to MRI slice window and click around to find another contact of the selected electrode. You search around until you find the location of another contact of the electrode "T". In this process, you will find that whenever you click one point in the MRI slice window, there will be a magenta circle in the brain surface window. 

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode_after7.png]]

Now, your job is to use the buttons to rotate ("<<" for counter-clockwise rotation and ">>" for clockwise rotation; indicated by red arrows) and shift all contacts in the electrode. As you have checked "R" checkbox, now the rotation shall be applied with respect to the first contact. At the same time, you can also move the whole electrode around by clicking four buttons indicating moving in four directions ("<", ">", "v", and "^"; indicated by red arrows). In this process, you can use the rotation button in the brain surface window to visualize the magenta circle as you move/rotate around. You do this repetitively until you find that one contact of the electrode coincide with the magenta circle. This indicates that the electrode is "almost" registered.

**NOTE**: You can change the number between two rotation buttons to change the incremental rotation angle (in degree). You can also change the number at the center of four shift buttons to change the incremental shift distance (in millimeter).

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode_after8.png]]

## Step 10: check all contacts in the electrode
Now it is time to check the locations of all contacts in the electrode. Remember to check the box at the upper right corner of the contact list box to link between the contact location and MRI slice window. Now you can click individual contacts in the contact list box. Its location within MRI slices will be indicated by a pink "x" there. 

If you are not happy about the location, you should go back to the last step to use rotation (with respective a specific contact by selecting the contact and clicking the "R" checkbox) and shift buttons to adjust the locations of the electrode and its contacts. 

Now one thing may concern you: while the electrode location seems right, the contact numbers may not be correct. In other words, you may find that the location of contact 3 should be contact 2 (or 1). In such a case, you will need the help of "move along the electrode", which are two buttons of three arrow ("<<<" and ">>>"). Clicking these two arrows can push in or out the electrode incrementally. So you can adjust contact locations without changing the electrode orientation.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode_after9.png]]

## Step 11: export the contact coordinates 
When everything looks fine, you can export the coordinate of the contact by clicking the "report" button at the lower right corner of the GUI. This will report the coordinates of contacts as follow. The MNI305 coordinates are reported because we have provided the MNI(Talairach) transformation matrix at the very beginning.

**NOTE** The "Talarich" transformation in FreeSurfer actually maps a brain to the MNI305 template.

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode_after10.png]]

```
name	C	R	S		 MNI_x(mm)	MNI_y(mm)	MNI_z(mm)		
T_1	92	143	107		38	-36	-1		
T_2	87	144	106		43	-37	-2		
T_3	82	144	106		48	-37	-2		
T_4	77	145	106		53	-37	-3		
T_5	72	145	106		58	-37	-3		
T_6	68	146	105		62	-39	-4		
```
Columns 2 to 4 are the column (C), row (R), and slice (S) indices for the MRI volume. Columns 5 to 7 are MNI305 coordinates.

If you click the "save" button, these coordinates will be saved to *two* files. One is pure text (.txt) and the other is Matlab data (*.mat). The file name will be like "electrode_MMDDYY_HHmmSS.txt" and "electrode_MMDDYY_HHmmSS.mat". MMDDYY_HHmmSS are month (MM), day (DD), year (YY), hours (HH), minute (mm), and second (SS) when the button is pressed. You can load these files for subsequent analysis.

## Step 12: register other electrodes
To register more electrodes, please go to step 7 by first adding another new electrode and then registering its first and other contacts. In fact, if you want to delete an electrode and its contacts, you can also achieve this by clicking the "-" button next to the electrode list box.

You can also load the electrodes that have been registered and saved in a Matlab file. To do thin, you can click the "l" button next to the electrode list box. It will bring you a file dialog box to choose the corresponding Matlab data file. Selecting the file with a variable "electrode" in it (with other fields properly stored; like the one saved in Step 11) can bring you all electrodes to you right away. 

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode_after11.png]]

**NOTE**: You can adjust the transparency of the brain surface for better illustration. The figure shown below had 10 electrodes and 78 contacts registered. 

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/seeg_register_add_electrode_after12.png]]