This is a list of stuff that could be solved before implementation to aerocom_pt.
# multiprocessing
In order to get a running seasonal mean for e.g. the complete AATSR time series, we cannot work with just one year of data anymore. The *easy* way of tackling this is to just read in the entire time series. Another way would be replacing the month of December with the one of the last year for the seasonal mean calculation.

In any case, since the plotting using Python is not fast, we might want to try to plot multiple plots at once using the multiprocessing module to speed up things. The basic problem here is that matplotlib and/or some of its back ends (matplotlib can use several back ends for rendering) is not thread safe. See [this stackoverflow thread for reference](https://stackoverflow.com/questions/31719138/matplotlib-cant-render-multiple-contour-plots-on-django).

The idea of this project would then be to try to plot several plots in parallel using the multiprocessing module. A proof of concept is enough here:
* read monthly model file
* plot all months using multiprocessing
* limit the number of processes to half of the logical cores so that we don't start a fork bomb.

