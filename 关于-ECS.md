在 examples 中有个 ecs 文件夹, 我尝试用她来写逻辑框架 及 UI 的构建, 目前也在根据demo的制作不断完善中。  

world:    
创建一个世界(也可以说场景), 里面维护了一个 entity tree 和 若干系统

entity:  
由若干组件组成的 table, 组件的属性都是平铺在这个table中的, 因为如此 我们不允许 entity 拥有多个同类组件, 组件的 keyname 也不能冲突, 组件中的属性不能拥有 function, userdata, 或系统资源(纹理ID等)。 用 ecs.entity()生成的实体, 重载了 '+', '-' 号 用来添加 和卸载某个组件,需要知道的是 这只是语法糖 方便代码编写, 我们完全可以手工构造一个实体, 比如手写一个 camera
```
local camera_entity = {
	name = 'main_camera',
	has = {'node', 'position', 'scale', 'rotate', 'TRANSFORM', 'CAMERA'},
	active = true,
	type = 'camera',
	x = 0,
	y = 0,
	sx = 1,
	sy = 1,
	rotate = 0	
}
```
我们创建了一个 实体 has表 表示她拥有哪些组件, 小写的 表示一般组件 有对应的属性, 比如 node 对应 active 和 type(图形类型), 大写的比较特殊
它没有对应的属性, 它表了一个组件族的概念, 比如 你有了 'position', 'scale', 'rotate' 3个组件后, 就自动拥有了 'TRANSFORM' 这个组件。
组件 对应的属性,  抽象组件 与 简单组件的关系 在 ecs.components 文件头中有定义，随便说一下 你有 'CAMERA'组件不代表你就是 camera, 而是你能成为 camera 的前提条件(只有 type = 'camera' 才能被 渲染系统识别成 camera)

entity tree:
一般游戏引擎都会有节点树的概率, 用来处理嵌套的层级关系, world.entites 也是一个类似的 'entity tree', 比如下面(省略 name, has属性)

```
local main_camera = { active = true, type = 'camera', x = 0, y = 0, sx = 1, sy = 1, rotate = 0 }
local ui_camera = { active = true, type = 'camera', x = 0, y = 0, sx = 1, sy = 1, rotate = 0 }

local bird = { active = true, type = 'sprite', x = 0, y = 0, sx = 1, sy = 1, rotate = 0, texname='bird.png', w=10, h=10 }
local button = { active = true, type = 'sprite', x = 0, y = 0, sx = 1, sy = 1, rotate = 0, texname='button.png', w=10, h=10 }


local canvas = {
	active = true,
	type = 'nil',
	x = 0,
	y = 0,
	sx = 1,
	sy = 1,
	rotate = 0
	list = {
		main_camera,
		bird,
		ui_camera,
		button
	}
}

ps: list 属性 来自 group 组件, 也就是说 你如果想要一个 实体拥有子实体, 就赋予它 group 组件，现在它就是一个 enitiy group (tree)
```
system:  
system 只有方法, 不含有状态, 现在的实现中 会有一些临时 upvalue, 比如 Input 中 tmppressed. 这需要慢慢考虑 会不会有问题...

render system: 
```
使用上面的 canvas 例子, 渲染顺序是这样的
1. root = canvas
2. camera = main_camera
3. draw(root, camera, sprite) 小鸟的位置 x = root.x + self.x - camera.x
4. camera = ui_camera
5. draw(root,camera, button)
```
小鸟最终显示的屏幕位置是 由小鸟所有的父实体形成的正向 transform 和 当前相机(负向transform) 和 自身的transform 所决定的
