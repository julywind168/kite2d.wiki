###### Api List

### kite.graphics

graphics.texture(texname)
```
local tex = graphics.texture('examples/assert/bg.jpg')

将会加载图片, 生成纹理ID, 如果已经加载过,则用现成的
tex: {
	id: 1	// 纹理资源ID 
	w: 100	// 纹理宽度
	h: 100	// 纹理高度
}
```

graphics.draw(texname, x, y, ax, ay, rotate, color, w, h, texcoord)
```
graphics.draw('examples/assert/bg.jpg', 400, 300, 0.5, 0.5, 0, 0, 800, 600, {0,1, 0,0, 1,0, 1,1})
这将会在 点(400, 300)(如果窗口是800*600, 这点就是中心) 画一张 800*600 大小的背景图

ps: 屏幕坐标 左下角为(0, 0)
ps: 纹理坐标 表示 左上角 逆时针顺序的 UV坐标, 即(0, 1)左上角 (0,0)左下角 (1, 0)右下角 (1, 1)右上角  
```

graphics.print(text, size, x, y, color, ax, ay, rotate, fontname, only_width)
```
graphics.print('hello world', 24, 100, 100, 0xff0000ff, 0.5, 0.5, 0)
将 24像素大小 红色的 hello world 显示在(100, 100) 处

ps: color为16进制 表示 0xRRGGBBAA (红, 绿, 蓝, 透明度)
ps: fontname 没有则会使用 默认的 微软雅黑（win7/10）
ps: only_width 为true 则不绘制, 只返回 字符串的显示宽度
```