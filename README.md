# URP-4560-Final-Project-Improving-Dual-Pol-Radar-Nowcasting
My submission for my URP 4560 Final Project Fall 2026

README.txt

Evan McWhirt
URP4560 Final Project
December 2026
unitemm@iastate.edu

This project is a rebuild of my pyART and xarray based analysis
of dendritic growth and aggregation signatures relationships
to snowfall observed at the surface in an effort to improve
nowcasting capabilities and public safety. I was unable to get
pyART to work alongside arcpy, so I have taken the gridded files
from my initial analysis and placed them in a directory in the 
project so that the further analysis can be done using arcpy.sa
and arcpy.mp in order to use the visualization aspect and still
allow for accurate spatial analysis of snowfall and signatures
of dendritic growth and aggregation.

The initial pyART gridding script will be included at the end of
this README, as it is important to note how that worked. It was 
derived from many assorted code pieces from Dr. Ian Williams
under who I spent the last year on a project with the same 
aspirations. The main issue that I did not have enough time to
translate to this toolbox and project was the in terminal 
interactive plot as I do not have the source code for the tool
to do that. Instead for that project I had merely called a 
function in this block here:

### FUNCTION FROM WILLIAMS: NUMBER OF GRID POINTS & PLOT INTERACTION

###configure interactive plots 
plt.ioff() # turn off any existing interactive modes
plt.close('all') # close any existing windows
if get_backend().lower() != 'module://ipympl.backend_nbagg':
        get_ipython().run_line_magic('matplotlib', 'widget') 
        # this is the critical line that allows using interactive plots ...
        # in a jupyterlab python file. Otherwise, %matplotlib widget only works
        # within a notebook cell or console

I was unable to transfer this functionality to this project.

This was just used to define boundaries based on the first radar
file in the directory and then proceeded with gridding all the files
on a 500 meter grid using pyART. 

As such the directory included labeled ProcessedRadarData is gridded
to a 500 meter grid and then later interpolated onto a much coarser
grid matching that of the NOHRSC dataset's 0.04 degree grid

I had realized that a way I could've better used the GIS tools would
be better ability to use the shapefiles accessible off of the NOHRSC
website and then I could have maintained the finer resolution radar
dataset. However I did not realize this until there was too little 
time to implement it for this submission, I may go back and try to 
do this as the finer Radar grid can allow for more statistically
significant relationships and thresholds to be defined. 

In its current state the tools I have developed do not automate 
the downloading of the radar files, nor the NOHRSC gridded snowfall
analysis product. 

you can download NOAA's WCT here:
https://www.ncei.noaa.gov/products/weather-climate-toolkit

there is a very simple to use downloader built into the tool

to use it:

open WCT.exe

on the left bar, click data

navigate to NOAA Open Data

NEXRAD Level-II

Amazon

Setup the radar and date/time you want it is in time Z
	for this case we used KFSD from 12-18z on Jan 3 2023

then click list files

select all that you want

export

native format and the directory you want

next, then start export.

then for the NOHRSC gridded snowfall analysis

you can access that here:
https://www.nohrsc.noaa.gov/snowfall/

select the date and time you want and just click NetCDF

as I was unable in the timeframe of this project add the gridding
to this toolbox, due to not being able to figure out the install
of pyART in the timeframe. As such the processed radar data used in
my project for Sioux Falls South Dakota is available in Cybox 
along with a processed netcdf following the first processing step
that will save you time running it as it takes a long time to run

These projects taught me a lot about using and creating GIS tools. 

For this project in specific there are several packages that were
needed to complete the analysis. 

NumPy

xarray

netCDF4

Matplotlib

SciPy

By extension of having to use it to initially create the datasets
However it is not used in my toolboxes

pyART

There are collection of custom functions in the analysis tool
I would like to define them here

read_array()

reads the netCDF data and converts it to a numpy array
masked and missing values at any point in the period are replaced
with NaN for exclusion from calculations

Parameters needed:
	the netCDF created in the preprocessing tool that contains
	all the relevant radar scans
	the diagonal slice coordinates if there is a discontinuity
	noticed in the first pass that you need to eliminate for
	data accuracy

Outputs:
	3D numpy array with missing observations as NaN

vertical_mean()

calculates the mean of a value through the vertical layers all 
stacked at any lat/lon coordinate reducing the 3D radar volume
to a 2D grid that can be compared to NOHRSC data

NaN is ignored so as to not impact the mean values reporting
data.

Parameters needed:
	3D numpy array containing radar data created with 
	read_array()
	indeces of altitude levels in the calculations

Outputs:
	2D grids with vertical mean in each horizontal 
	grid cell

temporal_mean()

calculates the average value across all time steps for each
horizontal (lat/lon) grid cell. once again missing data from
NaN is ignored

Parameters needed:
	numpy array organized by time

Outputs:
	The averaged array now missing the time dimension
	(effectively replacing it with the duration of 
	the period in order to make comparison with 6-hr
	NOHRSC data accurate)

temporal_weighted_mean()

similar to the previous one, except it treats NaN as 0 in the
calculation, allowing for a different analysis where including
the duration of snowfall can be related to intensity

