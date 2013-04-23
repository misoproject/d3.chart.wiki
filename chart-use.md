## Chart: Use

To use a chart that's already been defined, you can use the `chart` function which is available on any d3 selection once you include d3.chart in your code.

For example: 

```javascript
d3.chart("ChartType", {
  initialize: function() {
    this.xScale = d3.scale.linear();
  },
  width: function(newWidth) {
    if (arguments.length === 0) {
      return this.w;
    }
    this.w = newWidth;
    this.xScale.range([0, this.w]);
    return this;
  }  
});

var myChart = d3.select("#container")
  .append("svg")
  .chart("ChartType")
  .width(110);
```

Note that you cannot create a chart on enter selection or on a transition selection.

### Drawing with data

Once your chart is initialized, it doesn't actually render until you pass data into it. To do that, you call the `draw` method on the chart instance and pass the corresponding data. For example, given the chart above:

```javascript
var data = [1,3,24,45];
myChart.draw(data);
```

Note that the data will be passed to all your layers' `dataBind` methods.