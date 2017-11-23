## Adding New Charts

Adding a chart requires only a few simple steps:

1. create a new script to load g2 file
2. Create a chart container
3. draw the chart

### create a new script

```js
<script src="g2.js"></script>
```

or use cdn file

```js
<script src="https://gw.alipayobjects.com/as/g/datavis/assets/1.0.5/g2/3.0.0/g2.min.js"></script>
```

### Create a chart container

add the chart container width id

```html
<div id="c1"></div>
```

### new chart

The following steps are required to draw the chart：

1. Create a chart and set configuration items
2. set the source and column definitions
3. Declare the syntax of the chart
4. render chart

```js
<script>
var data = [
  {genre: 'Sports', sold: 275},
  {genre: 'Strategy', sold: 115},
  {genre: 'Action', sold: 120},
  {genre: 'Shooter', sold: 350},
  {genre: 'Other', sold: 150},
]; // G2 The data source format requirements, just JSON array, each element of the array is a standard JSON object

// Step 1: create chart
var chart = new G2.Chart({
  container: 'container', // container ID
  width : 800, // width of chart
  height : 400 // height of chart
});
// Step 2: set data and column definitions
chart.source(data, {
  genre: {
    alias: 'game type' // 列定义，定义该属性显示的别名
  },
  sold: {
    min: 0
  }
});
// Step 3：Declare the syntax of the chart
chart.interval().position('genre*sold').color('genre')
// Step 4: render
chart.render();
</script>
```

## more

When creating a chart, you may need to configure the style of the axis, the style of the legend, and adjust the contents of the tooltip. You can see the following sections[API](https://antv.alipay.com/zh-cn/g2/3.x/api/index.html)
