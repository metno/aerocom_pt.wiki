List of milestones to be met for transition to aerocom_pt
# Minimum feature set for usefulness 
be able read the most basic model variables
od550aer, od550lt1aer, ang4487aer
1. model read

   * be able to read aerocom phase 2 and phase 3 file standard.
   * Be able to read an arbitrary time frame, smallest time step is daily at this point
   * foresee smaller time steps (e,g, 3hrs, 1hr)
   * source netcdf files all have same time step size

1. Calculate monthly, seasonal and yearly means
2. map plot is as we want it
   * [example for ang4487aer](http://aerocom.met.no/cgi-bin/aerocom/surfobs_annualrs.pl?PROJECT=cci-Aerosol&MODELLIST=CCI-Aerosol-ALL&FULL=explicit&INFO=nohover&PERFORMANCE=ind&YEARFILTER=ALLYEARS&PSFILTER=ALLVARS&Type0=MAP&Run0=AATSR_SU_v4.3&Parameter0=ANG4487_AER&Station0=WORLD&Year0=an2012&Period0=mALLYEAR)
   * do not forget the colorbars for at least the most basic variables (od550aer, od550lt1aer, ang4487aer)
   * plot parameters are variable specific (ranges, steps, etc. all that is plot_varcharacteristics right now)

3. area weighted global mean calculation working

   write the global mean into statistics file or database (the latter will avoid file locking problems with multi processing, but will make access more complicated).
4. transfer plots to aerocom web server

# Add observations: plot the OBSERVATIONS-ONLY 'model'
1. read a selected number of observations networks

   * AERONETSun V3 L1.5 and L2.0
   * AERONET SDA V3 L2.0

2. plot the time series plots

   [monthly only](http://aerocom.met.no/cgi-bin/aerocom/surfobs_annualrs.pl?PROJECT=cci-Aerosol&MODELLIST=CCI-Aerosol-ALL&FULL=explicit&INFO=nohover&PERFORMANCE=ind&YEARFILTER=ALLYEARS&PSFILTER=ALLVARS&Type0=SERIES&Ref0=AERONETSun2.0&Run0=OBSERVATIONS-ONLY&Parameter0=ANG4487_AER&Station0=AbracosHill&Year0=an2005&Period0=mALLYEAR)

   Foresee different time steps 

3. plot the [sitelocation](http://aerocom.met.no/cgi-bin/aerocom/surfobs_annualrs.pl?PROJECT=cci-Aerosol&MODELLIST=CCI-Aerosol-ALL&FULL=explicit&INFO=nohover&PERFORMANCE=ind&YEARFILTER=ALLYEARS&PSFILTER=ALLVARS&Type0=SITELOCATION&Ref0=AERONETSun2.0&Run0=OBSERVATIONS-ONLY&Parameter0=ANG4487_AER&Station0=EUROPE&Year0=an2005&Period0=mALLYEAR) plots

   also needs filtering of at least the rectangular regions

# add co-location
1. write co-location routine

   remember several time step sizes
1. add command line interface

   There are no classic include files in Python. Use a command line interface instead (argparse module)
2. scatter plots

   write statistics to data base
3. scatter density plots
3. time series plots of obs and model data
3. ZONAL plot (model data only)
4. ZONALMEAN plot
4. histograms


# complete missing plots
1. STATMAP-BIAS
2. STAMAP-R
3. MEASUREMENT-MAP
   write total number of days to data base
5. SCORE plot

# complete variable support
1. add more obs networks
   * Airbase
   * EBAS
   * EARLINET
   * DUST
   * AERONET INV

2. add more variables

# complete filtering
1. pixel based map filters
2. data value based filtering
3. common point filtering


# add profiles plots