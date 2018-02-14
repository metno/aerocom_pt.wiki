This is a list of stuff that need to be solved as a proof of concept before implementation to aerocom_pt.
# plot several plots at once using multiprocessing
In order to get a running seasonal mean for e.g. the complete AATSR time series, we cannot work with just one year of data anymore. The *easy* way of tackling this is to just read in the entire time series. Another way would be replacing the month of December with the one of the last year for the seasonal mean calculation.

In any case, since the plotting using Python / matplotlib is not fast (there's hundreds of plots per year to make), we might want to try to plot multiple plots at once using the multiprocessing module to speed up things. The basic problem here is that matplotlib and/or some of its back ends (matplotlib can use several back ends for rendering) is not thread safe. See [this stackoverflow thread for reference](https://stackoverflow.com/questions/31719138/matplotlib-cant-render-multiple-contour-plots-on-django) for the basic problem.

The idea of this project would then be to try to plot several plots in parallel using the multiprocessing module. A proof of concept is enough here:
* read daily model file
* plot all days using multiprocessing
* limit the number of processes to half of the logical cores so that we don't start a fork bomb.

# investigate if pandas can distribute a value over time
Problem: in the EBAS database are e.g. precipitation measurements that deliver a weekly value. For the usage for aerocom_pt we need that re-sampled to a daily or hourly value distributing the weekly value evenly over all smaller time steps. As far as I could find out quickly, this kind of distribution is not supported by pandas while the opposite sum function does exist.

The project to investigate is how to solve the time distribution using pandas. User defined re-sample functions can be used according to the [documentation](https://pandas.pydata.org/pandas-docs/stable/timeseries.html#resampling)

# investigate how to calculate timely means only if there's a certain number of measurements with pandas
Problem: We do not want to calculate a monthly mean of a time series if it would be calculated from a very small number of measurements. At this point we want at least 2 measurements, but this number can change.

Possible way of doing that (example: monthly mean, we want at least 3 measurements per month):
* copy time series and replace every non NaN value with 1
* calculate monthly sum of this time series
* calculate monthly mean of data time series
* replace every time step of the monthly mean where the sum is smaller than 3 with NaN

# redo (parts of) aerosol alert in Python
Problem: the current [aerosol alert](https://github.com/metno/CAMS43-Aerosol-Alert) system is shell and nco based and therefore partially pretty slow. Try to speed that up by doing at least parts in Python.