Parameters needed:
	numpy array organized by time

Outputs:
	The time weighted averaged array now missing
	the time dimension
	
temporal_count()

counts the number of valid observations across all times in order
to quantify how frequently radar observations satisfy analysis 
conditions

Parameters needed:
	numpy array organized by time
	
Outputs:
	2D numpy array containing the counts of valid observations
	through the period in each grid cell

temporal_percentile()

calculates the temporal percentile for each grid cell using
the non-NaN values allowing for the percentile of values to be 
described 

Paramters needed:
	numpy array organized by time
	desired percentile to calculate, e.g. 95th, 75th

Outputs:
	2D array with the requested percentile of each grid cell

temporal_max()

determines the maximum observed value across the period for each
grid cell

Parameters needed:
	numpy array organized by time

Outputs:
	2D array with max recorded values through the period.

save_raster()

converts a numpy array into an ArcGIS raster and saves the output
to the Radar_Analysis.gdb, before creating the raster NaN is replaced
with a dedicated NoData value (much at the behest of the LLM assisting
me in debugging this issue that took me way to long to understand that
the raster wants that not NaN)

Tool also deletes same named rasters from geodatabase before saving 
otherwise you wind up with an incredibly unreadable geodatabase and map
this also lets you rerun the tool without having to worry about the 
directory

then in the third script

read_raster()

reads the ArcGIS raster and turns it back into a numpy array that I
can use for statistical analysis, checks the requested dataset exists
that the dimensions match the snowfall raster and that the grid cells
match 1:1 for another direct comparison spatially

Parameters needed:
	the name of the raster needed to be turned back into a numpy
	array for the spatial analysis

Outputs:
	2D numpy array where NoData in the raster has been replaced
	with NaN again and the floating point is back to 64 for as
	accurate as possible spatial analysis with NOHRSC grid.

LLM Usage:
I personally am not very learned in the ways of using LLMs super
advantageously, however through both of these projects I did learn
that they are good at helping me understand error messages when
something fails so I know where in the documentation to look for 
solutions to my problems. I used chatGPT to help occasionally
see the save_raster() function and my initial input validation
in tools 2 and one as those were the most notable usages of LLMs
as I was either genuinely stumped, or thought a suggestion added
novelty.



I quite enjoyed the added challenge of working in ArcGIS to do 
this and the experience has taught me a whole bunch more than my 
initial research This mostly gave me an excuse to find possible 
thresholds that nowcasters can employ in there processes. 
However of course more needs to be done to weigh the statistical 
significance from one case study.

For this project I had the ability to make 3 tools,

Data Preprocessing
one that does some additional preprocessing to make an efficient
NetCDF dataset for usage by the other tools.

Please note that this tool is very intensive to use, I have
available the dataset that is created by it in the 
FinalProcessedRadarNetCDF4 directory where the NetCDF 
created is just processed_radar.nc 
using this may save you several hours as there is nearly
35 million grid cells through the period on the 500 meter grid
about 900 x 600 x 64

ArcGIS Spatial Analysis

Mixes numpy and arcpy.sa analysis tools and methods to create
rasters for visualization of the data. 
calculates vertical radar averages of user defined layers to
allow for modularity to other cases with different DGZ alt.
calculates temporal statistics to enable comparison to NOHRSC
gridded snowfall analysis in last tool
Adds rasters to active map

Statistical Analysis

Reads the masked radar and snowfall rasters
calculates statistical relationships between the two groups
generates and saves scatterplots, boxplots, and CSV outputs

Then in the past research the files were originally gridded 
with this:

import os
import numpy as np
import cartopy.crs as ccrs
import matplotlib.pyplot as plt
import cartopy.feature as cfeature
import pyart
from matplotlib import get_backend
import sys 
sys.path.append('/home/inw/Documents/shared/mteor4550')
import mteor4550v1 as mt
from metpy.interpolate import cross_section
import warnings
sys.path.append('/home/inw/Documents/shared/PyART')
import PyART_tools as pyt

### USER INPUTS #######################################################

filepath = '/media/seagate1/unitemm/KFSD2023.01.03/'

output_path = '/media/seagate1/inw/evan_mcwhirt/KFSD2023.01.03out/'

# Grid configuration
grid_resolution = 500  # meters

z_grid_limits = (500., 9500.) # meters

#######################################################################

# Create output directory if it doesn't exist
os.makedirs(output_path, exist_ok=True)

### GET ALL RADAR FILES USING os.walk() as done in URP 4560

radar_files = []

for root, dirs, files in os.walk(filepath):

    for filename in files:

        # Only include KFSD radar files
        if filename.endswith('_V06'):

            radar_files.append(os.path.join(root, filename))

### Sort files chronologically
radar_files.sort()

if not radar_files:
    raise FileNotFoundError(f"No radar files found in {filepath}")

print(f"Found {len(radar_files)} radar files.")

for filename in radar_files:
    print(filename)

### FUNCTION FROM WILLIAMS: NUMBER OF GRID POINTS & PLOT INTERACTION

