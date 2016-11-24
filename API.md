## API

The syntax elements of G2 include the following sections:

* Create the chart's syntax
* Set the data source, modify the data source and column definitions
* Set the geometric element mapping
* Change the coordinate system information
* Set the guide elements to include axes, legends, tooltips and other guides

### create chart

When you create a chart, you only need to set the chart's container, width, height, and background information

#### new Chart(cfg)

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

```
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


