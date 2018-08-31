I've created two new classes as a prototype for selection and data binding:

[Selection.cs](https://bitbucket.org/luad/Unity.Vis/src/93942782d13477d575a4ab1cee586a253bd42e35/Sandbox_Projects/Selection_Testing/Assets/Selection.cs?at=tim-sandbox(volitile!)&fileviewer=file-view-default)

[D3Unity3D.cs](https://bitbucket.org/luad/Unity.Vis/src/93942782d13477d575a4ab1cee586a253bd42e35/Sandbox_Projects/Selection_Testing/Assets/D3Unity3D.cs?at=tim-sandbox(volitile!)&fileviewer=file-view-default)

Selection.cs holds most of the new code, D3Unity3D.cs is just a script to attach to any GameObject to make it compatible with the Selection code. (In otherwords, give it a data variable...)

Selection.cs is meant to be used from the parent object of a visualization. In the example project, I created a BarGraph GameObject to hold this script. The [BarGraph.cs](https://bitbucket.org/luad/Unity.Vis/src/93942782d13477d575a4ab1cee586a253bd42e35/Sandbox_Projects/Selection_Testing/Assets/BarGraph.cs?at=tim-sandbox(volitile!)&fileviewer=file-view-default) script then just calls two functions, SelectAll to select all the children (bars) and BindData.

There is also a simple script for each of the bars, [Bar.cs](https://bitbucket.org/luad/Unity.Vis/src/93942782d13477d575a4ab1cee586a253bd42e35/Sandbox_Projects/Selection_Testing/Assets/Bar.cs?at=tim-sandbox(volitile!)&fileviewer=file-view-default), which just holds some simple animation code to animate the scaling when data changes.

![Bar Graph Selection Example.png](https://bitbucket.org/repo/gknL6b9/images/805763207-Bar%20Graph%20Selection%20Example.png)