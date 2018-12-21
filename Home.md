![kite logo](https://github.com/HYbutterfly/kite/wiki/image/kite_logo.png)

###### Welcome to the Kite wiki!

### 概述
Kite 是一个轻量级的为2d游戏设计的引擎框架, 目前 核心c 代码 也就1000行左右, 非常简单, 构建可以 查看 <a href="https://github.com/HYbutterfly/kite/wiki/%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA">环境搭建</a>, kite 是 一个 c+lua 的框架, c 负责创建窗口 和图形渲染, lua 负责游戏逻辑.
  
kite core 的结构  
```
G = {
  kite;		// 提供 lua 回调逻辑函数 update, draw, ...
  window;	// 游戏窗口
  renderer;	// 渲染器 提供绘制接口, 她还包含一个 manger 用来管理 sprite, text shader的切换
}
```
kite 的启动流程是这样的, 我们用 ./kite.exe gamedir 这样的方式启动  
* 首先创建 kite 模块(lua_State), 然后加载并运行 gamedir/config.lua, 然后读取全局的 application.window 获取窗口设置信息
* 根据window conf 创建 window 模块
* 创建 renderer
* 完成上述操作后, 引擎已经准备好了, 然后加载并运行 gamer/main.lua, 这一步会将 main.lua 中的 回调函数(update, draw, ...)注入到引擎, 并按顺序压入lua 栈底,然后游戏进入死循环, 不停 调用lua 中的 update, draw 回调(当需要调用update的时候, 只要压入lua_pushvalue(L, UPDATE_INDEX),再压入参数dt 调用就行), 同时我们在 window 模块中也已经设置了 鼠标,键盘事件回调


### 路线图 (main version, current is v0.0)
v0.1:  
* 2d 精灵/文字 渲染  
* ecs 逻辑框架  
* flybird demo (doing)  
* 简单的编辑器 (doing)  
  
v0.2:  
* audio module  
* socket module
* auto-batch  
  
more: <a href="https://github.com/HYbutterfly/kite/wiki/Build-Details">build details</a>

### End
```
在最后, 我有一个要求, 你如果因为这个玩具, 给我点了很多星星, 特别是扫了什么三维减一的码的话,
那我真跟你们翻脸我跟你们说, 不信你可以试试,你试试吧! 你最好是试试, 嘿嘿🤭 你最好是试试! 嘿嘿😁
```
<img src="https://raw.githubusercontent.com/HYbutterfly/Fantasy-scorpio-donation/master/wechatpay.png" align="left" height="400" width="300">
<img src="https://raw.githubusercontent.com/HYbutterfly/Fantasy-scorpio-donation/master/alipay.png" height="400" width="300">

```
捐赠的同学 可以备注 ID + 留言, 这些信息将会出现在 项目页(https://github.com/HYbutterfly/kite)
的捐赠人名单中 O(∩_∩)O~
```