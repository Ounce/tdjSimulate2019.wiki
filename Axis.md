# 绘图框的数轴

绘图区的坐标轴，标题（包括单位）、多种刻度、刻度数值。此项目中的坐标轴，主要是刻度值，其他由使用者在XAML文件中定义，或由转换器计算。

数轴有水平（X轴）和垂直（Y轴）两种。数轴有多个不同单位。

数轴位置固定,在图的四边，但是刻度与图形联动。

数轴独立于图型，与图形不在同一个Canvas中，但其显示的刻度线与图形联动。

为了不与其他功能的开发干扰，在tdjSimulate2019解决方案中新建一个Axis项目。专门设计Axis。

## 用法

后台计算基本数据，即刻度线在数轴上的位置。

前台采用数据模板的形式定义刻度线的外观，刻度单位的外观。

### 前台

定义一个数据模板显示刻度线，每个模板显示一种刻度线，单位不同、长度不同都需要单独的数据模板，在模板中绑定刻度线的位置、根据数轴的位置绑定刻度线的起点、并使用加法转换器定义刻度线的另一端位置；除刻度线的位置，还绑定线形参数，并定义线宽和颜色。绑定后台数据。

刻度线的位置、标题、单位的选择均在前台定义。

每个数轴可以有多个单位。

       xmlns:local1="clr-namespace:tdjWpfClassLibrary.Draw;assembly=tdjWpfClassLibrary" 
       ......

    <Window.Resources>
        <local1:ConverterPlus x:Key="ValuePlus"/>
        <sys:Double x:Key="TickLength">-20</sys:Double>
    </Window.Resources>

        <ItemsControl x:Name="Ticks" ItemsSource="{Binding}">
            <ItemsControl.ItemsPanel>
                <ItemsPanelTemplate>
                    <Canvas />
                </ItemsPanelTemplate>
            </ItemsControl.ItemsPanel>
            <ItemsControl.ItemTemplate>
                <DataTemplate>
                    <Line X1="{Binding }" Y1="{Binding ActualHeight, ElementName=PolylineCanvas}" X2="{Binding}"  Stroke="red" StrokeThickness="2">
                        <Line.Y2>
                            <MultiBinding Converter="{StaticResource ValuePlus}">
                                <Binding Path="ActualHeight" ElementName="PolylineCanvas"/>
                                <Binding Source="{StaticResource TickLength}" />
                            </MultiBinding>
                        </Line.Y2>
                        <Line.RenderTransform>
                            <TranslateTransform X="{Binding X, ElementName=ExistPolylineTranslate}" Y="{Binding Y, ElementName=ExistPolylineTranslate}"/>
                        </Line.RenderTransform>
                    </Line>
                </DataTemplate>
            </ItemsControl.ItemTemplate>
        </ItemsControl>

#### 标签的定义

标签用于显示刻度值，标签的宽度和高度在XAML中根据值的情况定义一个数值，不必绑定, 标签的内容要绑定后台数据。

### 后台

设置整个数轴（不是显示部分）的数据范围，并向其添加一个TIckMarks实例。该实例需定义一个刻度单位。

    InitializeComponent();
    axis = new NumberAxis();
    axis.AddTickMarks(1);   // 此函数 需在SetValue之前使用，它没有计算刻度线的位置。
    axis.AddTickMarks(0.5);
    axis.AddTickMarks(0.1);
    Scale = 100;
    axis.SetValue(0, 10, Scale);
    HorTick.DataContext = axis.MultiTicks[0];

## 刻度坐标

此数轴实质就是坐标数组。

由于屏幕（Canvas）纵坐标与习惯坐标相反，所以在Tick类里添加VerticalPosition，在设置纵轴时使用。

坐标更新时，删掉所有坐标值，重新计算并添加。

### Scale

比例，数值单位对应的像素数量，Scale改变时需要重新调用SetValue函数。

# 类

## NumberAxis

数轴的后台数据类。

### 属性

<table>
    <tr><th>名称</th><th>描述</th></tr>
    <tr><th>Graduations</th><th>刻度数组</th></tr>
</table>
</br>

### 方法

<table>
    <tr><th>名称</th><th>功能</th></tr>
    <tr><th>AddGraduation</th><th>向数轴类中添加一个刻度</th></tr>
    <tr><th>SetValue</th><th>设置数轴刻度的最大值和最小值、比例，并计算刻度线在数轴上的位置。</th></tr>
</table>
</br>

## Graduation

刻度类，保存一个刻度单位，以及相应的刻度线位置。

### 方法

<table>
    <tr><th>名称</th><th>功能</th></tr>
    <tr><th>Add</th><th>只添加刻度线沿数轴方向的坐标。</th></tr>
</table>
</br>

## Tick

刻度线，刻度线的位置、垂直轴的位置和数值。

### 属性

<table>
    <tr><th>名称</th><th>描述</th></tr>
    <tr><th>Position</th><th>水平轴的位置。</th></tr>
    <tr><th>VerticalPosition</th><th>垂直轴的位置。</th></tr>
    <tr><th>Text</th><th>数值。</th></tr>
</table>
</br>

## Axis 项目

在tdjSimulate2019中，用于Axis设计。

该项目的类定义在tdjWpfClassLibrary中。

在tdjSimulate2019解决方案中的axis分支中。
