# What is filtering in conjunction with aerocom_pt?
A filter is everything that limits the data in aerocom_pt. E.g. limit the plot area, exclude certain values, etc. 

There is a filter that does nothing, but is needed since every plot needs to have a filter. This filter is called **WORLD**.
Several filters can be applied at one after another (in the current aerocom-tools e.g. ATSRCP-EUROPE). The order is important.

# Data types a filter might need to handle
1. model data (pixels, several time steps)
1. observation data
1. model co-located with observation data

# filter types
## rectangular map filters
* This filter limits the plot area to a rectangular area, e.g. EUROPE. 
* The code needs to cover all data types

## pixel based map filters
* This filter limits the pixel plotted to any shape that can be made with pixels, e.g. OCNhtap in the current aerocom-tools.  
* The code needs to cover all data types.
* the pixel map comes from netcdf files that consist of one time step and has to have exactly the same resolution as the model data. Pixels to be kept have the value '1'

## common point filter (slightly lower priority)
* this filter is used to mask model data points that are common across several 'models' (usage is for satellite retrievals).
* filtering code needs to cover model data only
* the pixel map comes from netcdf files that have the same dimensions as the corresponding model data (so also a time variable) Pixels to be kept have the value '1'
* needs also code to produce the filter data

## data filter
* This filter removes data points based on values within a variable or based on another variable
* filtering code needs to cover all data types
* filter might need additional variables to be read
* filter might need additional variables to be calculated
* filter might *not* show up in the plot file name (e.g. SatelliteFlag in the current aerocom-tools that just remove observational data where not satellite retrieval provided data)
