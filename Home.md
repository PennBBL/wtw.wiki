**Author:** Min Kang (minskang@sas.upenn.edu)  
**Date:** October 26, 2018  
  
***
# Subjects  
Data for Willingness to Wait (WTW) are pulled from two studies, NODRA and GRMPY.  
  
As of 09/25/2018, there are 100 subjects from NODRA and 145 from GRMPY. 8 of these subjects completed both studies, so the current N is 100+145-8=237.

***
# Paths on chead
## Raw data  
For nodra: /data/jux/BBL/studies/reward/rawNeuroec/wwt  
For grmpy:/data/jux/BBL/studies/grmpy/rawNeuroec/*/*/*qtask.mat  
  
## Processed data
For nodra:  
/data/jux/BBL/studies/reward/processedNeuroec/wtw/WTW_Compiled_*.csv  
/data/jux/BBL/studies/reward/processedNeuroec/wtw/txt_output/qtask_nodra  
  
For grmpy:  
/data/jux/BBL/studies/grmpy/processedNeuroec/wtw/WTW_Compiled_*.csv  
/data/jux/BBL/studies/grmpy/processedNeuroec/wtw/txt_output/qtask_grmpy  
  
## Codes
For nodra: /data/jux/BBL/studies/reward/processedNeuroec/wtw/scripts  
For grmpy: /data/jux/BBL/studies/grmpy/processedNeuroec/wtw/scripts

***
# Processing pipeline  
[study] = reward/nodra OR grmpy  
  
/data/jux/BBL/studies/[study]/processedNeuroec/wtw/scripts/anGrp_[study]_MK.m is a Matlab function that is called using `anGrp_[study]_MK` verbatim within matlab.  
  
This requires the following subfunctions:  
* /data/jux/BBL/studies/[study]/processedNeuroec/wtw/scripts/subFx_analysis/  
  * ciplot.m  
  * plotGroupSC.m
  * runningWtw.m
  * smartJitter.m
  * createIndivPlots.m  
  * qtask_kmSurvival.m  
  * runningWtw_plot.m  
  * ssPlot.m  
  * plotByGrp.m
  * qtask_plotKm.m
  * runStatTests.m  
  * txtOutput.m
* /data/jux/BBL/studies/[study]/processedNeuroec/wtw/scripts/subFx_load/
  * load_[study]_MK.m
* /data/jux/BBL/studies/[study]/processedNeuroec/wtw/scripts/txtOutputProcesser_[study].R  
  
This creates individual .txt outputs in /data/jux/BBL/studies/[study]/processedNeuroec/wtw/txt_output/qtask_[study], which are compiled in /data/jux/BBL/studies/[study]/processedNeuroec/wtw/WTW_Compiled_*.csv