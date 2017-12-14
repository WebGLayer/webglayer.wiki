This is a API reference for version v1.2.0.

#### WGL.init(_numrec_, _url_, _divid_)
Initialises the WebGLayer. The _numrec_ specify the number of records, _url_ specify the shader folder, _divid_ specify the id of the div element for map rendering.

#### WGL.addHeatMapDimension(_pts_, _name_)
Adds a Heatmap to the dedicated div specified in WGL constructor. _pts_ is an array of consecutive x and y coordinates specified in pixel coordinate system of zoom 0. See the [tutorial](https://github.com/jezekjan/webglayer/wiki/Tutorial) how to prepare data for this. _name'_specify name to be able to refer to that later. Returns WGL.dimension.HeatMapDimension object.


#### WGL.addMapDimension(_pts_, _themap_);
Adds point symbol map. _pts_ is an array of consecutive x and y coordinates specified in pixel coordinate system of zoom 0. See the [tutorial](https://github.com/jezekjan/webglayer/wiki/Tutorial) how to prepare data for this. _name'_specify name to be able to refer to that later. Returns  WGL.dimension.MapDimension object.

#### WGL.addPolyBrushFilter(_dim_,_polybrush_);
Register the polybrush filter so that the data can be filtered by polygons. The _dim_ is the name of the visualization that hold the data that should be filtered. In most cases it identical with the _name_ parameter specified in WGL.addMapDimension or WGL.addHeatMapDimension();

#### WGL.addExtentFilter();
Function enables to filter all the data that are out of the visible space;

#### WGL.addOrdinalHistDimension(_datao_);
Adds Ordinal dimension. _datao_ looks like:
{data: sev,  domain: ['1','2','3'] ,  name: 'sev', type:'ordinal', label: 'accident servelity' },
where data is array of values, domain specify the ordinal values in the dataset.

#### WGL.addLinearFilter(_datao_, _steps_ ,_name_)

Adds filter to the data object. The _datao_ is the same as in WGL.addOrdinalHistDimension(_datao_). _steps_ specifies the number of steps of the filter (for ordinal data most probably same as the number of elements in the domain). _name_ specify the name of the filter for later use.

#### WGL.addLinearHistDimension(_datao_);
Adds linear dimemension. _datao_ looks like:
{data: hours,  min:0, max:24, num_bins: 24, name: 'hours',type:'linear'},
where data is array of values, min and max specify the value range and num_bin the number of bins for aggregation.

#### StackedBarChart(_datao_, _divid_, _xlabel_, _filterId_);
Constructs the stacked bar chart (based on d3) with filters for the Ordinal or Linear dimension. _datao_ is same as for WGL.addLinearHistDimension or WGL.addOrdinalHistDimension, _divid_is the id of div element, where the chart should be rendered, _xlabel_ is label for x axis.

#### WGL.addCharts(_charts_);
adds the list of StackedBarChart object that will be updated on filter changes.

#### WGL.initFilters();
Initialize and apply all the filters for the first time.

#### WGL.filterDim(_dimname_, _filter_, _filterId_, _dorendering_);
Filters the dimension of the name _dimname_. _filter_ is array of filters that should be applied. E.g. {0:[0,1], 1:[2,3]}, the  _filterId_ is the id of the filter and the _dorendering_ is Boolean that indicates whether to re-render or not (default is true). In the case of spatial dimension the filter is a and array of triangles vertices that composes the spatial filter.


#### WGL.mcontroller.zoommove(_zoom_, _topleft_);
Renders the map for give _zoom_ and _topleft_ parametr. See tutorial [tutorial](https://github.com/jezekjan/webglayer/wiki/Tutorial) for details.

#### WGL.getManager().updateMapSize();
Updates the size of the map. Usually triggered when the browser window is changed

#### WGL.mcontroller.resize();
Resize the map drawing area according the size of the map div.



