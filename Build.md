# 程序打包时的注意事项

1. [重新生成字体](https://github.com/Lunatic-Works/Nova/wiki/Font-Asset)
2. 重新生成Lua绑定的接口：在Unity Editor的上面的菜单中，选择`Lua -> Clear Wrap Files`
3. 把Lua文件复制到`Resources`文件夹：在Unity Editor的上面的菜单中，选择`Lua -> Copy Lua Files to Resources`

把Build Settings的`Compression Method`设为LZ4HC可以减小打包后的体积，但是可能会影响Steam等平台的增量更新功能（TODO：我们需要更好的打包方式）
