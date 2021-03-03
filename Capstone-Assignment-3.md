Results


Frequency Distributions of Variables

The merged dataset record count was 3,046 with each record representing a single US county and cases and deaths reflecting data reported for July 2, 2020.   Table 1 shows the descriptive statistics for the quantitative variables in the data set.   

Table 1: Descriptive Statistics for Data Analytic Variables 


Quantitative Variables
Never
Rarely
Sometimes
Frequently
Always
Cases
Deaths
Mask
Score
Mean
0.079
0.082
0.121
0.207
0.511
825.5
34.6
74.7
STD
0.058
0.054
0.058
0.063
0.150
3788.5
184.0
10.2
Min
0.000
0.000
0.001
0.029
0.115
1.0
0.0
35.8
25%
0.033
0.040
0.078
0.164
0.397
22.0
0.0
67.4
50%
0.067
0.073
0.115
0.204
0.500
88.0
2.0
75.0
75%
0.111
0.113
0.155
0.246
0.616
372.0
10.0
82.4
Max
0.432
0.384
0.422
0.549
0.889
107667.0
4609.0
96.2

Some observations based on the statistics above:

Most counties had a very small number of Covid-19 cases and deaths on July 2, 2020 with a few counties having a very large number of cases and deaths.  The 75th percentile value for cases was only 372 and the 75th percentile for deaths was only ten.

Mean for “Always” responses was 0.51 or close to half the population and the mean value for “Frequently” responses was 0.21 or close to one fifth of the population.

Standard deviations were very small for mask responses but were very large for cases and deaths due to the first observation which highlighted the geographic distribution of cases and deaths.  Note:  In July, 2020 cases were peaking in New York City and several other cities but many counties in the south and midwest had little or no cases.

Table 2 shows how the “mask sentiment” variable was defined to group the mask score values into roughly equal categories.


Table 2: Frequency Distribution for Mask Sentiment 


Low
Medium
High
Very High
Count
766
766
761
753
Percentage
25.14
25.14
24.98
24.72


Graphical Analysis and Correlation

Table 3 presents univariate histograms of each of the quantitative variables with some analysis of the shape and range of the date.  Graphs for cases and deaths illustrate the skewed nature of the data described by the descriptive statistics in the previous section.
 
Table 3:  Univariate Histograms


Skewed right, large number of counties with zero cases.
Skewed right, large number of counties with zero deaths.


Symmetrical - broadest range for responses.
Symmetrical - starting to skew right.


Skewed right with narrow range.
Skewed right with narrow range.


Skewed right with narrow range.
Skewed left.

Table 4 presents linear scatter plots of mask score to cases and deaths.   Both plots show a small positive correlation between the variables and both illustrate the impact the skewed nature of the data has on the analysis.   We can see that counties with less cases and less deaths had lower mask scores vs counties with more cases and more deaths.


Table 4:  Linear Scatter Plots




Pearson correlation tests were run to further analyse the linear scatter plot results.

Pearson Correlations Results:

Mask Score and Deaths:   
Pearson Score (r):  0.22 (r-Squared:  0.05)
P-Value:  1.80 e-35

Mask Score and Cases: 
Pearson Score (r): 0.23 (r-Squared:  0.05)
P-Value:  5.70 e-38

In both cases, this indicates a small positive correlation that is statistically significant due to a very small P-Value.  
