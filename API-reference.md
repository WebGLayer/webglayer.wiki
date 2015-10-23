#### WGL(numrec, url, divid)
Instantiates the WGL object. The numrec specify the number of records, url specify the shader folder, divid specify the id of the div element for map rendering.

#### WGL.addHeatMapDimension(pts, name)
Adds a Heatmap to the dedicated div specified in WGL constructor. 'pts' is an array of consecutive x and y coordinates specified in pixel coordinate system of zoom 0. See the [tutorial](https://github.com/jezekjan/webglayer/wiki/Tutorial) how to prepare data for this. 'name' specify name to be able to refer to that later.


#### WGL.addMapDimension(data.pts, 'themap');
#### WGL.addPolyBrushFilter('themap','polybrush');