在后台MainWindow类中添加

    public static RoutedCommand CustomRoutedCommandOpenFile = new RoutedCommand();
    private void CommandBinding_CanExecute(object sender, CanExecuteRoutedEventArgs e)
    {
        Control target = e.Source as Control;
        if (target != null)
            e.CanExecute = true;
        else
            e.CanExecute = false;
    }

    private void OpenFile_Click(object sender, RoutedEventArgs e)
    {
        ......
    }

前台XMAL中添加：

    <Window.CommandBindings>
        <CommandBinding Command="{x:Static local:MainWindow.CustomRoutedCommandOpenFile}" CanExecute="CommandBinding_CanExecute" Executed=" OpenFile_Click"/>
    </Window.CommandBindings>
    <Window.InputBindings>
        <KeyBinding Command="{x:Static local:MainWindow.CustomRoutedCommandOpenFile}" Key="O" Modifiers="Ctrl"></KeyBinding>
    </Window.InputBindings>
    ......
    <MenuItem Name="OpenFile" Header="打开(_O)..." Command="{x:Static local:MainWindow.CustomRoutedCommandOpenFile}" InputGestureText="Ctrl_O">
    ......
    <Button x:Name="FileOpenButton" ToolTip="打开项目文件" Height="34" Width="26" Command="{x:Static local:MainWindow.CustomRoutedCommandOpenFile}">
    ......

Key="O" Modifiers="Ctrl" 为快捷键。在需要显示的地方增加：InputGestureText="Ctrl+O"，这个方法只具有显示功能，不能出发快捷键。

WPF预定义了一些命令，例如：Open、Save等。使用这些命令时可以省掉后台的定义语句：

    public static RoutedCommand CustomRoutedCommandOpenFile = new RoutedCommand();

并将命令{x:Static local:MainWindow.CustomRoutedCommandOpenFile}替换为Open、Save等。

参见：微软文档[命令概述](https://docs.microsoft.com/zh-cn/previous-versions/dotnet/netframework-3.5/ms752308(v=vs.90))