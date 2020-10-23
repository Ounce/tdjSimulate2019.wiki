# 坡度表 SlopeTable

纵断面图底部一般要求有一个纵断面**坡度表**，表内有坡度长度。

这个表的组成：表框，各段坡段的分割线、坡度线，坡度标签和长度标签。

表框用Rectangle表示，可以在Xaml文件定义，也可以在后台生成。

分割线和坡度线以及坡度和长度标签有不同的实现方法，各有各的优缺点。

DataTemplate的使用，参见[使用DataTemplate绘图](使用DataTemplate绘图)。

## 1.前台使用DataTemplate和后台计算共同完成

前台使用DataTemplate绑定后台计算的参数生成分割线、坡度和长度标签。坡度线需要表框的高度赋值给SlopeViewModel，并且要保证表框高度的改变能及时反映到SlopeviewModel中。

## 2.前台由DataTemplate和Converter自动生成

这个方式与第1个不同之处在于使用Conerter计算坡度线的坐标，从而避免了向SlopeviewModel传递坡度表的高度。

## 3.后台生成

这个方式在SlopeviewModel中定义分割线、坡度线、长度标签和坡度标签，并计算各项参数，然后将他们添加到Canvas中。

<br/>

除此以外，还可以混用上述各种方法。

这个表需要在Xaml文件中定义一个Rectangle，并将其线宽、颜色等绑定到ProfileViewModel中的SlopeTableOption属性中对应的属性。

ProfileViewModel的SlopeTableOption绑定到窗口中进行编辑。

在SlopeViewModel中定义BeginLine、EndLine、GradeLine、GradeLabel和LengthLable。这些控件根据Rectangle的位置，显示在相应的位置上。

使用时，在Xaml文件中定一个Rectangle的Top值赋值给ProfileViewModel的SlopeTableTop。