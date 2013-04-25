## Lifecycle Events

The term 'lifecycle events' is used to describe what are otherwise known as joins in d3. Specifically, when new data is added to your visualization, existing data is updated or data is removed, those are lifecycle events.

This concept is somewhat confusing, so we're going to work through an example together. 

Consider the code below. It renders a set of circles along the x axis like so:

![circles](images/lifecycle_1.jpg)

```javascript
var chart = d3.select("#vis").append("svg");
var circles = chart.selectAll("circle");

function draw(data, color) {
  circles = chart.selectAll("circle")
    .data(data, function(d) { return d; });
  
  // UPDATE
  circles.style("fill", color)
    .attr("r", 5);

  // ENTER
  circles.enter()
    .insert("circle")
    .attr("r", 3)
    .style("fill", "green");

  // MERGE
  circles
    .attr("cy", 10)
    .attr("cx", function(d) { 
      return d*10;
    });

  // EXIT
  circles.exit()
    .style("fill", "grey")
    .attr("r", 2);
}

draw([2,4,7,8,9,12,14,15,18], "blue");
```

Several things are happening as part of that code:

1. When the `draw` function is called, existing elements will be painted the color we pass the draw method (in our example, ![circles](images/blue.jpg).)

2. Then new elements will be created as circles, with their radius set to 3 and their fill set to <span style="color:green;"><b>green</b></span>.

3. The updated elements AND the new elements get positioned at 10 on the `y` axis and at their value * 10 on the `x` axis.

4. Elements that are no longer in the data are colored <span style="color:grey;"><b>grey</b></span> and their radius is made small.

When we call the above draw method the second time with a different data array like so:

```javascript
draw([1,2,4,5,6,7,8,9,20,21], "blue");
```

The result clearly shows the above 4 steps:

![circles](images/lifecycle_2.jpg)

Let's step through what is happening in that first and second call:

<table>
  <THEAD>
    <tr>
      <td>
        Code Executed
      </td>
      <td>
        State of Data Elements
      </td>
    </tr>
  </THEAD>
  <tr>
    <td>
      ```javascript
      var chart = d3.select("#vis").append("svg");
      var circles = chart.selectAll("circle");

      function draw(data, color) {
        // internal definition of draw removed for brevity.
      }
      ```
    </td>
    <td>
      <table><td>2</td><td>4</td><td>7</td><td>8</td><td>9</td><td>12</td><td>14</td><td>15</td><td>18</td></table>
    </td>
  </tr>

  <tr>
    <td>
      ```javascript
      draw([2,4,7,8,9,12,14,15,18], "blue");
      ```
    </td>
    <td>
       <table><td><span style="color:green;">2</span></td><td><span style="color:green;">4</span></td><td><span style="color:green;">7</span></td><td><span style="color:green;">8</span></td><td><span style="color:green;">9</span></td><td><span style="color:green;">12</span></td><td><span style="color:green;">14</span></td><td><span style="color:green;">15</span></td><td><span style="color:green;">18</span></td></table>
    </td>
  </tr>
</table>
