# 画布中的标签CanvasLabel

用于在DataTemplate中设置Label。该类中定义了Label的参数。供Xaml文件绑定。

SlopeTable中没有使用。用于显示刻度数值。

## 字段

_left、_top。

_horizontalAlignmrnt、_verticalAlignemnt。

## 属性

Left、Right、Top、Bottom。

Width、Height。

HorizontalAlignment和VerticalAlignment。

绘图时使用Canvas.SetLeft和Canvas.SetTop设定Label的位置。

赋值Left和Top，直接赋值。

赋值Right、vCenter、hCenter和Bottom时，根据Width、Height和HorizontalAlignment、VerticalAlignment计算并赋值Left和Top。

    public double Right
    {
        set
        {
            Left = value - Width;
            OnPropertyChanged("Left")
        }
    } 