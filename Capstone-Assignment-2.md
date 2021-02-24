Methods

Sample

Two datasets were used for this project.   Both were found using Google’s Dataset Search Tool and both were published by the New York Times.   The first dataset was the “(Coronavirus) Mask-Wearing Survey Data” which included roughly 250,000 survey responses from July 2, 2020 to July 14, 2020 via interviews conducted by Dynata.   

The publisher used the following methodology to transform the data into county level estimates:

To transform raw survey responses into county-level estimates, the survey data was weighted by age and gender, and survey respondents’ locations were approximated from their ZIP codes. Then estimates of mask-wearing were made for each census tract by taking a weighted average of the 200 nearest responses, with closer responses getting more weight in the average. These tract-level estimates were then rolled up to the county level according to each tract’s total population. 

The second dataset was “Coronavirus (Covid-19) Data in the United States” which was released by the New York Times as series of data files with cumulative counts of coronavirus cases in the United States, at the state and county level, over time compiled from state and local governments and health departments in an attempt to provide a complete record of the ongoing outbreak.  This project uses the county level data and the variables are described in the next section.

Variables


Mask-Wearing Survey Data

Survey Question:  “How often do you wear a mask in public when you expect to be within six feet of another person?”

Data Variables:

COUNTYFP: The county FIPS code.
NEVER: The estimated share of people in this county who would say never in response to the question 
RARELY: The estimated share of people in this county who would say rarely
SOMETIMES: The estimated share of people in this county who would say sometimes
FREQUENTLY: The estimated share of people in this county who would say frequently
ALWAYS: The estimated share of people in this county who would say always

Coronavirus Data

Data description provided by the publisher:

Each row of data reports the cumulative number of coronavirus cases and deaths based on our best reporting up to the moment we publish an update. Our counts include both laboratory confirmed and probable cases using criteria that were developed by states and the federal government. Not all geographies are reporting probable cases and yet others are providing confirmed and probable as a single total. 

Data Variables:

Date:  The date of the reported cases and deaths
County:  The US County
State:  The US State
FIPS:  The county FIPS code
Cases:  The cumulative number of coronavirus cases for the date and county.
Deaths:  The cumulative number of coronavirus deaths for the date and county.

Statistical Methods


Data Preparation

The Coronavirus Data dataset was filtered by date to only include county data for July 2, 2020 since this was the first date of the mask survey data.

The resulting Coronavirus dataset was merged with the Mask-Wearing Survey dataset by county FIPS code.

A new quantitative variable was created called “mask score” to provide a weighted value derived from the values of the Mask-Wearing Survey responses using the following formula:

ALWAYS * 100 + FREQUENTLY * 75 + SOMETIMES * 50 + RARELY * 25 + NEVER * 0

This variable provides a comparative score to gauge the mask-wearing sentiment of the county.

A new categorical variable was created called “mask sentiment” to provide a value derived from the mask score based on the following chart:

Mask Score Range
Mask Sentiment (Category)
0 to 67.4
Low
67.5 to 75.0
Medium
75.1 to 82.4
High
82.5 and higher
Very High

Values for mask score range were chosen to divide the data into roughly equal groups.
 
Data Analysis

The distributions for the quantitative variables were evaluated by calculating the mean, standard deviation (STD), twenty-fifth percentile, fiftieth percentile, and seventy-fifth percentile,  minimum and maximum values.

A frequency distribution was evaluated for the mask sentiment categorical variable to ensure that the data was grouped into roughly equal categories.

Univariate histograms were created and analysed for each of the variables as well as linear scatter-plot diagrams to view mask score compared to cases and deaths.

Pearson testing for correlation (the degree of linear relationship between the variables) was run between the quantitative variables “mask score” and “deaths”, and “mask score” and “cases”.
