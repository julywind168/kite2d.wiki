###### Welcome to the Fantasy wiki!
Fantasy 是一个轻量级的为2d游戏设计的引擎框架, 目前 核心c 代码 也就1000行左右, 非常简单, 构建可以 查看 <a href="https://github.com/HYbutterfly/Fantasy/wiki/%E5%85%B6%E4%BB%96%E5%8F%82%E8%80%83%E6%95%99%E7%A8%8B">其他参考教程</a> 中的 "Windows 上的开发环境" 部分, 如果想深入理解的可以看看 <a href="https://github.com/HYbutterfly/Fantasy/wiki/%E8%AE%BE%E8%AE%A1&%E5%AE%9E%E7%8E%B0%E7%BB%86%E8%8A%82
">设计& 实现</a>, 使用方面 查看<a href="https://github.com/HYbutterfly/Fantasy/wiki/Api-List">Api List</a> (暂时为空)  

#### 路线图 & 现状
```
阶段1. 基本的渲染功能 (done)  
阶段2. 简单的ui component (Button, Label TextField, ScrollView, ...) (doing)  
阶段3. 基本的编辑器  
阶段4. audio + socket + http (完成此阶段后, 可以开始做 rpg demo 了)  
阶段5. 跨平台支持 (far away)  
阶段6. 添加 vulkan 渲染支持 (far away)  
阶段7. 3D (very far away)  

从上面看到 这个项目还在第2阶段, 非常初级, 本人的短期目标是到第4阶段 并开始做一个小的RPG  
虽然我的目的是RPG, 这不意味着她不是适合做其他类型的游戏(棋牌, moba ...)，做的时候就会考虑通用性
```

#### Build & Test


#### 文件结构
```
-- fantasy/ 	(lua库，比如fantasy.camera)  
-- ecs/     	(fantasy 库上的 逻辑框架，可选)
-- shader/  	(引擎用的shaders, 暂时, 以后会直接写死在c代码里)  
-- examples/	(示例)
-- fan.exe  	(启动程序)  
设计: examples/xx/ 中的 main.lua 启动脚本依赖 fantasy 库, ecs库 是对fantasy库的扩展抽象 
```

#### 关于 ECS
```
虽然上面说这个是一个可选的框架, 但是后面的 ui 等等都是基于此框架开发的，所以说下我的理解和设计:
ecs，可以创建多个世界, 每个世界可以添加多个系统处理逻辑, 后面的场景可能就对应一个world
ecs, 可以创建实体(entity)， world.add_entity(e) 可以把实体加入世界  
一个entity 在lua 中就是一个表  
大致结构如下:
{  
	id = '1',  
	name = 'hero',  
	world = 'welcome screen',  
	named = {},  -- 有名组件, entity.find(name) 查找组件时 优先找有名组件  
	componets = {  
		{type = 'sprite', x = 0, y = 0, z = 0, width = 100, height = 100, ...},  
		{type = 'button', name = 'btn_ok', x = 0, y = 0, ...},  
		{type = 'button', name = 'btn_close', x = 0, y = 0, ...},  
	}
}  
从上面我们看到实体 除了基本信息, 主要由任意个组件(component)组成  
entity 和 组件 都可以有元方法, 比如 entity.add(sprite) 可以给自己添加一个精灵组件  
ecs主要代码并不多，更多细节请参考源码
```

#### End & 捐赠
```
因为 市面上并没有一款 小巧的, 基于Lua的, 架构良好的, 带有好用的编辑器的 2D 游戏引擎,
所以才会想去做个项目 (造轮子也是程序员乐趣之一), 目前基本上是全职开发, 所以捐赠 (或 投资)
对此项目相当重要, 在Fantasy仓库主页下面有捐赠二维码, 在此对已经捐赠的童鞋再次表示感谢!

(my wechat/qq:707298413)

先写到着把, 大家休息一下, see you ~.~
```