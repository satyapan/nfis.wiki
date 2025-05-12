# Near field imaging and simulations with nfis

## Import module
```
from nfis import *
```

## Matched filter imaging

#### Step 1: Load visibility data
```
ms_data_obj = ms_data_mf(ms_file, data_col='DATA', timerange='full')
```
Arguments  
- ms_file (str or list): Path to ms, or list of multiple paths.
- data_col (str): Data column to use  
- timerange (str or tuple): 'full' or tuple of two integers corresponding to start and end times 

#### Step 2: Make image generator
```
nfi_gen_obj = ms_data_obj.get_nfi_gen(N_pix=100, dm=300, offset=(0,0,0), stokes='V', channels='all', z_list=None, array_loc=array_loc, sim_ateam=sim_ateam)
```
Arguments:  
- N_pix (int): Number of pixels along each side
- dm (float): Total width of grid in meter
- offset (tuple): (x,y,z) indicating x,y,z location of the center of the image with respect to the average x,y,z values of the array layout
- stokes (str): Stokes parameter to use. Options are 'I','Q','U','V','XX','XY','YX','YY'
- channels (str or int): 'all' or integer indicating number of channels to image starting from the first
- z_list (None or list): If None, return a 2D image. If list of z values is given, return a list of 2D images at those z values.
- array_loc (list): Mean location of the array in the format [longitude (deg), latitude (deg), altitude (m)]. Default: location of NenuFAR
- sim_ateam (list, optional): A list containing strings of names of sky sources to simulate and image.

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


## MAP imaging

#### Step 1: Load visibility data
```
ms_data_obj = ms_data(ms_file, data_col='NFI_SIM', timerange='full')
```
Arguments  
- ms_file (str or list): Path to ms, or list of multiple paths.
- data_col (str): Data column to use  
- timerange (str or tuple): 'full' or tuple of two integers corresponding to start and end times 

#### Step 2: Make image generator
```
nfi_gen_obj = ms_data_obj.get_nfi_gen(N_pix=50, dm=200, offset=(0,0,0), stokes='V', N_ch_set=1, bl_cut=None, fullpol=False, dipole_prop=None)
```
Arguments:  
- N_pix (int): Number of pixels along each side
- dm (float): Total width of grid in meter
- offset (tuple): (x,y,z) indicating x,y,z location of the center of the image with respect to the average x,y,z values of the array layout
- stokes (str): Stokes parameter to use. Options are 'I','Q','U','V','XX','XY','YX','YY'.
- N_ch_set (int): Number of channels to group together to perform inversion independently.
- bl_cut (str): Only use baseline lengths below this limit
- fullpol (bool): If True, the instrumental polarization is accounted for in inversion
- dipole_prop (tuple): If not None, this indicates the properties of the emitter: (dipole_angle,dipole_direction,dipole_pattern) where dipole_angle is the angle the dipole makes with the East, in deg, dipole_direction is 1 or -1, dipole_pattern is True or False based on whether to imprint a sin^2(theta) attenuation factor.
- array_loc (list): Mean location of the array in the format [longitude (deg), latitude (deg), altitude (m)]. Default: location of NenuFAR

#### Step 3: Make image
```
nfi_obj = nfi_gen_obj.get_nfi(apply_nan_mask=True, apply_autocorr_mask=True, N_ch_max=None, eqn_solver=eqn_solver_fun)
```
Arguments:
- apply_nan_mask (bool): Mask out nans
- apply_autocorr_mask (bool): Mask out autocorrelation
- N_ch_max (int): Maximum channel to use. If None, all channels are used
- eqn_solver (func): The algorithm to perform inversion. Default is eqn_solver_fun which uses scipy.linalg.lstsq. Custom functions can be used instead.

#### Step 4: Plot image
```
nfi_obj.plot(ax=None, channel='avg', fig_name='nfi_test', **kargs)
```
Arguments:
- ax (obj): Axis object on which to plot. If None, a new figure and axis is created.
- channel (str or int): 'avg' will plot frequency averaged image. Integer value will plot specified channel. 'all' will make a movie and save it as a gif file.
- fig_name (str): Path to save the plot.

## Simulations

#### Step 1: Make simulator
```
nf_sim_obj = nf_sim(ms_file, data_col='NFI_SIM', fullpol=True)
```
Arguments:
- ms_file (str): Path to ms file where simulation is to be performed
- data_col (str): Data column to use. If column already present, the data will be replaced. If not, a new column will be created.
- fullpol (bool): If True, instrumental polarization effect is included in simulated data.
- array_loc (list): Mean location of the array in the format [longitude (deg), latitude (deg), altitude (m)]. Default: location of NenuFAR

#### Step 2: Simulate data
```
nf_sim_obj.sim_sources_ms(locations, intensities, dipole_props=None, maxthreads=12)
```
Arguments:
- locations (list or str): List of locations of near field sources. Each element in the list is a list of three elements with x,y,z locations. If str it refers to a text file containing the source locations, with each source in a line, and x,y,z separated by commas.
- intensities (list): List of intensity arrays for the sources. e.g. [a1, a2, a3] where ai is an array of length N_freq with the spectral powers
- dipole_props (list): If not None, this indicates the properties of the emitter: (dipole_angle,dipole_direction,dipole_pattern) where dipole_angle is the angle the dipole makes with the East, in deg, dipole_direction is 1 or -1, dipole_pattern is True or False based on whether to imprint a sin^2(theta) attenuation factor.
- maxthreads (int): Maximum number of threads over which to parallelize.

