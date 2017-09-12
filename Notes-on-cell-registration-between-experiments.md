_Note: this code has been tested with **MATLAB r2015a**_

This method pairs neurons from separate recordings based on x,y proximity. Spatial cell maps from separate experiments are registered to each other, and transformed coordinates are paired based on nearest neighbor distance. z position is not considered in this algorithm.

To run co-registration algorithm you will need to use Mosaic to extract individual tiff files for each cell for each experiment. Tiff images should be named similar to `ics*.tif`, where a number will stand in place of the `*`. Images for separate experiments (days) should have separate paths.

### Cell registration in MATLAB
1. Download files and add path to all files in MATLAB
2. Use `mapCells.m` to get coordinates for reference map

```matlab
[cellmap, coordinates] = mapCells;
```

3. Use `mapReg.m` to re-align images. It will first prompt you to select the directory containing the images (ic tiff images) that you would like to register to a previous set of collected cells. A second window will pop up and prompt you to select your second set of cells to which you will use to register your images (this will likely be your first data set collected from a subject and the same set from step 1). This function returns new transformed image, new coordinates, and transform matrix. You will need the second output variable, `coordtf`, for step 4.

```matlab
[newmap, coordtf, tform] = mapReg;
```

4. Use `pair.m` to register cells across sessions. Inputs are coordinates from 'reference' set and the transformed coordinates generated from the previous step (3), first and second input argument, respectively. The third input argument sets the threshold for maximum distance to pair neurons between sets (note: 3 is used as a place holder and should be determined in relation to the size of your cell population. Please see Ziv et al and Jennings et al.). Outputs are (1) an array of the matching pair cell from reference set (if no match, an index greater than number of cells of reference will be assigned) and (2) the distance between each pair.  
`neighbors.m` may be useful for deciding threshold.

```matlab
neighbors(coordinates, coordtf)  % optional
[refmatch, pairdistance] = pair(coordinates, coordtf, 3);
```

