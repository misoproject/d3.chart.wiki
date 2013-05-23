## Chart: Overview

One can define custon *d3.chart*s that can then also be extended and mixed into other charts. 
A definition of such a chart can then be instantiated multiple times.

For example, creating a basic chart definition like so:

```javascript
d3.chart("RoundBarChart", {
  initialize: function() {

  }  
});
```

Read more about [defining charts here](chart-create).

### Instantiation

Creating a constructor like we did above allows us to then instantiate it. 
A *d3.chart* is a chart that can be instantiated on a d3 selection.

```
var chart = d3.select("#vis")
  .append("svg")
  .chart("RoundBarChart");
```

A chart instance can be drawn to fit some data:

```javascript
chart.draw([1,3,4,5,10,12]);
```

even multiple times:

```javascript
chart.draw([13,24,35,5,63]);
```

Read more about [instantiating a chart](chart-use) and [drawing a chart](chart-data).

### Extension

Charts can be extended to create new charts that are built on top of what the original chart
provides, like so:

```javascript
d3.chart("RoundBarChart").extend("SquareBarChart", {
  initialize: function() {

  }  
});
```

Read more about [extending charts](wiki/chart-extend) and [mixining in charts](wiki/chart-mixin).

### Layers

A layer in d3.chart is simply a concept that encapsulates a single chain of:

* binding data to elements
* inserting new elements
* handling lifecycle events and their callbacks

For example, in a scatterplot, the markers would be considered a layer.

Read more about [layers](layers-overview).

