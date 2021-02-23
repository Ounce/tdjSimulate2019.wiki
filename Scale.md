# Scale静态类

将Scale改为静态类，在Profile命名空间下定义。在此命名空间下的各类都可以使用，并共享其数据。

配合静态类PolylinePoint的GetPoint等函数，可以将Point移到Slope中计算。

需另外定义刷新比例方法。各参数的刷新方法需先修改此类中的参数，然后调用。