***
# Draw the fragility curve
In structural analysis, the fragility curve is used to derive the probability of failure (or going to certain condition state) given the intensity of hazard (e.g. rock fall, magnitude of a seismic force)

Following picture shows three fragility curve for 3 different condition state based on the volume of rock fall. The data is Swiss data and calculated by my friend Dr. Dilum Fernando (dilum.fernando@uq.edu.au)

![Fragility Curve](https://raw.githubusercontent.com/namkyodai/R-statistics/master/graphs/fragilitycurve.jpg)

Here goes the data and code for this graph

Data: https://github.com/namkyodai/R-statistics/blob/master/data/fragility.csv

Code: https://github.com/namkyodai/R-statistics/blob/master/fragility.R



***
# Overlapped bar chart with pattern
This is a simple graph that allows to plot overlapping bar on top of other. Each bar can be customized with its own pattern.

![Overlap bar chart](https://raw.githubusercontent.com/namkyodai/R-statistics/master/graphs/overlapbarchart.jpg)

In this figure, the two shaded bars represent the percentages of each categories (called 1 and 2). The red box is just the sum of percentage of category 1 and 2.

Link to the code is https://github.com/namkyodai/R-statistics/blob/master/overlapbarchart.R

***
# Evolution of condition states in Markov model
When working with a Markov model, drawing a evolution of condition state is sometimes useful to show the change in the state probability visually over time.

An example of a 5 discrete condition state Markov transition probability is
https://github.com/namkyodai/R-statistics/blob/master/data/mtp.csv

The evolution of condition state over time will be shown in following figure.


![](https://raw.githubusercontent.com/namkyodai/R-statistics/master/graphs/CSevolution-Markov.jpg)

Link to the code is https://github.com/namkyodai/R-statistics/blob/master/conditionstateevolution-Markov.R

