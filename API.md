
The syntax elements of G2 include the following sections:

* Create the chart's syntax
* Set the data source, modify the data source and column definitions
* Set the geometric element mapping
* Change the coordinate system information
* Use statistical functions
* Set the guide elements to include axes, legends, tooltips and other guides

## create chart

When you create a chart, you only need to set the chart's container, width, height, and background information

### new Chart(cfg)

cfg: Detailed configuration parameters

```js
var chart = new G2.Chart({
  id: 'c1',
  width: 1000,
  height: 500,
  plotCfg: {
    margin: [10, 20, 10, 20],
  }
});
```

* id: `string` the container id
* container: `HTMLElement` you can also set the DOM of the container without setting the id
* width: `Number` the chart's width
* height:`Number` the chart's height
* forceFit: `Boolean` The width of the adaptive chart, triggered when the window changes
* plotCfg: `Object` Chart's background, border, margin
  + margin: `Array|Number` The four sides of the chart are reserved for blank areas
   ![margin](https://os.alipayobjects.com/rmsportal/pZjhxJupFbATMAH.jpg)
  + border: `Object` border of the chart
  + background: `Object` background of the chart

```js
var plotCfg = {
  margin: [10,20,20,30], // 边距设置，接受参数同 css 的 margin
  border: {
    stroke: 'red', // 边颜色
    lineWidth: 1, // 边框粗细
    fill: '#ff8800' // 设置整个容器的背景色
  }, // 边框设置 图形属性
  background: {
    stroke: 'red', // 边颜色
    lineWidth: 1, // 边框粗细
    fill: '#fff', // 背景色
    radius: 30 // 圆角设置
  } // 绘图区域背景设置
};
 
```

## data operation methods

### chart.source(data, [definitions])
With this method you can set the data source and column definitions for the chart

```js
chart.source(data, {
  genre: {
    alias: 'game genre'
  },
  sold: {
    min: 0,
    max: 100
  }
});
```

#### data

G2 data sources only support the most simple JSON:

```js
var data = [
  {genre: 'Sports', sold: 275},
  {genre: 'Strategy', sold: 115},
  {genre: 'Action', sold: 120},
  {genre: 'Shooter', sold: 350},
  {genre: 'Other', sold: 150},
];
```

#### definitions

The internal data in G2 is stored in the form of columns, similar to R's Frame, G2 will generally guess the type of data column, generate a different scale, So in most cases you do not need to set column definitions.

G2 Supported scale types:

1. linear: numeric field, said the data column is 0,1,2
2. cat: category field, such as 'Sports','Strategy'
3. time: a special type of number that represents a continuous time

There are a few less frequently used types of metrics: log, pow, timeCat, and detailed information on [scale detail](scale)

All the scales support the configuration items：

* type: make this column to the type of scale
* alias: alias of column
* formatter(value): Format each value of this column
* tickCount: Controls the number of ticks on the axis and the number of legend items on the legend
* range: Control the proportion of the axis of the canvas, the default range is [0-1], you can modify this attribute control axis at both ends of the blank area

`linear` scale has it own configuration items:

* min: the minimum value of the column
* max: the maximum value of the column
* tickInterval: calculate ticks on the axis and the number of legend items on the legend,it can not be used with tickCount
* nice: default 'true', change ticks to a human-friendly value, for example [3-97] to [0-100]

`cat` scale has it own configuration items:

* values: you can set the order of category items, the default order is the order in which the data appears.

`time` scale has the items 'min','max','tickInterval','nice' as `linear`

You can set all the column definitions in an object, or you can call the chart.col('colName',cfg) method

### chart.col('colName', cfg);

Sets the configuration information for a single column

```js
chart.col('sold',{min: 0, max: 100});
```

Unlike chart.source(), you can call chart.col() at any time

## geometry

### Chart.&lt;geom&gt;([adjusts])

```js
chart.line().position('x*y');

chart.interval().position('x*y').color('z');
chart.interval(['dodge','stack']).position('x*y').color('z').shape('u');
```
G2 supports the following types geometry

geometry | description
--- | ---
`point`,`pointDodge`,`pointJitter` | Used to draw various point graphs。
`path` |Path, unordered point connected by a line, commonly used with the path map of the drawing。
`line` |Line, point in accordance with the x-axis connected into a line, constitute a line graph。
`area`,`areaStack` | Area with the coordinate system constitutes a regional map, you can also specify the upper and lower range。
`interval` 'intervalDodge`,`intervalDodge` | Use the rectangle or arc, with the area to represent the relationship between the size of the graph, the general composition of bar charts, pie charts and other charts。
`polygon` | Polygons, can be used to build color chart, maps and other chart types。
`edge` | A link between two points, used to construct the edges in the tree diagram, and the lines in the flow diagram。
`schema`,`schemaDodge` | Custom graphics, used to build a box to be chart, candle charts and other charts。
`contour` | Used to draw **contour**。
`heatmap` | Used to draw **heatmap**。

#### adjusts

The position of the geometry overlaps in some cases,like this:

![overlap](https://zos.alipayobjects.com/basement/skylark/0ad680ae14791774987343584d17d3/attach/4080/900/image.png)

So we need to adjust the data so that the graphics do not overlap on the canvas. G2 supports the following data adjustments:

* `stack`: The data values of the same classification are added up. For example, the data in the same category in the x-axis direction are summed in the order of y-axis, and the data adjustment is not overlapped.
* `jitter`: The position of the data is slightly adjusted so that the mapped graphic positions no longer overlap.
* `dodge`: The same category of data grouped in a range of uniform distribution
* `symmetric`: So that the generated graphics center alignment

![point](https://zos.alipayobjects.com/basement/skylark/0ad680ae14791777075666209d17d9/attach/4080/900/image.png)
![interval](https://zos.alipayobjects.com/basement/skylark/0ad6383d14791777275124012d7559/attach/4080/900/image.png)

There are two ways to use adjust：

* Use the geometry: pointJitter,pointDodge,intervalDodge,intervalStack and so on 
  ```js
   chart.pointDodge().position('x')
   chart.intervalStack().position('x*y').color('z')
  ```
* Sets the parameters of the function
  ```js
   chart.point(['dodge']).position('x');
   chart.interval(['dodge','stack']).position('x*y').color('c').shape('d');
  ```

### chart.&lt;geom&gt;().&lt;chanel&gt;()

G2 is the core concept of visual coding, visual coding is the core of the data to the visual channel mapping, G2 supports the following visual channels are:

* position: Map the data to the x and y axes to differentiate the data
* color: The data is mapped to color, to represent the different categories of data, different size values
* shape: Map the data to a different shape
* size: Map the data to a different size
* opacity: Map the data to a different opacity.Use a different opacity to distinguish between different levels.

```js
chart.point().position('x*y').color('c');
chart.point().position('genre*sold').color('red');
```

#### position

The `position` is the only visual channel that can be used for both qualitative and quantitation coding. There are two separate visual channels in the vertical and horizontal directions on the two-dimensional plane. So the position property supports user input:

* postion('colName')
* positon('colName1*colName2')

![point1](https://zos.alipayobjects.com/rmsportal/EhJdGOdWSPXdXNp.png)
![point2](https://zos.alipayobjects.com/rmsportal/OOCyVlrQbBXoxWp.png)

#### color

The color can be divided into three visual channels: brightness, saturation and hue, in which the first two can be regarded as quantitative and ordered visual channels, and the tones are qualitative visual channels. And we do not distinguish between these three visual channels in G2, so we think that color is both a sort of quantitative visual channel. So the color method has more shortcuts:

* **color ( 'colName')**, which uses the default callback function to read the colors in a built-in array for color mapping
* **color ( 'colName', colors)**, which specifies the color type of the map, usually mapped to categorical data
* **color ( 'colName', 'color1-color2-colorn')**, specifies the gradient of the color in which the quantized (continuous) data is mapped to this gradient path
* **color('colName', callback)**, use the callback function to determine the color
* **color ( 'red')**, directly specify constants without data mapping

```js
chart.intervalStack().position('cut*price').color('clarity')
chart.polygon().position(Stat.map.region('State', mapData)).color('Population','#e5f5e0-#31a354');
```
![color1](https://zos.alipayobjects.com/rmsportal/HByTteoZSWpfgtY.png)
![color2](https://zos.alipayobjects.com/rmsportal/XbhNUSQBaTyACCj.png)

#### shape

`shape` support the following several ways：

* **shape('colName')**, which uses the default callback function to read the shapes in a built-in array for shape mapping
* **shape('colName',shapes)**, which specifies the shape type of the map, usually mapped to categorical data
* **shape('colName', callback)**, use the callback function to determine the shape
* **shape('circle')** directly specify constants without data mapping

Different geometry has different shapes：

geom 类型 | shape 类型 | 解释
-------|---------|----
point| 'circle','square','bowtie','diamond','hexagon','triangle','triangle-down',<br>'hollowCircle','hollowSquare','hollowBowtie','hollowDiamond',<br>'hollowHexagon','hollowTriangle','hollowTriangle-down',<br>'cross','tick','plus','hyphen','line'| The shapes are divided into hollow and solid
line| 'line','smooth','dot','dash','dotSmooth','spline'| Many types of lines
area| 'area','smooth','line','dotLine','smoothLine','dotSmoothLine'| [area] and [smooth] are filled with the contents of the regional map, the other chart is hollow line graph
interval| 'rect','hollowRect','line','tick','stroke'| [HollowRect] is a hollow rectangle, [line] and [tick] are line segments, stroke: rectangle with borders
polygon|'polygon','hollow','stroke'| polygon, hollow polygon and stroke: Polygon with border
schema| 'box','candle'| At present, only support box diagram, K-line graph

#### size

`size` support the following several ways：

* **size('colName')**, map column data to size, usually mapped to continuous data
* **size('colName', 'max','min')**, specify the maximum and minimum values to calculate the size of the geometry
* **size('colName',callback)**, use the callback function to determine the size
* **size(10)**, directly specify constants without data mapping

```js
chart.point().position('x*y').size('z');
chart.point().position('x*y').size('z', function(value){
  return value / 100;
});
chart.point().position('x*y').size(20);
```

### chart.coord(type,cfg)

```
chart.coord();
chart.coord('rect');
chart.coord('polar');
chart.coord('polar',{
  startAngle: 0,
  endAngle: Math.PI
});
```
Chart.coord () is used to set different coordinate systems, in different coordinate systems in the form of geometry is not the same,The following is a histogram in different coordinate system performance：

![coord1](https://zos.alipayobjects.com/basement/skylark/0ad680ae14790905900681748d17d9/attach/4080/900/image.png)

G2 supports the following types of coordinate systems：

Coord type | Description |
---- | ----
  `rect` | Cartesian coordinate system, currently only supports two-dimensional, from x, y two mutually perpendicular axis composition.
  `polar`| Polar coordinate system, consisting of two dimensions, angle and radius.
  `plus` | A polar coordinate system in which there is a hollow, radius is not a coordinate system constructed from the center of the circle.
  `theta` | A special polar coordinate system, fixed in radius, maps data only to angles and is commonly used to implement pie charts.
  `map` | Geographic coordinate system that supports different types of geographic projections.
  `helix` | coordinate system based on Archimedes.

![coord](https://zos.alipayobjects.com/rmsportal/unscoqOzXxNseZjduvkQ.png)

Cartesian coordinate system is the default coordinate，without the need to set additional configuration information.However, several other coordinate systems have their own configuration items。

**polar**

`polar`,`plus`,`theta` coordinate system has following several configuration items:

* **startAngle** ,the starting angle, -Math.PI/2 by default
* **endAngle** ,the end angle, 3 * Math.PI / 2 by default
* **radius** ， the radius of the coordinate system，in the range [0-1].
* **inner**, the inner radius of the coordinate system,

```js
chart.coord('polar | plus | theta', {
  radius: 0.5, // Sets the radius, a decimal number from 0 to 1
  inner: 0.3 // The radius of the internal polar coordinate system, the fraction of [0 - 1], for the plus coordinate system, the default is 0.5
});
```

**map**

For the map type of coordinate system, the situation is rather special, for different projection support different configuration parameters. At this time, you can copy the code below to use:

```js
// Applies to maps in China
chart.coord('map', {
 projection: 'albers', // Specifies the projection method
 basic: [110, 0, 25, 47], // Specify the basic parameters of the projection method, [λ0, φ0, φ1, φ2] denote the central longitude, the coordinate origin latitude, the first standard latitude, and the second standard latitude, respectively
 max: [16.573, -13.613], // Specifies the maximum coordinate point after projection
 min: [-27.187, -49.739] // Specifies the minmum coordinate point after projection
});
// 适用于世界地图
chart.coord('map', {
 projection: 'albers', // Specifies the projection method
 basic: [0, 0, 0, 60], // Specify the basic parameters of the projection method, [λ0, φ0, φ1, φ2] denote the central 
 max: [161.89, 120.635], // Specifies the maximum coordinate point after projection
 min: [-144.485, -27.666] // Specifies the minmum coordinate point after projection
});
// 适用于世界地图
chart.coord('map', {
 projection: 'mercator',
 max: [180, 165.65], // Specifies the maximum coordinate point after projection
 min: [-180, -67.21] // Specifies the minmum coordinate point after projection
});
```

**helix**

`helix` coordinate system can set 'startAngle' or 'endAngle'

```js
chart.coord('helix', {
 startAngle:  Math.PI, // The starting point of the spiral
 endAngle: 7 * Math.PI // The end point of the spiral
});
```

Coordinate systems support the transformation operation：

* **rotate (angle)**: coordinate system rotation, angle for the rotation angle, is a degree value.
* **scale (sx, sy)**: coordinate system zoom, sx represents the x direction scaling, sy represents the y direction scaling.
* **reflect ()**: coordinate system transpose, the x or y of the start, end value upside down
* **transpose ()**: Transpose the x and y axes of the coordinate system.

```js
chart.coord().rotate(70).scale(1.5, 1.5).reflect('xy').transpose();
````
### statistical functions

G2 as a visualization tool for data analysis, provides a series of statistical functions, and integrated in the grammar. The statistical functions of G2 have the following functions:
* Consolidate a data set into one piece of data or split into multiple records, such as the maximum, minimum, and interval values for a column of a data collection;
* Common statistical operations on the data collection: mean, median, mode, variance and other common operations;
* Support statistical methods nested, that can perform continuous statistical analysis operations.

```js
chart.interval().position(Stat.summary.sum('cut*price'));
```

According to the different ways of data processing, G2 provides the following statistical functions:

* `summary`: summarizes the statistics, calculates the maximum, minimum, average, etc. of the data set;
* `bin`: The bin methods partition a space, the data is divided into a region, and then nested summary statistics outside;
* `smooth`: linear regression, non-linear regression and a variety of smooth interpolation algorithm;
* `density`: the probability density of the sample;
* `region`: calculation of numerical range, error interval;
* `map`:  according to geographical names to obtain latitude and longitude information;
* `treemap`: Used for drawing calculation of treemap.
* `link`: Calculate the two endpoints of the edge

#### summary

method|description|Examples
----- | ----- | ---
summary.min ('x*y') | Calculate the minimum value of column y, grouped by x | [example](https://antvis.github.io/G2-demo/examples/stat/min.html)
summary.max ('x*y') | Calculate the maximum value of column y, grouped by x | [example](https://antvis.github.io/G2-demo/examples/stat/max.html)
summary.sum ('x*y') | Calculate the sum of columns y, grouped by x | [example](https://antvis.github.io/G2-demo/examples/stat/sum.html)
summary.range ('x*y') | Calculate the difference between the maximum and minimum values ​​of column y, grouped by x |[example](https://antvis.github.io/G2-demo/examples/ Stat / range.html)
summary.mean ('x*y') | Calculate the average of columns y, grouped by x | [example](https://antvis.github.io/G2-demo/examples/stat/mean.html)
summary.median ('x*y') | Calculate the median of columns y, grouped by x | [example](https://antvis.github.io/G2-demo/examples/stat/median.html)
summary.mode ('x*y') | Calculate the number of columns y, grouped by x | [example](https://antvis.github.io/G2-demo/examples/stat/mode.html)
summary.sd ('x*y') | Calculate the standard deviation of columns y, grouped by x | [example](https://antvis.github.io/G2-demo/examples/stat/sd.html)
summary.count ( 'x') | Calculate the number of individual groups after grouping by x | [example](https://antvis.github.io/G2-demo/examples/stat/count.html)
summary.proportion ( 'x') | Calculate the ratio of the total number of groups by x | [example](https://antvis.github.io/G2-demo/examples/stat/proportion.html )
summary.percent ('x*y') | Calculate the proportion of sum (y) for all data for each y |[example](https://antvis.github.io/G2-demo/examples/stat/percent.html)
summary.cumulative ('x*y') | Calculate Cumulative Value | [example](https://antvis.github.io/G2-demo/examples/stat/accumulate.html)

**note:**

* `summary. <Method>` can accept multiple columns as arguments, such as `summary.max ( 'x')` or `summary.max ('x*y')`, with the last argument The following example (diamond data) indicates that the grouping is done by 'cut' and then the maximum 'price' for each group is calculated.

```js
  chart.point().position(Stat.summary.max('cut*price'));
```

**summary 统计函数生成的新字段**

It should be noted that the following statistical functions in the statistical process will generate a new field:
+ `summary.count ('x')` The statistics are grouped by 'x' to compute the number of each packet, resulting in a new field <code>.. count</code>
+ `summary.percent ('x')` The statistics are grouped by 'x' to compute the sum of the sum of the x fields of each group and the sum of all the fields x and y to produce a new field <code> .. percent </code>
+ `summary.proportion ('x')` Statistics compute the number of x fields per packet divided by 'x', to create a new field <code> .. proportion </code>

#### bin

binWidth: used to specify how to divide the data, the default is 0.03, the x-axis, y-axis is divided into 1 / 0.03 about 33 slices, each fragment as a group.

method|description|Examples
----- | ----- | ---
bin.dot('x*y', binWidth)| The x, y in accordance with a certain proportion of the division of multiple regions, the default 0.03, will fall into the region of the points x, y into a unified value|[example](https://antvis.github.io/G2-demo/examples/stat/bin-dot.html)
bin.rect('x*y', binWidth)| The x, y in accordance with a certain proportion of the division of multiple regions, the default 0.03, will fall into the region of the points x, y into a unified value, you can get through the statistical function of a rectangular range|[example](https://antvis.github.io/G2-demo/examples/stat/bin-rect.html)
bin.hex('x*y', binWidth)| The x, y in accordance with a certain proportion of the division of multiple regions, the default 0.03, will fall into the region of the points x, y into a unified value, you can get through the statistical function of a hexagonal range|[example](https://antvis.github.io/G2-demo/examples/stat/bin-hex.html)
bin.quantile.letter('x*y',binWidth) | The quartile value of y is calculated and is generally used to form the box whisker graph|[示例](https://antvis.github.io/G2-demo/examples/stat/bin-quan.html)


#### smooth

method|description|Examples
-----|-----|---
smooth.linear('x*y')| Linear regression, to generate a linear regression line| [example](https://antvis.github.io/G2-demo/examples/stat/smooth.html)
smooth.quadratic('x*y') | A second-order regression curve is generated|[example](https://antvis.github.io/G2-demo/examples/stat/smooth-two.html)
smooth.cubic('x*y') | Generate a third-order regression curve|[example](https://antvis.github.io/G2-demo/examples/stat/smooth-cubic.html)
smooth.log('x*y')| Log Regression Curve | --
smooth.exp('x*y') | Power regression curve|[example](https://antvis.github.io/G2-demo/examples/stat/smooth-exp.html)
smooth.loess.&lt;**kernelType**&gt;('x*y'[, bandWidth]) | Leoss regression curve | [example](https://antvis.github.io/G2-demo/examples/stat/smooth-loess.html)
smooth.loess.&lt;**kernelType**&gt;('x*y*z'[, bandWidth]) | Leoss regression curve | [example](https://antvis.github.io/G2-demo/examples/stat/loess.html)

**kernelType**：regression Curve function type, optional：uniform、triangular、epanechnikov、quartic、triweight、tricube、gaussian、cosine；

**bandwidth**：Represents the percentage of the total bandwidth of the kernel function, which is optional and is the default0.01。

* Stat.smooth.loess.uniform('x*y'[, bandWidth]) The regression curve of the discrete data is estimated based on the kernel function `uniform`；
* Stat.smooth.loess.triangular('x*y'[, bandWidth]) The regression curve of the discrete data is estimated based on the kernel function `triangular`
* Stat.smooth.loess.epanechnikov('x*y'[, bandWidth])  The regression curve of the discrete data is estimated based on the kernel function `epanechnikov`；
* Stat.smooth.loess.quartic('x*y'[, bandWidth])The regression curve of the discrete data is estimated based on the kernel function `quartic`；
* Stat.smooth.loess.triweight('x*y'[, bandWidth]) The regression curve of the discrete data is estimated based on the kernel function `triweight`；
* Stat.smooth.loess.tricube('x*y'[, bandWidth]) The regression curve of the discrete data is estimated based on the kernel function `tricube`；
* Stat.smooth.loess.gaussian('x*y'[, bandWidth]) The regression curve of the discrete data is estimated based on the kernel function `gaussian`；
* Stat.smooth.loess.cosine('x*y'[, bandWidth]) The regression curve of the discrete data is estimated based on the kernel function `cosine`；


#### density

method|description|Examples
-----|-----|---
density.kernel.&lt;**kernelType**&gt;('x'[, bandwidth])| Nuclear density estimation probability density curve|[example](https://antvis.github.io/G2-demo/examples/stat/density-kernel.html)
density.kernel.&lt;**kernelType**&gt;('x*y'[, bandwidth])| Nuclear density estimation probability density curve|[example](https://antvis.github.io/G2-demo/examples/stat/density.html)
density.normal('x', 0.01) | Normal distribution estimation probability density |[example](https://antvis.github.io/G2-demo/examples/stat/density-normal.html)

**kernelType**：type of kernel function, optional：uniform、triangular、epanechnikov、quartic、triweight、tricube、gaussian、cosine；

**bandwidth**：represents the percentage of the total bandwidth of the kernel function, which is optional and is the default0.01。

* Stat.density.uniform ( 'x' [, bandWidth]) Estimates the probability density function of the data based on the kernel function uniform;
* Stat.density.triangular ( 'x' [, bandWidth]) Calculates the probability density function of the data according to the kernel function triangular;
* Stat.density.epanechnikov ( 'x' [, bandWidth]) According to the kernel function epanechnikov estimate the probability density function of the data;
* Stat.density.quartic ( 'x' [, bandWidth]) Calculates the probability density function of the data according to the kernel function quartic;
* Stat.density.triweight ( 'x' [, bandWidth]) Evaluates the probability density function of the data from the kernel function triweight;
* Stat.density.tricube ( 'x' [, bandWidth]) Estimates the probability density function of the data from the kernel function tricube;
* Stat.density.gaussian ( 'x' [, bandWidth]) Estimates the probability density function of the data according to the kernel function gaussian;
* Stat.density.cosine ( 'x' [, bandWidth]) Estimates the probability density function of the data from the kernel function cosine.

#### region

method|description|Examples
-----|-----|---
region.spread.range('x*y')| Calculate the maximum and minimum values of column y to form an array that is grouped by x| [example](https://antvis.github.io/G2-demo/examples/stat/spread-range.html)
region.spread.sd('x*y')| Calculate the upper and lower bounds of the standard deviation of column y to form an array that is grouped by x| [example](https://antvis.github.io/G2-demo/examples/stat/spread-sd.html)

#### map

method|description|Examples
-----|-----|---
map.region('name') | Calculates the coordinate area of the graph for the corresponding name: `name` The place name, returned to the format: [[longitude1,longitude2,...], [latitude1, latitude2, ...]]. | [example](https://g2.alipay.com/demo/10-map/world-map.html)
map.center('name') | Returns the coordinates of the center of the corresponding name area：`name` The place name, returned to the format: [[longitude1,longitude2,...], [latitude1, latitude2, ...]].| [示例](https://g2.alipay.com/demo/10-map/map-with-bubble.html)
map.location('x*y') | According to the incoming x y geographic coordinates point to point to the corresponding location: `x` for longitude,` y` for latitude| [example](https://g2.alipay.com/demo/10-map/usa-map.html)

Map the corresponding statistical functions will automatically generate two latitude and longitude fields:

* ..long longitude
* ..lant latitude

#### treemap

method|description|Examples
-----|-----|---
treemap('children*value')| Used to generate simple treemap | [example](https://g2.alipay.com/demo/09-treemap/mobile.html) 
treemap.squarify('children*value')| Divided into proportionally appropriate rectangles | 
treemap.sliceDice('children*value')| Is the alternation of vertical and horizontal division, for polar coordinates | [example](https://g2.alipay.com/demo/09-treemap/polar-slice-dice.html)

Treemap statistical functions, are passed in `children` field and `value` field to calculate the scope of treemap, it will automatically generate two fields:

* ..x, x coordinate of the direction of the axis, is a two-dimensional array, said the starting point and the end of the x coordinate
* .. y, the coordinate position in the y-axis direction, is a two-dimensional array representing the y-coordinate of the start and end points

#### link

The edge of the node in the diagram only has the endpoint's id information, but does not know the specific location of the node. This statistical function is based on the location of nodes to calculate the location of edge points.

```js
var nodes = [// 节点信息：类别、ID，位置 x,y
	{id: '0',name: '',type: 'start',x: 50,y: 10},
	{id: '1',name: '步骤一',type: 'action',x: 50,y: 20},
	{id: '2',name: '步骤二',type: 'action',x: 50,y: 30},
	{id: '3',name: '条件',type: 'condition',x: 50,y: 40},
	{id: '4.1',name: '分步骤一',type: 'action',x: 40,y: 50},
	{id: '4.2',name: '分步骤二',type: 'action',x: 60,y: 50},
	{id: '5',name: '汇总',type: 'action',x: 50,y: 60},
	{id: '6',name: '',type: 'end',x: 50,y: 70}
];
var edges = [
	{source: '0', target: '1'},
	{source: '1', target: '2'},
	{source: '2', target: '3'},
	{source: '3', target: '4.1'},
	{source: '3', target: '4.2'},
	{source: '4.1', target: '5'},
	{source: '4.2', target: '5'},
	{source: '5', target: '6'}
];

edgeView.edge()
	.position(Stat.link('source*target',nodes))
	.color('#ccc');
```

As the node and the edge of the data source is different, so in practical applications, G2 will be the two as a different view to display, View the details of the `view`.

method|description|Examples
-----|-----|---
link('source*target',nodes)| Generates a link to the specified nodes| [example](https://g2.alipay.com/demo/13-link/tree.html)
link.weight('source*target*value',nodes)| Generates a weighted link with the specified node| 
link.weight('source*target*sourceValue*toValue',nodes)| Generates a weighted link with the specified node,width source node's value and target node's value| 
