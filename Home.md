## Fantasy (lightweight 2d game engine)
```
Welcome to the Fantasy wiki!
```

#### 路线图
```
阶段1. 基本的渲染功能 (done)  
阶段2. 简单的ui component (Button, TextField, ScrollView, ...) (doing)  
阶段3. 基本的编辑器  
阶段4. audio + socket + http (完成此阶段后, 可以开始做 rpg demo 了)  
阶段5. 跨平台支持 (far away)  
阶段6. 添加 vulkan 渲染支持 (far away)  
阶段7. 3D (very far away)  
```

#### 现状
```
从上面看到 这个项目还在第2阶段, 非常初级, 本人的短期目标是到第4阶段 并开始做一个小的RPG  
虽然我的目的是RPG, 这不意味着她不是适合做其他类型的游戏(棋牌, moba ...)，做的时候就会考虑通用性  
```

#### Build & Test
```
构建 Fantasy 非常简单, 没有第三方依赖，现在支持在 windows 上构建,安装好 msys + mingw 后,
打开msys 切换到目录后 make 就行

fan.exe(fantasy.exe) 启动时需要一个 lua 启动文件  
比如: ./fan.exe examples/1-hello-world/main.lua  
```


#### 设计 & 文件结构
```
Fantasy 是由 c + lua 实现的，c层提供渲染接口，修改c层状态的接口 和 其他系统功能, lua 关注游戏逻辑  

一个发布版的项目结构大概类似这样:  
-- fantasy/ (lua库，比如fantasy.camera 一般是对camera.core(luaclib-src/lcamera.c) 的封装)  
-- ecs/     (fantasy 库上的 逻辑框架，可选)  
-- shader/  (引擎用的shaders, 暂时, 以后会直接写死在c代码里)  
-- fan.exe  (启动程序)  
-- main.lua (启动脚本)  
-- asset/   (项目资源)  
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