###configure interactive plots 
plt.ioff() # turn off any existing interactive modes
plt.close('all') # close any existing windows
if get_backend().lower() != 'module://ipympl.backend_nbagg':
        get_ipython().run_line_magic('matplotlib', 'widget') 
        # this is the critical line that allows using interactive plots ...
        # in a jupyterlab python file. Otherwise, %matplotlib widget only works
        # within a notebook cell or console

### get user input as to bounds for total gridding area this function will be called
def compute_number_of_points(extent, resolution):
    return int(round((extent[1] - extent[0]) / resolution)) + 1

### READ FIRST FILE AND DETERMINE BOUNDS

print("Reading first radar file to determine grid boundaries...")

radar_first = pyart.io.read_nexrad_archive(radar_files[0], exclude_fields=['clutter_filter_power_removed', 'velocity', 'spectrum_width'])

# Get radar location
radar_loc = (radar_first.latitude['data'][0], radar_first.longitude['data'][0])

print("Radar location:", radar_loc)

# Get geographic bounds from first dataset from user input in terminal
points = pyt.get_grid_points_ppi(radar_first)

####################################################
#Copy above here first in order to set full bounds #
####################################################

Lat1 =  42 # points[0][0]
Lon1 = -99.5 # points[0][1]

Lat2 = 45 #  points[1][0]
Lon2 = -93.5 # points[1][1]

#print("Geographic bounds:\n" Lat1, Lon1, '\n', Lat2, Lon2) #DEBUG

### CONVERT LAT/LON BOUNDS TO METERS

deg_lat_1 = Lat1 - radar_loc[0]
deg_lon_1 = Lon1 - radar_loc[1]

deg_lat_2 = Lat2 - radar_loc[0]
deg_lon_2 = Lon2 - radar_loc[1]

earth_radius = 6_371_229.

m_lat_1 = earth_radius * deg_lat_1 * (np.pi / 180.)

m_lon_1 = (earth_radius * np.cos(radar_loc[0] * np.pi / 180.) * deg_lon_1 * (np.pi / 180.))

m_lat_2 = earth_radius * deg_lat_2 * (np.pi / 180.)

m_lon_2 = (earth_radius * np.cos(radar_loc[0] * np.pi / 180.) * deg_lon_2 * (np.pi / 180.))

### DEFINE FIXED GRID BOUNDS

# Ensure limits are ordered from minimum to maximum
x_grid_limits = (min(m_lon_1, m_lon_2), max(m_lon_1, m_lon_2))

y_grid_limits = (min(m_lat_1, m_lat_2), max(m_lat_1, m_lat_2))

print("Fixed grid boundaries:")
print("X:", x_grid_limits)
print("Y:", y_grid_limits)
print("Z:", z_grid_limits)

# Calculate grid dimensions ONCE
x_grid_points = compute_number_of_points(
    x_grid_limits, grid_resolution
)

y_grid_points = compute_number_of_points(
    y_grid_limits, grid_resolution
)

z_grid_points = compute_number_of_points(
    z_grid_limits, grid_resolution
)

grid_shape = (
    z_grid_points,
    y_grid_points,
    x_grid_points
)

grid_limits = (
    z_grid_limits,
    y_grid_limits,
    x_grid_limits
)

print("Grid shape:", grid_shape)


### STEP 2: LOOP THROUGH ALL RADAR FILES

for i, radar_file in enumerate(radar_files):

    filename = os.path.basename(radar_file)

    print(f"\nProcessing {i+1}/{len(radar_files)}: {filename}")

    try:

        # Read radar data
        radar = pyart.io.read_nexrad_archive(radar_file, exclude_fields=['clutter_filter_power_removed', 'velocity', 'spectrum_width'])

### CALCULATE KDP

        # Retrieve KDP
        kdp, phidp = pyart.retrieve.kdp_vulpiani(
            radar,band='S',windsize=10,
            n_iter=10,interp=False,
            prefilter_psidp=True,
            filter_opt={
                'minsize_seq': 5,
                'median_filter_size': 7,
                'thresh_rhohv': 0.65,
                'max_discont': 90},
            parallel=False)

        radar.add_field('specific_differential_phase',
                kdp, replace_existing=True)

### GATE FILTERING

        gatefilter = pyart.correct.GateFilter(radar)

        gatefilter.exclude_below('reflectivity', -20)

        gatefilter.exclude_below('cross_correlation_ratio', 0.85)

        gatefilter.exclude_above('cross_correlation_ratio', 1.02)

### GRID RADAR DATA

        grid = pyart.map.grid_from_radars(radar, gatefilters=gatefilter, grid_shape=grid_shape, grid_limits=grid_limits)

### SAVE GRID

        output_filename = os.path.splitext(filename)[0] + '_grid.nc'

        output_file = os.path.join(output_path, output_filename)

        pyart.io.write_grid(output_file, grid)

        print(f"Saved: {output_file}")

    except Exception as e:

        print(f"ERROR processing {filename}: {e}")
        
        continue

# let the user know the process has completed
print("\nFinished processing all radar files.")

I hope you are understanding of the fact that I was unable to
translate this to a fourth tool in the timeframe I had given 
myself to complete this project. There is the dataset for 
KFSD Sioux Falls SD available in the directories.
