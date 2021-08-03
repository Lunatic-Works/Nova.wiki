# 程序打包时的注意事项

这些步骤不一定每次都要做，但是最好检查一下。

1. 生成Lua绑定的接口：在Unity Editor的上面的菜单中，选择`Lua -> Clear Wrap Files`，然后按提示生成文件。再选择`Lua -> Generate All`，以免漏掉某些文件
    * 这一步是自动完成的
2. 把Lua文件复制到`Resources`文件夹：在Unity Editor的上面的菜单中，选择`Lua -> Copy Lua Files to Resources`
    * 这一步是自动完成的
3. [生成字体](https://github.com/Lunatic-Works/Nova/wiki/Font-Asset)
4. 生成其他语言的资源文件：运行`Tools/Resources/generate_localized_paths.py`
5. 生成shader：运行`Tools/Resources/generate_shaders.py`

把Build Settings的`Compression Method`设为LZ4HC可以减小打包后的体积，但是可能会影响Steam等平台的增量更新功能。（TODO：我们需要更好的打包方式）

打包之前自动完成的事情在`Assets/Nova/Editor/NovaBuildHooks.cs`中定义。
