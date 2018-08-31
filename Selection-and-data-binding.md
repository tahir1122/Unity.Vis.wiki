I've created two new classes as a prototype for selection and data binding:

[Selection.cs](https://github.com/tahir1122/Unity.Vis/blob/master/Selection.cs)

[Unity3D.cs](https://github.com/tahir1122/Unity.Vis/blob/master/Unity3D.cs)

Selection.cs holds most of the new code, D3Unity3D.cs is just a script to attach to any GameObject to make it compatible with the Selection code. (In otherwords, give it a data variable...)

Selection.cs is meant to be used from the parent object of a visualization. In the example project, I created a BarGraph GameObject to hold this script. The [BarGraph.cs](https://github.com/tahir1122/Unity.Vis/blob/master/BarGraph.cs) script then just calls two functions, SelectAll to select all the children (bars) and BindData.

There is also a simple script for each of the bars, [Bar.cs](https://github.com/tahir1122/Unity.Vis/blob/master/Bar.cs), which just holds some simple animation code to animate the scaling when data changes.

![Bar Graph Selection Example.png](https://github.com/tahir1122/Unity.Vis/blob/master/Bar%20Graph%20Selection%20Example.png)