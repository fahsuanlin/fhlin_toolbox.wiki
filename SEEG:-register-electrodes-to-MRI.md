# SEEG: register electrodes to MRI

We use brain volumes and surfaces reconstructed by FreeSufer to visualize and check the coordinates of electrodes in SEEG experiment. Because the MRI taken after electrode implantation can be quite distorted, we rely on the MRI before electrode implantation to get the accurate location. The example script can be [downloaded here](https://drive.google.com/open?id=1vi45llm326fmjTUF2auN2mq7X4IKk70e).

[[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/sEEG_register_electrodes.png]]

## Step 1: co-register between MRI **before** and **after** surgery
Here we use `bbregister` in FreeSurfer for this registration. Of course, this is only done **OUTSIDE** Matlab on MAC/Linux.
We assume that the goal is to align MRI for subject "s015", who had two separate FreeSurfer reconstructions based on per-surgery and post-surgery T1 MRI. The pre-surgery and post-surgery FreeSurfer reconstructions were at "s015" and "s015_post", respectively.

**NOTE 1**: Make sure that you source the FreeSurfer environment and set the environment variable `SUBJECTS_DIR` correctly before running the following commands.

Now we go to the **post-surgery** directory to get a registration matrix.
```
$ cd /My/path/to/subjects/s015_post/tmp
$ bbregister --s s015 --mov ../mri/orig.mgz --init-rr --reg register.dat --t1
```

You can use the following command to check the registration (by using FreeView)
```
tkregisterfv --mov ../mri/orig.mgz --reg register.dat --surf
```

Everything below is done within Matlab.

**NOTE 2**: make sure that you are allowed to write files at the local directory. If not, try the following:

```
$ bbregister --s s015 --mov ../mri/orig.mgz --init-rr --reg /tmp/register.dat --t1
```
This will output the `register.dat` to `/tmp`.


## Step 2: set environment variable "SUBJECTS_DIR"
```
setenv('SUBJECTS_DIR','/My/path/to/subjects'); %for MAC/Linux
%setenv('SUBJECTS_DIR','D:\My\path\to\subjects'); %for PC
```

## Step 3: read MRI **before** and **after** surgery
```
mri_post=MRIread('/My/path/to/subjects/s015_post/mri/orig.mgz'); %for MAC/Linux
%mri_post=etc_MRIread('D:\My\path\to\subjects\s015_post\mri\orig.mgz'); %for PC

mri=MRIread('/My/path/to/subjects/s015/mri/orig.mgz'); %for MAC/Linux
%mri=etc_MRIread('D:\My\path\to\subjects\s015\mri\orig.mgz'); %for PC
```
## Step 4: read the registration file for MRI's **before** and **after** surgery
```
xfm=etc_read_xfm('file_xfm','/My/path/to/subjects/s015_post/tmp/register.dat'); %for MAC/Linux
%xfm=etc_read_xfm('file_xfm','D:\My\path\tosubjects\s015_post\tmp\register.dat'); %for PC

%load the Talairach transformation matrix from the "pre-OP" data
talxfm=etc_read_xfm('file_xfm','/My/path/to/subjects/s015/mri/transforms/talairach.xfm'); %for MAC/Linux
%talxfm=etc_read_xfm('file_xfm','D:\My\path\to\subjects\s015\mri\transforms\talairach.xfm'); %for PC
```

## Step 5: show MRI and check coordinates
```
etc_render_fsbrain('surf','orig','hemi','lh','subject','s015_post','vol',mri_post,'vol_pre_xfm',(mri.vox2ras)*inv(mri.tkrvox2ras)*inv(xfm)*(mri_post.tkrvox2ras)*inv(mri_post.vox2ras),'talxfm',(talxfm),'alpha',0.03);

view(-90,30);
```