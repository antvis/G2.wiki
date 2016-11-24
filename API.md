## API

The syntax elements of G2 include the following sections:

* Create the chart's syntax
* Set the data source, modify the data source and column definitions
* Set the geometric element mapping
* Change the coordinate system information
* Set the guide elements to include axes, legends, tooltips and other guides

### create chart

When you create a chart, you only need to set the chart's container, width, height, and margin information

#### new Chart(cfg)

cfg: Detailed configuration parameters

* id: `string` the container id
* container: `HTMLElement` you can also set the DOM of the container without setting the id
* width: `Number` the chart's width
* height:`Number` the chart's height
* forceFit: `Boolean` The width of the adaptive chart, triggered when the window changes
