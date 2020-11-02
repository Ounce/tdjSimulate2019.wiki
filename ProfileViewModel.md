# ProfileViewModel类

这个类封装了纵断面数据，数据保存在Slopes（ObservableCollection\<Slope\>）中。

在构造函数中绑定了SlopesCollectionChanged委托，用于响应Slopes各项的变化，在SlopesCollectionChanged的Add事件处理中为Slopes各项绑定了SlopePropertyChanged委托，用于处理Slope的属性变化。

提供Polyline，并通过PolylinePoints引用其Points。这些Point的计算不在SlopeViewModel中，在ProfileViewModel计算并赋值给Points中相应的Point。

此类还提供坡度表的各项Line和Label，这些控件在SlopeViewModel中定义，并根据EndMileage和EndAltitude进行更新。详见[SlopeTable](SlopeTable)。

## 构造函数
<html>
<table style="margin-left:auto;margin-right:auto;">
<tr>
<td>
ProfileViewModel()
</td>
<td>
创建一个ProfileViewModel实例，并进行必要的初始化工作。实例化部分属性、赋初值。同时绑定SlopesCollectionChanged，以响应Slopes数组的变化。还定义并绑定了SlopePropertyChanged，以响应Slope属性的变化，例如：EndMileage改变时，同时改变下一个Slope的BeginMileage。
</td>
</tr>
</table>
</html>

## 属性

<html>
    <table style=”margin-left:auto; margin-right:auto;">
        <tr>
             <td>
                 Polyline
             </td>
             <td>
                 按一定比例表示纵断面的Polyline。（部分分支删除了Polyline，在XAML文件中采用DataTemplate方式使用Line）
             </td>
</tr>
<tr>
             <td>
                 PolylinePoints
             </td>
             <td>
                 Polyline的Points。（部分分支删除了Polyline，在XAML文件中采用DataTemplate方式使用Line）
             </td>
</tr>
<tr>
             <td>
                 Scale
             </td>
             <td>
                 计算Polyline等图形使用的比例。分为Horizontal和Vertical，为了使纵断面显示明显，Horizontal和Vertical比例不同。
             </td>
        </tr>
<tr>
 <td>
  HorizontalAlignment和VerticalAlignment
 </td>
 <td>
  水平和垂直对齐，Polyline对其方式。
 </td>
</tr>
<tr>
 <td>
  PolylineOriginPoint
 </td>
<td>
  按照对齐方式和图形画布的Height和Width计算的图形左上角的坐标，应使用TranslateTransform进行设置图形画布的位置。
 </td>
</tr>
<tr>
<td>
 Slopes
</td>
<td>
 纵断面的各个坡段。
</td>
</tr>
<tr>
<td>
GradeUnit
</td>
<td>
纵断面坡度单位，公制‰，此值为1000；英制为%，此值为100。
</td>
</tr>
<tr>
<td>
Length
</td>
<td>
重新计算纵断面的总长度。
</td>
</tr>
<tr>
<td>
MaxAltitude、MinAltitude
</td>
<td>
该纵断面的最大和最小高程。
</td>
</tr>
</table>
</html>

## 方法

<html>
<table style="margin-left:auto;margin-right:auto;">
<tr>
<td>
SetPolylineFullSize(double, double)
</td>
<td>
将Polyline设置为充满画布。按照形参中画布的height和width计算充满画布时需要的比例，再按此比例计算Polyline各点的坐标，最后计算画布显示窗口左上角的坐标（PolylineOriginPoint）。
</td>
</tr>
<tr>
<td>
UpdatePoints()
</td>
<td>
以Slopes参数重新计算Polyline的Points。
</td>
</tr>
<tr>
<td>
UpdateMaxMinAltitude()
</td>
<td>
更新MaxAltitude和MinAltitude。
</td>
</tr>
<td>
ReadXML(XmlElement)
</td>
<td>
从XML格式文件中XmlElement节点下读取纵断面。
</td>
</table>
</html>