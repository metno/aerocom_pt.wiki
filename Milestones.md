List of milestones to be met fro transition to aerocom_pt
# Minimum feature set for usefulness 
## be able read the most basic model variables
od550aer, od550lt1aer, ang4487aer
1. model read

   be able to read aerocom phase 2 and phase 3 file standard. 

1. Calculate monthly, seasonal and yearly means
2. map plot is as we want it

   do not forget the colorbars for at least the most basic variables (od550aer, od550lt1aer, ang4487aer)
3. area weighted global mean calculation working

   write the global mean into statistics file or database (the latter will avoid file locking problems with multi processing, but will make access more complicated).

## be able to plot observations
1. read a selected number of observations networks

   * AERONETSun V3 L1.5 and L2.0
   * AERONET SDA V3 L2.0

2. plot the time series plots

   daily and monthly; 

