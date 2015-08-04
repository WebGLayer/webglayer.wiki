Everything important in WebGLayer is scoped under `WGL`. To be able to call WGL constructor you need to know the number of records you are going to visualize and the link to the folder where you locate your shaders. Shaders are small programs dedicated for GPU rendering. You have to move the `shaders` folder that contains the default programs and copy it ideally as a subfolder to your directory with html files. Then you can use the constructor WGL(numrec,url), where numrec is the number of records and url is to folder where you copy the `shaders` folder.




To be able to start to configure your visualization you need at first to load your data set.

 Lets assume that we have loaded object 'data' that consist of e.g. 4 equal size array where each array correspond to one column of the dataset.

