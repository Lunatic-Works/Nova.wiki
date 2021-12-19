# 在Nova中插入小游戏

（TODO：这些只是大概的思路，具体我们会写一个教程）

## 进入小游戏

1. 在`小游戏Controller` class里写一个`Show`函数，用来显示小游戏的UI
2. 在class上面加上`[ExportCustomType]` attribute，用来导出Lua接口
3. 在class文件里加上`using LuaInterface;`，在`Awake`函数里加上`LuaRuntime.Instance.BindObject("小游戏名字", this);`，就会把小游戏的C# object instance绑定到Lua的`__Nova`这个全局table里的`小游戏名字`这个key
    * 如果小游戏有好几个instance，可以把`小游戏名字`改成一个变量
3. 在Unity Editor的上面的菜单中点击`Lua -> Clear Wrap Files`，就会生成这个class的Lua接口
4. 在Lua脚本里写`__Nova.小游戏名字:Show()`，就会显示小游戏的UI

## 在小游戏中禁止用户对Nova本体的操作

1. 用小游戏的UI挡住`DialogueView`，就会禁用点击
    * 如果挡不住，可以在小游戏的后面加一个透明的panel，或者直接用`NonDrawingGraphic`
2. 在Lua脚本里写`input_off()`，就会禁用快捷键
    * 其实是调用`GameController.DisableInput`
3. 退出小游戏之后，在下一条文本的Lua脚本里写`input_on()`，就会启用快捷键
4. 如果用户点右上角的叉退出游戏，会出现“是否退出游戏”的警告框，所以要让`Alert`显示在小游戏的UI的上面

## 小游戏与Nova本体的信息传递

1. 在`小游戏Controller` class的`Awake`函数里，获取变量的引用：
    ```csharp
    gameController = Utils.FindNovaGameController();
    variables = gameController.GameState.variables;
    checkpointHelper = gameController.CheckpointHelper;
    ```
2. 在进入小游戏之后，用`variables.Get`和`variables.Set`读写变量，`checkpointHelper.GetGlobalVariable`和`checkpointHelper.SetGlobalVariable`读写全局变量
3. 退出小游戏之后，设置剧情选项，根据变量跳转
