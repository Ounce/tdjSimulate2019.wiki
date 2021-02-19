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

Key="O" Modifiers="Ctrl" 无效，替代方案：在需要显示的地方增加：InputGestureText="Ctrl+O"，这里的“Ctrl+O”只具有显示意义。