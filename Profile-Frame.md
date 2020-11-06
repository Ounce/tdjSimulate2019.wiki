# 纵断面图框 Profile Frame

纵断面图的图框显示纵断面的高程、长度。应随纵断面的位置、比例变化而变化。

图框以Canvas的可视范围为界。

以PolylineOriginPoint为LeftTop。

以PolylineOriginPoint为起点按照Scale计算整数高程和里程的标线。

里程标线：百米、十米，英制500尺、100尺。

高程标线：米、分米；英制：英尺、英寸。

## 计算

计算PolylineOriginPoint的里程和高程。超出范围的不绘制。