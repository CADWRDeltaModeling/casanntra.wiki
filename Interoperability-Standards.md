
1. Simulation output or data that feeds training will be provided in csv files.
    *  One file per case (so that adding a case is just plopping a file and perhaps updating a list)
    *  sep = comma  date format is 2018-12-28 and if needed ISO time format 2018-12-28T14:30. Note that all I care about really is 1) no 24:00 like DSS, no spaces, lexicographical order = chronological.
    * float_format="%.2f" for all variables or something similar to both save space  and make read/write code simple
    * Add "model" (e.g. DSM2, SCHISM,RMA), scene ("base", "suisun","cache","slr3ft"), and case (are we just using integer codes?) as columnts. 
    * file names should end in those characteristics, underscore separated *otherstuffyouneed_schism_suisun_1.csv*


2. Use units that make sense to CalSIM. That would mostly be feet, feet^2 (for energy), ft^3/s for flow including NDOI, km for X2. 

3. Time ranges in csv should be "spun-up".

4. No lags stored. Do this programmatically, and if you want fast recalculation we can use disk (diskcache) or in-memory (functools.lru_cache) caching.

5. Tentatively the files should be daily. I prefer it be decimated: averaged with a godin or cosine_lanczos(ts,'40h') filter operation and then .resample('d').asfreq(). I did not understand why the special function "at_midnight" was needed, but maybe there was a reason. Anyhow, that is RMA's business that would be upstream of this effort.  

6. Files can be, and are expected to be, supersets of required data. 

7. It would be nice to agree on common names for the inputs. As part of calsurrogate I will be expecting inputs with conceptual names like "sac".  I prefer pythonic labels (lower case underscore, but mostly only one word). We can have a table somewhere to describe the metadata. Some simple ones used in the past are:

    * A comment on the data format and metadata is [here](../blob/main/data/readme.md)

8. Probably less agreement on output ... but it would be a superset of what might be used for training: emm_ec, jer_ec, etc.

9. We agree about tidal energy and tidal range computations, but I'd like to see us put it in the code just to make it well documented as well as our choice of station. 

    * Currently this is at SFFPX and uses the following:

    > `filt_df = cosine_lanczos(df.copy(),cutoff_period='40H', padtype='odd') # <z>`
    > `nrg_df = cosine_lanczos((df - filt_df)**2, cutoff_period ='40H', padtype='odd') # = < (z- <z>)^2 >`
    > `nrg_df = nrg_df.resample('D', closed='right').mean()`

10. We probably have more to sort through making our consumptive use and ndoi tally with CalSIM.
