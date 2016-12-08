## About
We develop interactive heatmap visualizations of large datasets by implementing multiple linked views to present data. Each of the views enables different interactions (such as filtering or relationship analysis) that trigger an instant update of the other views. Users thus benefit from immediate and dynamic data visualizations, gain better understanding of data by applying filters, and develop the opportunity to discover relationships and patterns in the data.  
A heatmap is a visualization used to depict the intensity of data at a certain location. We use a color scheme based on a red-green color gradient to visualize the density. A low density (transparent green color) represents a location with a lower amount of records; a high density (red color) indicates a ‘hotspot’, or a high concertation of records.

### Example: Traffic accidents visualization for Birmingham
![Birmingham traffic accidents](http://webglayer.org/images/user_guide/birmingham-example.png)  

**Heat map:** Showing the traffic accidents in Birmingham. Low intensity of car accidents in the area= green, high intensity= red. The purple icons show schools in the neighbourhood. Blue dots show the locations of single traffic accidents.<BR>
**Data filtering options (right panel)**: The traffic accidents between 8 and 10 AM are selected, with an accident severity of “fatal” and “serious”. Further querying can be done through “day of the week”, “speed limit” and “date”. <BR>
**Parallel coordinates (corner left panel):** Showing relationships among the variables in the dataset. It is clear that the selected accidents occurring between 8 and 10 AM happened on different weekdays, and mostly on single carriageways, dual carriageways, one-way streets and roundabouts with a speed limit of 40 and 30 miles per hour.  <BR>
