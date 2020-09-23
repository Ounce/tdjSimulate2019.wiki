# ProfileViewModelCollection类

将多个[ProfileViewModel](ProfileViewModel)封装在Items中。

## 构造函数

<html>
<table style="margin-left:auto;margin-right:auto;">
<tr>

<td>ProfileViewModelCollection()</td>
<td>创建一个ProfileViewModel实例，并进行初始化Items、Scale和PolylineOriginPoint。

</table>
</html>

## 属性

<html>
<table style="margin-left:auto;margin-right:auto;">

<tr>
<td>Items</td>
<td>ProfileViewModel数组。</td>
</tr>

<tr>
<td>Scale</td>
<td>Polyline的比例。</td>
</tr>

<tr>
<td>MaxAltitude和MinAltitude</td>
<td>Items集合中各ProfileViewModel范围内的最大和最小高程。</td>
</tr>

<tr>
<td>Length</td>
<td>Items集合中最长的ProfileViewModel的长度。</td>
</tr>

<tr>
<td>HorizontalAlignment和VerticalAlignment</td>
<td>Polyline图形的水平和垂直对齐。</td>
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

</table>
</html>