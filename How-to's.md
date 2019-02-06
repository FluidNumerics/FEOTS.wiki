# How-to's

## How do I enable volume correction terms ?
Currently, volume correction is a feature that is in development. By default, this feature is disabled.

To enable the volume correction feature, you will need to set
```
export VOLUME_CORRECTION=yes
```
in your `build/FEOTS_Settings` file and compile the FEOTS binaries again.

## Setting up tracer masks for regional simulation
If you want to customize your regional domain selection, or set locations to prescribe tracer values, you will want to know how to set trace masks appropriately.

### What is a mask field ?
A mask field is a 3-D array that contains values of 0, 1, and -1. The first two dimensions mask field should be consistent in size, shape, and physical location with the global transport operators. The mask field is depth-independent. 

For example, if your POP mesh has 360 longitude points, 180 latitude points, and 70 vertical levels, the first two dimensions of your mask field will be of size 360x180.

The third dimension of your mask field varies over the tracers in your offline simulation. This allows you to set masks independently for each tracer.

The following rules apply for setting up your mask : 
* [Excluded Cells] A value of 0 in a grid cell indicates that it should be excluded from your region.
* [Included Active Cells] A value of 1 in a grid cell indicates that it should be included in your model region as an active degree of freedom.
* [Included Prescribed Cells] A value of -1 in a grid cell indicates that it should be included in your model region as a prescribed degree of freedom. The absolute value of the negative number corresponds to which tracer you wish to prescribe the value of.

The following rules apply for constructing your region from your given mask : 
* [Boundary Cells] If an excluded cell abuts an included active cell, it is marked as a boundary cell. A boundary cell is a prescribed cell with a prescribed value of zero. This is equivalent to setting a radiation boundary condition on the faces shared between active cells and boundary cells.

## Generate regional operators from global operators

## Running a forward mode offline simulation