# TODO List

目前我们对Nova的开发以自用为主，欢迎各位小伙伴贡献代码

## 高优先级

* Monkey test
* 迁移到Addressables
* CG支持差分
* 图片鉴赏支持差分

## 低优先级

* 重构一些代码，消除循环依赖
* 重构`DialogueBoxController`
    * 把玩家输入与对话框分开，即使没有对话框，也可以进行前进、快进等操作
    * 对话框应该是像图片和音乐一样的前端组件
    * 对话框可以不止一个
* 用脚本隐藏/显示对话框或改变对话框位置时，默认有淡入淡出
    * 给对话框加一个`CanvasGroup`，使得文字和背景可以一起变透明
* 重构`SaveViewController`，把后端功能拿出来
* 重构`LogController`，把后端功能拿出来
* 选过的分支选项变色
* 立绘鉴赏
* 重写立绘合成的功能，减少内存占用，允许宽高比不同的立绘
* 立绘裁剪支持因为max size而缩小后的图片
* 图片/音乐/立绘鉴赏的配置文件支持纯文本导入/导出
* Log界面支持无限滚动
    * 参考：https://github.com/qiankanglai/LoopScrollRect
* 自动存档
    * 读档/log回跳/返回标题/退出游戏/5分钟内没有存档时
* 迁移到Unity的new input system
* 支持手柄操作
* 自定义鼠标按键
    * 支持有很多键的鼠标
* 自动生成文档（包括C#和Lua）
* 存档速度优化
* 启动速度优化
    * 如果把Lua代码编译成action是瓶颈，可以异步地编译
* 在脚本中支持类似于`姓名（表情）：：台词`的语法
* Sidechain effects（角色说话时BGM减轻），以及设置项
* 音乐鉴赏单曲循环改成只循环loop部分
* 音乐鉴赏的进度条点击某个地方就可以跳到那个地方
* 紧 急 回 避
* 没有耳机时禁止播放声音
* 退出程序时，先把窗口关掉/黑屏，再在后台保存数据
    * 否则对于galgame来说可能是致命的
* 画面左侧上下滑动调节亮度，右侧上下滑动调节音量
* 重构`RectTransformAnimationProperty`和`OpacityAnimationProperty`，使其初始值的行为与其他AnimationProperty一致
* 回跳时不一定停止所有动画，可以让一些持续动画继续播放
* 局域网内同步存档
* 编辑存档的描述
* 语音收藏
* 流程图
* 跳转到上一章/下一章/上个选项/下个选项
* Live2D
* Texture streaming
* 预加载选项图片
* 预加载视频
* 图片和音乐的metadata需要`id`吗
* 配置asmdef
    * 支持给不在namespace Nova下的class生成Lua wrap files
* 绿色安装模式，把存档和设置保存在安装文件夹下
* 用快捷键切换语言
* 创建`UncroppedStanding`时，如果已经存在，则更新
* Dispose `DialogueEntry.actions`中的`LuaFunction`
* 文本插值支持多语言
* Parse脚本之后检查`jump_to`和`branch`跳转到的节点存在
* 每个通知框单独向上移动
* 如果关闭了某个角色的语音，就在log界面中把这个角色的语音的播放按钮设为禁用

## 已知的bug

* 快捷键不应该与更大的快捷键（如A与Shift+A）冲突
* 读档时应该停止语音
* 切换语言时应该终止文本动画
* 自动模式等待时间应该用剩余时间，而不是总时间
* Unity升级到2020之后，在Project中取消选中`MusicEntry`时，`MusicEntryEditor.OnDisable`里的`DestroyImmediate`会导致空指针
* 翻页之后应该有文本动画
* 对话框上面出现警告框时应该禁用快捷键
* 频繁修改全局变量可能会导致存档损坏

## 下个大版本中已经实现的功能

* 迁移到URP
* 每条对话可以有三个代码块，第一个在checkpoint之前，第二个在checkpoint之后，第三个在对话之后
    * 比如在两段持续动画之间，第一个代码块终止之前的动画，得到一个确定的状态，记录到checkpoint，而第二个代码块生成新的动画
