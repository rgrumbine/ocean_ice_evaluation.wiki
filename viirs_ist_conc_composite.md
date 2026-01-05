Composite an arbitrary number of VIIRS IST files -- ice surface temperature and concentration -- on to a grid (currently 1/12th degree grid of the operational sea ice concentration analysis).

The files composited by the included composite.sh are plain text, separated by hour and instrument (npp, n21, j01).
Each line is<br/>
i,j lat lon concentration sigma_concentration temperature sigma_temperature N

where i,j are the i,j coordinates on the grid, lat lon is positive north and east.
Concentration is in %, so 0-100. Sigma_concentration is the standard deviation (or, at least, square root of variance). Temperature is the surface skin (whether ice or snow) temperature, and N is the number of observations.

For operational use, Bob composites all these down to a daily average of all three satellites and applies a filter. If the observation (in the composited grid cell) doesn't pass the filter, it's ignored. The filter is:<br/>
temperature < 268.545 and scale > 125.005<br/>
where scale = N/cos(lat)<br/>
Unfortunately, warm ice is often just a weather feature. Scale ensures that the grid cell was well-observed. The viirs instrument has a 750 m footprint at the wavelengths used for ice detection so getting over 125 observations in a ca. 100 km^2 grid cell from 14 orbits of 3 satellites is not difficult.
