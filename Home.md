# Constructing and plotting matched filter near field images with nfis

## Import module
```
from nfis import *
```

## Matched filter imaging

#### Step 1: Make ms_data_mf object
```
ms_data_obj = ms_data_mf(ms_file, data_col='NFI_SIM', timerange='full', retain_data=False)
```
Arguments  
- ms_file (str or list): Path to ms, or list of multiple paths.
- data_col (str): Data column to use  
- timerange (str or tuple): 'full' or tuple of two integers corresponding to start and end times 

#### Step 2: Make image generator
```
nfi_gen_obj = ms_data_obj.get_nfi_gen(N_pix=100, dm=300, offset=(0,0,0), stokes='V', channels='all')
```
Arguments:  
- N_pix (int): Number of pixels along each side
- dm (float): Total width of grid in meter
- offset (tuple): (x,y,z) indicating x,y,z location of the center of the image with respect to the average x,y,z values of the array layout
- stokes (str): Stokes parameter to use. Options are 'I','Q','U','V','XX','XY','YX','YY'
- channels (str or int): 'all' or integer indicating number of channels to image starting from the first

#### Step 3: Make image
```
nfi_obj = nfi_gen_obj.get_nfi(avg=True)
```
Arguments:
- avg (bool): True for standard method with frequency averaging. False for ideal method with baseline averaging which does not work in presence of baseline dependent gains.

#### Step 4: Plot image
```
nfi_obj.plot(ax=None, channel=0, fig_name='nfi_test', **kargs)
```
Arguments:
- ax (obj): Axis object on which to plot. If None, a new figure and axis is created.
- channel (str or int): If image obj created with avg=True, this is not needed. Else 'all' would average all channels and integer would only plot specified channel.
- fig_name (str): Path to save the plot


