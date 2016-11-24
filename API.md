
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

The internal data in G2 is stored in the form of columns, similar to R's Frame, G2 will generally guess the type of data column, generate a different scale。

G2 Supported scale types:

1. linear: Numeric field, said the data column is 0,1,2
2. cat: Category field, such as 'Sports','Strategy'
3. time: A special type of number that represents a continuous time

There are a few less frequently used types of metrics: log, pow, timeCat, and detailed information on [scale detail](scale)

