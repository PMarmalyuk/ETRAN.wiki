* Data Parsing:
* Data Filtering: 
 - standard filtering of zero-coordinates and outliers [[standardFilter]].
* Data Smoothing: 
 - moving average smoother [[movAvgFilt]];
 - running median smoother [[medianFilt]]; 
 - Savitzky-Golay smoother [[savGolFilt]].
* Event Detection: 
 - velocity threshold [[IVT]];
 - dispersion threshold [[IDT]];
 - adaptive velocity threshold by Nystrom and Holmqvist [[ANH]].
* Parameter Estimation (SubFunctions): 
 - trajectory length [[trajDurationEstimator]];
* Distance Metrics/Measures: