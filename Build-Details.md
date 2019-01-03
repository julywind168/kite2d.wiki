#### current version kite v0.03

#### v0.01
```
kite core
hello world
```
#### v0.02
```
ecs 逻辑框架, 不断完善中...

ui: button, label(可描边), textfield(输入框)

flybird demo
	点击按钮 开始游戏
	按 up 键, 使小鸟向上飞

editor demo
	可以用鼠标拖拽物体位置

	h: 显示/隐藏 层级面板
	i: 显示/隐藏 属性检查面板

	w, a, s, d: 移动视野

	方向键: 选中物体后, 可以按方向键 以 1像素 的步长调节位置 

	ctrl + s: 将编辑的 entity tree 保存到文件  
	ctrl + z: 拖拽放开鼠标后, ctrl+z 可以撤销操作

	用鼠标按住物体, 同时 按 w/a/s/d 可以让物体 跟随视野移动

抖动消除:
	运动中的小鸟 尤其是昵称会有明显的闪烁, 在把 position (x, y), math.floor 一下, 再去绘制, 可以解决 
```
#### v0.03
```
添加了 kite.drawcall 这个 api, Debug 系统, 已经加入了 drawcall 的显示
auto-batch (do)

a rpg demo (todo)
```
#### v0.04 (0.0 final version)
```
这个版本加了 timer, 场景切换(in 2019), 修复了 auto-batch 的 bug 等等
但也是 时候再进行一次重构了, 初步想法是 渲染层: 自定义shader, 根据 html(div), css 的思想做一套ui框架, ecs 的重构, ...
```