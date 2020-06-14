Here are routines to reconstruct MR images using an iterative solver. The purpose is to reconstruct images based on data encoded by either spatially linear or nonlinear gradient fields, including PatLoc [https://pubmed.ncbi.nlm.nih.gov/18299913/] or O-space imaging.


Here are examples of the un-accelerated MRI, 2X accelerated SENSE and GRAPPA reconstructions, 3X SENSE accelerated SENSE reconstruction and 4X GRAPPA reconstruction. [[https://github.com/fahsuanlin/fhlin_toolbox/blob/master/images/pmri_all.png]]

## Codes

Please download codes [here](https://drive.google.com/open?id=1jI4P2YQF33Ds7XfC_kQpMxlgyWU5BHyp)

## Examples  

**1D GRAPPA reconstruction**:  GRAPPA reconstruction uses data from an 8-channel head array coil. The data were simulated from the combination of B1 fields by Biot-Savart’s law and anatomical features from MPRAGE sequences. This example simulated R-fold accelerations (R=2, 3, or 4) in A/P phase-encoding direction. With image size = 128 x 128, 32 auto-calibration scan (ACS) lines are used to estimate the GRAPPA reconstruction coefficients with a 4-by-3 block, which means 4 (+/-2) phase encoding data and 3 (-1, 0, +1) frequency encoding data were used to fit ACS lines.  
Code: [grappa_8ch_example.m](https://drive.google.com/open?id=173MinhSiDI3QXnPXuVJUyT3a0Hc7WaGZ)

**1D SENSE reconstruction**: SENSE reconstruction uses data from an 8-channel head array coil . The data were simulated from the combination of B1 fields by Biot-Savart’s law and anatomical features from MPRAGE sequences. Both SENSE reconstructed images and the g-factor maps are calculated.  
Code: [sense_8ch_example.m](https://drive.google.com/open?id=1-PGaKJME8Nw2GkcuW4HyUVSfkOgU3r2b)
