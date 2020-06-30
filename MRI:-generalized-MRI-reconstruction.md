A generalized MRI reconstruction allowing for different spatial encoding magnetic fields (linear and/or nonlinear gradients), acceleration schemes, trajectories (Cartesian and non-Cartesian), and off-resonance effects using a time-domain iterative solver.

**NOTE** Currently, all codes were used for 2D image reconstructions. Allowing for 3D image reconstruction can be done by modifying spatial indices such that 3D coordinates are encoded in 2D. An appropriate rearrangement of image encoding data and decoded results is required.

## Definitions
The range of the strength of a (linear) gradient field and k-space coordinates vary with the size of a 2D image. So appropriate scaling is required.

For example, to reconstruct an image of nxn image voxels, here are ranges for a linear gradient field and the k-space coordinates.

* gradient: [-N/2 N/2-1]

* k-space coordinate: [-1 1)

For example, for an image with 128x128 voxels, the minimum and maximum for the gradient fields are -64 and 63, respectively. The minimum and maximum for the k-spave coordinates are -1 and 0.9844 (1- 1/64), respectively.


## Examples

### 
