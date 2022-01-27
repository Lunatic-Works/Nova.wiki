# 在Nova中插入小游戏

（TODO：这些只是大概的思路，具体我们会写一个教程）

## 进入与退出小游戏

1. 在`小游戏Controller` class里写一个`Show`函数，用来显示小游戏的UI
2. 在class上面加上`[ExportCustomType]` attribute，用来导出Lua接口
3. 在class文件里加上`using LuaInterface;`，在`Awake`函数里加上`LuaRuntime.Instance.BindObject("小游戏名字", this);`，就会把小游戏的C# object instance绑定到Lua的`__Nova`这个全局table里的`小游戏名字`这个key
    * 如果小游戏有好几个instance，可以把`小游戏名字`改成一个变量
4. 在Unity Editor的上面的菜单中点击`Lua -> Clear Wrap Files`，就会生成这个class的Lua接口
5. 在剧情脚本里写一条对话，文本留空，Lua代码块里写`__Nova.小游戏名字:Show()`，就会显示小游戏的UI
6. 小游戏结束之后，在C#代码里隐藏小游戏的UI，就能在Nova中继续推进剧情
    * 下个大版本里我们打算允许在Lua代码里运行coroutine，然后await小游戏，但是我们得自己先试一下这么写好不好用

## 在小游戏中禁止玩家对Nova本体的操作

1. 用小游戏的UI挡住`DialogueView`，就会禁用点击
    * 如果挡不住，可以在小游戏的后面加一个透明的panel，或者直接用`NonDrawingGraphic`
2. 进入小游戏时，在Lua脚本里写`input_off()`，就会禁用快捷键
    * 其实是调用`GameController.DisableInput`
3. 退出小游戏之后，在下一条对话的Lua脚本里写`input_on()`，就会启用快捷键
4. 如果玩家点右上角的叉退出游戏，会出现“是否退出游戏”的警告框，所以要让`Alert`显示在小游戏的UI的上面

## 小游戏与Nova本体的信息传递

1. 在`小游戏Controller` class的`Awake`函数里，获取变量的引用：
    ```csharp
    gameController = Utils.FindNovaGameController();
    variables = gameController.GameState.variables;
    checkpointHelper = gameController.CheckpointHelper;
    ```
2. 在进入小游戏之后，用`variables.Get`和`variables.Set`读写变量，`checkpointHelper.GetGlobalVariable`和`checkpointHelper.SetGlobalVariable`读写全局变量
3. 退出小游戏之后，设置剧情选项，根据变量跳转
