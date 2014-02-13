## Motivation

Imagine you've created a BarChart that is highly reusable. You've used it for one project and are now ready to incorporate it into a new section of your application. In your first use of the chart, your data was shaped like so:

```javascript
var data = [
    { value : 12, name : "Airplane" },
    { value : 414, name : "Car" },
];
```

But in this new application, the data looks more like this:

```javascript
var data = [
    { amount : 52.3, name : "Air" },
    { amount : 112, name : "Water" },
];
```

If your BarChart expected each datum to have a `value` property, then you would have to transform your data the second time to rename your `amount` property, which is wasteful.

One of the key features added in d3.chart version 0.2 is the ability to define which data attributes will be expected by the chart, and then allow consumers of that chart to specify how their data maps to those attributes. This requires that:

1. Chart Constructor writers specify which data attributes need to be defined
2. Chart Instantiators specify how exactly those data attributes should map to their own data.

### Data Requirements

Note that this is only required for charts that **do not**  deal with primitive calues (like arrays of numbers or strings.) This is applicable when dealing with arrays of objects, for example:

```javascript
var data = [
    { value : 12, name : "Airplane" },
    { value : 414, name : "Car" },
];
```

## Chart Constructors - defining data attributes

When creating a chart constructor that requires complex data, a chart author can specify exactly which data will be available on each datum like so:

```javascript
/**
* This sample "chart" renders a simple <ul> element
* containing "<li>" children that are created for each data
* item.
*/
d3.chart("NumberList", {

  // these are the attributes required by our layers:
  dataAttrs: ['value', 'id'],

  initialize: function() {
    
    // create a new layer for our list
    this.layer("items", this.base.append("ul"), {
      dataBind: function(data) {
     
        return this.selectAll("li")
          .data(data, function(d) {
            
            // use the id to identify each item. Note that we are
            // using the name that was specificed in `dataAttrs`
            // and NOT the name that could be passed through.
            return d.id;
          });
      },
      insert: function() {
        return this.insert("li")
          .classed("item", true);
      },
      events: {
        enter: function() {
          this.attr("id", function(d) {
            return d.id;
          }).text(function(d) {

            // use the item value propery as the content
            // of the li.
            return d.value;
          });
        }
      }
    });
  }
});
```

Note that the chart author can now use the following two properties on each datum:

1. `id`
2. `value`

The chart author **cannot** use ANY other properties that may live on that datum, even if they were originally there. The only exposed attributes are those defined in `dataAttrs`. Also note that the chart author references those properties directly on each datum like so: `d.value`. Those properties will be defined on the data elements.

## Chart instances - defining mappings

As a consumer of a chart that defined data attributes, the user now must specify how their data maps to these attributes. This is especially useful when needing to create new properties that don't exist (that may be somehow computed from each row) or simply renaming properties that are defined but with a different name. For example, given the following data:

```javascript
var data = [
  { "_id": "awnf3355", name: "Batman" },
  { "_id": "fas4325", name: "Catwoman" },
  { "_id": "ew6j25e", name: "Superman" }
];
```

We could now initialize the chart we defined above like so:

```javascript
var list = d3.select("#vis")
  .chart("NumberList", {
    dataMapping: {

      // map our datum's name attribute to the expected name
      // which is 'value'.
      value: function() {
        return this.name;
      },

      // map our datum's _id attribute to the expected name
      // which is 'id'.
      id: function() {
        return this._id;
      }
    }
  });

list.draw(data);
```

Note the addition of a second argument to our `chart` call that contained an object with the property `dataMapping`. The `dataMapping` object should be a plain javascript object whose properties match the values of the defined `dataAttrs` in the constructor. In our example we had `id` and `value` defined in our `NumberList` so we pass an object that has those two properties in it.

### When should data mappings be defined?

If your data already contains attributes that are named the same as the `dataAttrs` specification on the chart, you do **not** need to define an additional data mapping for them.

For example, if our data looked like so:

```javascript
var data = [
  { "_id": "awnf3355", value: "Batman" },
  { "_id": "fas4325", value: "Catwoman" },
  { "_id": "ew6j25e", value: "Superman" }
];
```

We would only need to specify a mapping for the `id` attribute, since our `value` attribute already exists in each datum.

```javascript
var list = d3.select("#vis")
  .chart("NumberList", {
    dataMapping: {

      // map our datum's _id attribute to the expected name
      // which is 'id'.
      id: function() {
        return this._id;
      }
    }
  });
```

## Supporting Older Charts

If you have older charts that do not define a `dataAttrs` property, in order to migrate to v0.2, you should add it to your constructor. Simply list all the properties you otherwise access on data elements in an array.

If you are consuming a chart that was not upgraded but wish to use the new version of d3.chart, then you will need to set `dataMapping` to `false` during your instantiation. Otherwise, even if your data maps exactly to the property names expected by the chart, without data mapping each datum will have **no** exposed attributes.

You can disable data mapping like so:

```javascript
var list = d3.select("#vis")
  .chart("NumberList", {
    dataMapping: false
  });
```
## Extending charts with dataAttrs

When extending a chart that has `dataAttrs` already defined, the new `dataAttrs` array will be ammended to include the new `dataAttrs` specified while maintaining the old ones. This is not default behavior for any prototype properties and only works with the `dataAttrs` property.