
The syntax elements of G2 include the following sections:

* Create the chart's syntax
* Set the data source, modify the data source and column definitions
* Set the geometric element mapping
* Change the coordinate system information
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

### chart.source(data, definitions)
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

## geometric

### Chart.<Geom>()

