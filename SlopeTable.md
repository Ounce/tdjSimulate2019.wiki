# 坡度表 SlopeTable

纵断面图底部一般要求有一个纵断面**坡度表**，表内有坡度长度。

在SlopeViewModel中定义BeginLine、EndLine、GradeLine、GradeLabel和LengthLable。这些控件需要在Xaml文件中定义一个Rectangle，并将其LineWidth，Top、Bottom赋值给ProfileViewModel中相应的属性。