
# ### 仿链家地图搜房
思路：
 用百度地图显示覆盖物，监听覆盖物鼠标滑进事件，显示边界区域显示，监听覆盖物的点击事件，触发下一级 覆盖物显示。
# ### 覆盖物
##  Lable
  ###  # setContent(content: String) 
   自定义 html 样式
## Polygon
  多边覆盖物，用与边界区域覆盖
  Polygon(points: Array<Point>, opts: PolygonOptions)