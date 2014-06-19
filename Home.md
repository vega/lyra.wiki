![The Lyra Visualization Design Environment](http://idl.cs.washington.edu/static/images/projects/lyra/playfair-new.png)

Lyra is an interactive environment that enables custom visualization design without writing any code. Graphical “marks” can be bound to data fields using property drop zones; dynamically positioned using connectors; and directly moved, rotated, and resized using handles. Lyra also provides a data pipeline interface for iterative visual specification of data transformations and layout algorithms. Lyra is more expressive than interactive systems like Tableau, allowing designers to create custom visualizations comparable to hand-coded visualizations built with D3 or Processing. These visualizations can then be easily published and reused on the Web.

### Documentation

* [[Data Pipelines|Data-Pipelines]]
  * [Importing Data](Data-Pipelines#import-a-raw-dataset)
  * [Data Transformations](Data-Transformations#data-transformations)
    * [Filter](Data-Transformations#filter)
    * [Sort](Data-Transformations#sort)
    * [Formula](Data-Transformations#formula)
    * [Group By](Data-Transformations#group-by)
    * [Statistics](Data-Transformations#statistics)
  * [Scales](Scales#scales)
    * [Types](Scales#type)
    * [Domain](Scales#domain)
    * [Range](Scales#range)

### Tutorials

* [Let's Make a Bar Chart](http://vallandingham.me/make_a_barchart_with_lyra.html) by Jim Vallandingham
* The New York Times' [Driving Shifts into Reverse](Tutorial-Gas-Driving) by Kevin Liang

### Feedback?

Lyra is currently **alpha** software, so beware of bugs! If you experience a bug, please file a [bug report](../issues/new). We would also love to hear how to improve Lyra, and see how it is used. [Send us](../issues/new) any feedback, including links or screenshots of visualizations built with Lyra!