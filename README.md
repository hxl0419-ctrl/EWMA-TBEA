# EWMA-TBEA
### This is the code file for the paper "EWMA Schemes with Different Statistics for Detecting Changes in Time Between Events and Amplitude".
### Time:  2025.11.3

Code File and Description：

File name: abfrommusd
Description: This MATLAB script is used to verify whether the parameters of different distributions (such as Gamma, Normal, etc.) are correct.

File name: pdfTX、cdfTX
Description: These two MATLAB scripts are respectively used to calculate the probability density of the random variable at a specific point x and the probability of the random variable being less than or equal to a specific value x, and are subsequently utilized to compute control limits.

File name: pdfZ_Z1、cdfZ_Z1、pdfZ_Z2、cdfZ_Z2、pdfZ_Z3、cdfZ_Z3
Description: These six MATLAB scripts are used to calculate the probability density function and cumulative distribution function of the statistic Z1、Z2 and Z3.

File name: EZ_1、EZ_2、EZ_3
Description: These three MATLAB scripts are used to calculate the mathematical expectations of the three statistics Z1, Z2, and Z3.

File name: RunOpttbeaLam
Description: This MATLAB script is used to optimize the parameters of the EWMA-TBEA control chart, specifically by employing the bisection method to identify the optimal upper control limit (UCL) under a given target Average Run Length (ARL).

File name: rluewmatbea
Description: This MATLAB script calculates the Average Run Length of the EWMA-TBEA control chart based on the Markov chain approach.

File name: rlUewmaExpS_Z1、rlUewmaExpS_Z2、rlUewmaExpS_Z3
Description: These three MATLAB scripts calculate the Average Run Lengths of the EWMA-TBEA control charts for the three statistics Z1, Z2, and Z3 respectively, using Monte Carlo simulation.

File name: outrluewmatbea
Description: This MATLAB script is used to systematically evaluate the performance of the EWMA-TBEA control chart under different process shift scenarios.

File name: rlucusumtbea
Description: This MATLAB script calculates the Average Run Length of the CUSUM-TBEA control chart based on the Markov chain approach.

File name: outrlucusumtbea
Description: This MATLAB script is used to systematically evaluate the performance of the CUSUM-TBEA control chart under different process shift scenarios.

File name: EARLewmatbea
Description: This MATLAB script is designed to calculate the expected average run length of the EWMA-TBEA control chart.

File name: EARLForCombinations
Description: This MATLAB script is designed for batch testing the comprehensive performance of different parameter combinations, serving as a complete performance evaluation system for the EWMA-TBEA control chart.

File name: plotShewhart、plotEWMA、plotCUSUM
Description: These three MATLAB scripts generate Figure4 included in the main article.

File name: plotTchangeonly、plotXchangeonly、plotXTchange
Description: These three MATLAB scripts generate Figure2 and Figure3 included in the main article.
