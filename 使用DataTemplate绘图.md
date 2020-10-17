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