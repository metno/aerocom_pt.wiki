The purpose of this document is to collect some ideas of how to structure the aerocom_pt so that it becomes most useful.


## Design principles (very unsorted)
* coding is done in python >= 3.6
* Follow the Python coding style guides as in https://www.python.org/dev/peps/pep-0008/
1. constants are all upper case
* There is only one constant module
* time series data is stored using the pandas and xarray modules (or iris, but that is using pandas as well)
* command line interface where feasible; avoid need to write files for automation for standard stuff; full configuration via ini files (NO source code)
* time frames with daily accuracy (start date and end date)
* no fixed paths (put path in paths.ini file in main directory)
* divide into groups: 
1. reading
2. writing
3. statistics
4. special plotting (simple plotting (e.g. maps; time series) is part of the data objects. Corner cases exist.

* parts are importable as a python module (e.g. read Aeronet data, read model data) and result in an data object
* every data object contains also basic plotting routines (in principle already the case since the underlying pandas and xarray modules provide that)
* foresee any time step size (can be easily handled by pandas)






## Current state of the elder AerocomPythonTools
* start and end date existing (easily handled using pandas)
* some things have a command line interface
* no data objects, but dictionaries (structures)
* several constant modules
* no honouring of PEP-8 which will confuse other python programmers
* obs read: AERONETSun2.0, AERONETSDA2.0, AeronetSun_2.0_AP, AeronetSun_2.0_NRT, EEAAQeRep
* model read: multi annual time series using MFDataset class
* plotting: Maps (without weighted mean, but iris has that), scatterlog (without value logging), time series plots


## Things to do right before the source can be opened for collaboration
* honour PEP-8 (comply to Python programming style guides)
* Make the constants right
1. move easy things to ini file(s) and read them from there
2. implement paths.ini
3. implement single constant module
* create at least one data object (e.g. Aeronet reading) for reference
* try iris for model data reading (will also bring some plotting infrastructure and area weighted means)

## Questions to answer
* in general: **invent something own or try to fork / contribute to existing projects like iris or cis tools**
* can we use external library for model data reading (e.g. iris)
* style of data object in general (e.g. station data as structure per station or per data point); keep in mind: L2 satellite data for which the latter might be the only way of doing things. Problem with that: station meta data, possible solution: 'data base link' to station meta data per data point

* can the plotting be done in multiprocessing? (problem: matplotlib is not thread safe), but it might be possible to copy data granules to a data object that can be plotted as a sub process.

## known problems
* pandas/xarray does not know about the difference between intensive and extensive properties (e.g. properties with mass: precipitation, deposition). As far as I know it does not have a resample function to distribute mass as we need it to read the EBAS data base (sum is there). Solving this is possible, but likely needs some digging into the pandas documentation.

## important things not forget
* we need to know for all variables, if it is intensive or extensive to do averaging or sum. (See known problems)