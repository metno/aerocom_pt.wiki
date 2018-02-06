This is a list of stuff that could be solved before implementation to aerocom_pt.
# multiprocessing
In order to get a running seasonal mean for e.g. the complete AATSR time series, we cannot work with just one year of data anymore. The *easy* way of tackling this is to just read in the entire time series. Another way would be replacing the month of December with the one of the last year for the seasonal mean calculation.

In any case since the plotting using Python is not fast, we might want to try to plot multiple plots at once using the multiprocessing module