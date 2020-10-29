# 坡度表 SlopeTable

纵断面图底部一般要求有一个纵断面**坡度表**，表内有坡度长度。

这个表的组成：表框，各段坡段的分割线、坡度线，坡度标签和长度标签。

表框用Rectangle表示，可以在Xaml文件定义，也可以在后台生成。

分割线和坡度线以及坡度和长度标签有不同的实现方法，各有各的优缺点。

DataTemplate的使用，参见[使用DataTemplate绘图](使用DataTemplate绘图)。

**即使用参数，又使用Line，是不是参数太多引起的速度慢？注释掉不使用的属性代码。**

## 1.前台使用DataTemplate和后台计算共同完成

前台使用DataTemplate绑定后台计算的参数生成分割线、坡度和长度标签。坡度线需要表框的高度赋值给SlopeViewModel，并且要保证表框高度的改变能及时反映到SlopeviewModel中。

## 2.前台由DataTemplate和Converter自动生成

这个方式与第1个不同之处在于使用Conerter计算坡度线的坐标，从而避免了向SlopeviewModel传递坡度表的高度。

## 3.后台生成

这个方式在SlopeviewModel中定义分割线、坡度线、长度标签和坡度标签，并计算各项参数，然后将他们添加到Canvas中。

<br/>

除此以外，还可以混用上述各种方法。

<br/>

## DataTemplate的设置

DataTemplate借助ItemsControl可以设置坡段间的分割线（采用EndMileage计算）、坡度标签（GradeLabel）、坡段长度标签（LengthLabel）和坡度线。其中，坡度线的起止点的坐标需要由Converter或后台计算。

## Converter

使用Converter设置坡度线的坐标，否则需要将SlopeTableRectangle的高度赋值给SlopeViewModel，它才能计算出坡度线的起止点的坐标，因为坡度有平坡、反坡和顺坡，坡度决定坡段线的起止坐标不同。

Converter还可以计算两个Label的Width、分割线的起止点坐标。

Converter需要多个参数时参见[WPF多值绑定及多值转换(MultiBinding和IMultiValueConverter)](https://blog.csdn.net/weixin_30785593/article/details/102420331)

<br/>

## 坡度表各个参数的计算

坡度表的内容有：分隔线、坡度线、坡度标签和长度标签。

为了适应不同前台设计，坡度表各项参数有：

* X1、X2、SlopeTableTop、SlopeTableBottom（double，读写）：表示坡度表单元格的左上和右下角的坐标。

* SlopeTableLeftTop、 SlopeTableLeftCenter、SlopeTableLeftBottom、 SlopeTableRightTop、SlopeTableRightCenter、SlopeTableRightBottom（Point，只读）：表示坡度表单元格的各个角及垂直中点的坐标。这些参数是X1、X2、SlopeTableTop、SlopeTableBottom另一种表示。例如：SlopeTableLeftTop -> new Point(X1, SlopeTableTop)。需要在X1等参数中发送SlopeTableLeftTop更新消息。

* SlopeTableGradeLineStartPoint、SlopeTableGradeLineEndPoint（Point，只读）：坡度表的坡度线的坐标，为LineGeometry使用。

* Width（double，只读）：坡段的宽度（Length * HorizontalScale）。用于LengthLabel和GradeLabel等。

* SlopeTableLengthLabelAlignment（Alignment，只读）

* SlopeTableGradeLabelAlignment（Alignment，只读）

* SlopeTableEndLine（Line，读写）

* SlopeTableGradeLine（Line，读写）

X1、X2和Width是其他底部表格也会用到的。是根据BeginMileage、EndMileage和Length属性中计算的。

SlopeTableTop和SlopeTableBottom需要程序赋值的。一般在MainWindows.xaml.cs的MainWindow()中赋值。

其他参数原则上，只读属性由基本参数发送更新消息，由系统调取只读参数的Get函数更新。可读写属性由基本属性计算并更新，自动触发更新消息。

## Rectangle的设置

在Xaml文件中定义的Rectangle可以设置在一个Grid行中，也可以设置在一个Canvas中。设置在Canvas时，不能使用DataTemplate，无法将DataTemplate中的Line和Label定位到Canvas中，Rectangle的Top可以通过Canvas.GetTop函数获得。设置在Grid中可以使用DataTemplate，Rectangle的位置只能是手动定位。线宽、颜色等可绑定到ProfileViewModel中的SlopeTableOption属性中对应的属性。

## Option的编辑

ProfileViewModel的SlopeTableOption绑定到窗口中进行编辑。