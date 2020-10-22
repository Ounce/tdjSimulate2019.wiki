在Microsoft的Docs中发现
[使用 DataTemplate 绘图](https://docs.microsoft.com/zh-cn/archive/msdn-magazine/2009/september/charting-with-datatemplates)，

下载链接无效。

**还是使用后台代码绘制坡度表吧。**

按照文中讲述，本人建立了一个项目：

前台代码（Xaml）：

<Window x:Class="dataTemplate.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:dataTemplate"
        mc:Ignorable="d"
        Title="MainWindow" Height="450" Width="800">

    <Grid>
        <ItemsControl x:Name="Items1"
    
    VerticalAlignment="Center">
            <ItemsControl.ItemTemplate>
                <DataTemplate>
                    <Rectangle Height="{Binding BaseCost}"
                VerticalAlignment="Bottom"
                Fill="Blue"
                Margin="3">
                        <Rectangle.ToolTip>
                            <StackPanel Orientation="Horizontal">
                                <TextBlock Text="{Binding ModelName}" />
                                <TextBlock
                            Text="{Binding BaseCost,
                            StringFormat=': {0:C0}'}" />
                            </StackPanel>
                        </Rectangle.ToolTip>
                    </Rectangle>
                </DataTemplate>
            </ItemsControl.ItemTemplate>
            <ItemsControl.ItemsPanel>
                <ItemsPanelTemplate>
                    <UniformGrid Rows="1" IsItemsHost="True" />
                </ItemsPanelTemplate>
            </ItemsControl.ItemsPanel>
        </ItemsControl>
    </Grid>

类代码：

    using System;
    using System.Collections.Generic;
    using System.Collections.ObjectModel;
    using System.Text;
    using tdjWpfClassLibrary;
    
    namespace dataTemplate
    {
        public class Doodad : NotifyPropertyChanged
        {
            public string ModelName
            {
                get { return _modelName; }
                set
                {
                    if (value != _modelName)
                    {
                        _modelName = value;
                        OnPropertyChanged("ModelName");
                    }
                }
            }
            private string _modelName;
    
            public double BaseCost
            {
                get { return _baseCost; }
                set
                {
                    if (value != _baseCost)
                    {
                        _baseCost = value;
                        OnPropertyChanged("BaseCost");
                    }
                }
            }
            private double _baseCost;
    
            public Doodad(string name, double cost)
            {
                _modelName = name;
                _baseCost = cost;
            }
        }
    
        public class DoodadCollection : ObservableCollection<Doodad>
        {
            public DoodadCollection()
            {
                Add(new Doodad("abe", 23.3));
                Add(new Doodad("abe1", 23.3));
                Add(new Doodad("abe2", 43.3));
            }
        }
    }

后台代码：

    public partial class MainWindow : Window
    {
        public DoodadCollection doodadPresenter = new DoodadCollection();
        public MainWindow()
        {
            InitializeComponent();
            Items1.ItemsSource = doodadPresenter;
        }
    }

运行结果：

github的wiki无法插入图片，试了很多办法都不灵。

总之，实现了Doc文中的功能。

**但是，这是我想要的吗？这个不是在Canvas中实现的，难道不画在Canvas中？**
[[docDataTemolate.jpg]]

**这种方式无法控制Line的位置，竖线的Y值与前一个有关联。**

换一个方式，在Canvas中定义。[参考](https://www.cnblogs.com/ywei221/p/4570689.html)

在Xaml文件中使用DataTemplate绘图：

        <!-- 坡度表的 分割线 和 坡度线 线段-->
        <ItemsControl x:Name="ItemsControl2" ItemsSource="{Binding}" Grid.Row="1">
            <ItemsControl.ItemsPanel>
                <ItemsPanelTemplate>
                    <Canvas Grid.Row="1"/>
                </ItemsPanelTemplate>
            </ItemsControl.ItemsPanel>
            <ItemsControl.ItemTemplate>
                <DataTemplate>
                     <Path Stroke="Red" StrokeThickness="2">
                        <Path.Data>
                            <GeometryGroup FillRule="EvenOdd">
                                <LineGeometry StartPoint="{Binding SlopeTableRightTop}" EndPoint="{Binding SlopeTableRightBottom}"/>
                                <LineGeometry StartPoint="{Binding SlopeTableLeftTop}" EndPoint="{Binding SlopeTableRightBottom}"/>
                            </GeometryGroup>
                        </Path.Data>
                    </Path>
                </DataTemplate>
            </ItemsControl.ItemTemplate>
        </ItemsControl>

这种方式在DataTemplate节点中只接受一个内容，多个内容可以使用StackPenel或Grid等容器控件。但是控制这些控件的位置比较难。

在DataTemplate中设置Label的方式，比较特别，因为控制Label的位置方式较特别：

        <!--坡度表的 长度 标签-->
        <ItemsControl x:Name="ItemsControl4" ItemsSource="{Binding}" Grid.Row="1">
            <ItemsControl.ItemsPanel>
                <ItemsPanelTemplate>
                    <Canvas Grid.Row="1"/>
                </ItemsPanelTemplate>
            </ItemsControl.ItemsPanel>
            <ItemsControl.ItemContainerStyle>
                <Style TargetType="ContentPresenter">
                    <Setter Property="Canvas.Left" Value="{Binding Path=X1}" />
                    <Setter Property="Canvas.Top" Value="0" />
                </Style>
            </ItemsControl.ItemContainerStyle>
            <ItemsControl.ItemTemplate>
                <DataTemplate>
                    <Label Content="{Binding X2}" Height="100" HorizontalContentAlignment="Left" Width="{Binding Width}" Margin="0" VerticalContentAlignment="Bottom"/>
                </DataTemplate>
            </ItemsControl.ItemTemplate>
        </ItemsControl>