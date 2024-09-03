# 游戏打包

这些步骤不一定每次都要做，但是最好检查一下。打包之前自动完成的操作在`Assets/Nova/Editor/NovaBuildHooks.cs`中定义。

1. 生成Lua接口：在Unity Editor的上面的菜单中，选择`Lua -> Clear Wrap Files`，然后按提示生成文件
2. 把Lua文件复制到`Resources`文件夹：在Unity Editor的上面的菜单中，选择`Lua -> Copy Lua Files to Resources`
    * 这一步是自动完成的
    * 如果想预编译Lua字节码，可以选择`Lua -> Build Lua Files to Resources`（目前只支持Windows），并在`NovaBuildHooks.cs`中把`ToLuaMenu.CopyLuaFilesToRes();`注释掉
3. [生成字体](https://github.com/Lunatic-Works/Nova/wiki/Font-Asset)
4. 生成其他语言的资源文件：运行`Tools/Resources/generate_localized_paths.py`
5. 生成shader：运行`Tools/Resources/generate_shaders.py`

如果打包后的游戏出现与JSON有关的错误，可以试试把Project Settings里的[`Managed Stripping Level`](https://docs.unity3d.com/Manual/ManagedCodeStripping.html)设为Disabled。

Build Settings里的`Compression Method`设为LZ4HC可以减小打包的体积，但是可能会影响Steam等平台的增量更新功能。（TODO：以后我们会支持Addressables）

如果你要把制作组Lunatic Works和示例作品Colorless的名字改成自己的名字，详见[游戏命名时的注意事项](https://github.com/Lunatic-Works/Nova/wiki/Rename)。

`Tools/Build/build_all.py`可以自动完成多个平台的打包。
