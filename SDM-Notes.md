## TOC Fuzzyfication

This fuzzification method utilized the symbolization of the input raster that has been applied in the map document table of contects (TOC). The symbolization in the TOC defines the number of classes and this tool rescales those classes (1...N) to the range [0,1] by (C - 1)/(N-1) where C is the class value and N is the number of classes.

INPUT

Input Raster
Reclass Field
Number of Classes

OUTPUT

Fuzzy Membership Raster

## Calculate Bends

Convert a polyline feature class to a points feature class whilst calculating the degrees of turning at each point for the interior vertices of the polyline. Right bend is negative; left bend is positive. Bend=400 signifies first and last vertices of the polyline.

INPUT: LineString

OUTPUT: Point

### Pseudocode

## Characterize Polylines

Calculate various statistics that define the character of a polyline from length based subsets of the entire line. For example, can be used to find subtle bends within a longer curving polyline. See the Tool Help for definitions of the attributes that will be written to the output feature class. See Usage Tips in the Tool Help file for an example analyses

INPUT: LineString

targetLength

MinimunAngle

MaximunAngle

OUPUT: MultiLineString? (polyline)

### Pseudo code

## Check Data Areas

This tool reports the area of the input Evidence rasters. Use this tool to confirm that the evidence rastes is properly cliipped to the Study Area. Note that slight differences in areas can occur due to differences in cell size or origin. Small differences, less than a few percent, can be ignored. An evidence raster with considerably larger area than the study area can distort the weights considerably. The Environment parameters for an SDM model should all be set before running this tool. See the Help for the Calculate Weights tool for details on the Environment parameters.


