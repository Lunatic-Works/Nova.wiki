# TODO List

目前我们对Nova的开发以自用为主，所以有的功能还不全，欢迎各位小伙伴贡献代码

* 重构一些代码，消除循环依赖
* 存档中的log不用存储剧本内容，只要存储剧本位置
* 存档不用`variableHash`而用`nodeHistory`作为key，用来给流程图做准备
* 实现`advancedDialogueHelper.Override`
* 重构`DialogueBoxController`
    * 对话框应该是像图片和音乐一样的前端组件
    * 对话框可以不止一个
    * 把用户输入与对话框分开，即使没有对话框，也可以进行推进剧情，快进等操作
* 给对话框加一个`CanvasGroup`，使得文字和背景可以一起变透明
* 用脚本隐藏/显示对话框或改变对话框位置时，默认有淡入淡出
* 重构`SaveViewController`，把后端功能放到`BookmarkSaveBehaviour`
* 重构`LogController`，把后端功能拿出来
* 选过的分支选项变色
* 立绘鉴赏
* 重写立绘合成的功能，减少内存占用，允许宽高比不同的立绘
* 简化立绘裁剪的功能
* 立绘裁剪支持因为max size而缩小后的图片
* 图片鉴赏、音乐鉴赏的配置文件支持纯文本导入/导出
* Log界面支持无限滚动
    * 参考：https://github.com/qiankanglai/LoopScrollRect
* 自动存档
    * 读档/log回跳/返回标题/退出游戏/5分钟内没有存档时
* 支持手柄操作
* 自定义鼠标按键
    * 支持有很多键的鼠标
* 自动生成文档（包括C#和Lua）
* 存档速度优化
* 启动速度优化
    * 如果把Lua代码编译成action是瓶颈，可以异步地编译
* 在脚本中支持局部（只有同一个文件中能访问）的节点名称
* 在脚本中支持类似于`姓名（表情）：：台词`的语法
* 在脚本中支持类似于`内部姓名[显示姓名]：：台词`的语法
* Sidechain effects（角色说话时BGM减轻），以及设置项
* 音乐鉴赏单曲循环改成只循环loop部分
* 音乐鉴赏的进度条点击某个地方就可以跳到那个地方
* 紧 急 回 避
* 没有耳机时禁止播放声音
* 退出程序时，先把窗口关掉，再在后台慢慢保存数据
    * 否则对于galgame来说可能是致命的
* 画面左侧上下滑动调节亮度，右侧上下滑动调节音量
* 重构`RectTransformAnimationProperty`和`OpacityAnimationProperty`，使其初始值的行为与其他AnimationProperty一致
* Restore时不一定restore所有AnimationProperty，可以让一些持续动画继续播放
* 局域网内同步存档
* 编辑存档的描述
* 语音收藏
* 流程图
* 跳转到上一章/下一章/上个选项/下个选项
* Live2D
* Texture streaming
* 预加载选项图片
* 预加载视频
* 打包之后支持增量更新
* 图片和音乐的metadata需要`id`吗
* 配置asmdef
    * 支持给不在namespace Nova下的class生成Lua wrap files
* 绿色安装模式，把存档和设置保存在安装文件夹下
* 用快捷键切换语言
* 创建`UncroppedStanding`时，如果已经存在，则更新

# 已知的bug

* 防止快捷键与更大的快捷键（如A与Shift+A）冲突
* 读档时应该停止语音
* 自动模式等待时间应该用剩余时间，而不是总时间
* Unity升级到2020之后，在Project中取消选中`MusicEntry`时，`MusicEntryEditor.OnDisable`里的`DestroyImmediate`会导致空指针
* 翻页之后应该有文本动画
* 对话框上面出现警告框时应该禁用快捷键

# 下个大版本中已经实现的功能

* 迁移到URP
* 每条对话可以有三个代码块，第一个在checkpoint之前，第二个在checkpoint之后，第三个在对话之后
    * 比如在两段持续动画之间，第一个代码块终止之前的动画，得到一个确定的状态记录到checkpoint，第二个生成新的动画
