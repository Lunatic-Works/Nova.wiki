# 头像

Nova可以在对话框中显示头像。头像和立绘一样由许多部件组合而成，可以从立绘中截取。具体的例子可以参考`Assets/Resources/Scenarios/test_avatar.txt`。

1. 在Unity Editor的上面的菜单中，打开`Nova -> Character Pose Composer`
2. 在Project中打开`Assets/StandingsUncropped/<角色名称>/`文件夹，在Character Pose Composer中点击`Load Selected Folder`，选中`Uncropped`
    * 或者手动输入文件夹名称
3. 点击`Layers`列表下面的加号，添加一些部件
    * 为了确定头像的范围，一般只需要脸和头发
4. 选中`Use Capture Box`，立绘上显示的红框就是capture box，调节它的位置和尺寸
5. 在Project中双击打开`UncroppedStanding.prefab`
6. 在Inspector中，选中`Use Capture Box`，把`Character Pose Composer`中的`Capture Box`输入到这里
7. 点击`Auto Crop All`，就会计算每个部件的裁剪框
    * TODO：如果没有打开prefab，就点击`Auto Crop All`，似乎会出问题
8. 在Hierarchy中选中各个`StandingComponent`，在Inspector中检查黄色的裁剪框是否合适
9. 在Hierarchy中选中`UncroppedStanding`，在Inspector中将`Output Directory`设为`Assets/Resources/Faces/<角色名称>`
10. 点击`Write Cropped Textures`，就会把裁剪后的部件保存到这个文件夹
    * 如果文件夹不存在，会自动创建
11. 在Project中选中所有裁剪后的部件，在Inspector中设置导入格式：
    * `Texture Type`：`Sprite (2D and UI)`
    * `Sprite Mode`：`Single`
    * `Sprite Mode -> Pixels Per Unit`：保持默认值100
    * `Max Size`：需要大于部件的尺寸
    * `Compression`：设置合适的压缩格式
12. 再次在Hierarchy中选中`UncroppedStanding`，点击`Generate Metadata`，就会在这个文件夹下生成一些asset，记录裁剪后的部件在原图中的偏移量
13. 在Hierarchy中退出prefab，选中`UI/MainUI/GameView/GamePanel/GameUI/GameUIPanel/DefaultDialogueBox/DialoguePanel/Avatar`，在Inspector的`Avatar Configs`中设置角色名称、`Character Controller`和子文件夹名称
    * 如果要用到多个对话框，也要在其他对话框里的`Avatar`中设置
14. 头像部件的组合方式（pose）与立绘是共用的，在`Assets/Nova/Lua/pose.lua`中定义
15. 在脚本中加入显示头像的代码，如`avatar_show('normal')`
    * 比如这条对话的角色名称是“王二宫”，就会从`Avatar Configs`中得到“王二宫”对应的`Character Controller`的`Lua Global Name`是`ergong`，然后从`pose.lua`中得到`ergong`的`normal`这个pose
    * 如果文本中设置了角色的显示名称和内部名称（如`ch2.txt`中的`？？？//张浅野`），就会按内部名称查找`Character Controller`
    * 如果下一条对话的角色名称不同，头像会自动改变为那个角色当前设置的头像（如果那个角色当前没有头像，就是自动消失）
    * 如果下一条对话没有角色名称，头像会自动消失
