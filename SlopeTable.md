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

<br/>

## DataTemplate的设置

DataTemplate借助ItemsControl可以设置坡段间的分割线（采用EndMileage计算）、坡度标签（GradeLabel）、坡段长度标签（LengthLabel）和坡度线。其中，坡度线的起止点的坐标需要由Converter或后台计算。

## Converter

使用Converter设置坡度线的坐标，否则需要将SlopeTableRectangle的高度赋值给SlopeViewModel，它才能计算出坡度线的起止点的坐标，因为坡度有平坡、反坡和顺坡，坡度决定坡段线的起止坐标不同。

Converter还可以计算两个Label的Width、分割线的起止点坐标。

Converter需要多个参数时参见[WPF多值绑定及多值转换(MultiBinding和IMultiValueConverter)](https://blog.csdn.net/weixin_30785593/article/details/102420331)

<br/>

在Xaml文件中定义的Rectangle要置于一个Grid行中，这样在计算参数时既可简化，Top为0，Bottom为Rectangle的Height。其线宽、颜色等可绑定到ProfileViewModel中的SlopeTableOption属性中对应的属性。

ProfileViewModel的SlopeTableOption绑定到窗口中进行编辑。