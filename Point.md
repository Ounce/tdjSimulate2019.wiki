# Point

默认的Point是System.Drawing命名空间内的，这个Point的X, Y都是int类型的。

在头部添加**“using Point = System.Windows.Point"**，则使用代码内的Point默认为System.Windows.Point。这个Point的X, Y都是double类型的。

Polyline.Points中的Point的X,Y是double类型的。