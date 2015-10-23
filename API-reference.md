#### WGL(_numrec_, _url_, _divid_)
Instantiates the WGL object. The _numrec_ specify the number of records, _url_ specify the shader folder, _divid_ specify the id of the div element for map rendering.

#### WGL.addHeatMapDimension(_pts_, _name_)
Adds a Heatmap to the dedicated div specified in WGL constructor. _pts_ is an array of consecutive x and y coordinates specified in pixel coordinate system of zoom 0. See the [tutorial](https://github.com/jezekjan/webglayer/wiki/Tutorial) how to prepare data for this. _name'_specify name to be able to refer to that later.


#### WGL.addMapDimension(_pts_, _themap_);
Adds point symbol map. _pts_ is an array of consecutive x and y coordinates specified in pixel coordinate system of zoom 0. See the [tutorial](https://github.com/jezekjan/webglayer/wiki/Tutorial) how to prepare data for this. _name'_specify name to be able to refer to that later.

#### WGL.addPolyBrushFilter(_dim_,_polybrush_);
Register the polybrush filter so that the data can be filtered by polygons. The _dim_ is the name of the visualziation that hold the data that should be filtered. In most cases it identical with the _name_ parameter specified in WGL.addMapDimension or WGL.addHeatMapDimension();

#### WGL.addExtentFilter();
Function enable to filter all the data that are out of the visible space;

#### WGL.addOrdinalHistDimension(sev);
Adds Ordinal dimension. Sev is obeject such as:
{data: sev,  domain: ['1','2','3'] ,  name: 'sev', type:'ordinal' };
Where data is array of values, domain specify the ordinal values in the dataset.



