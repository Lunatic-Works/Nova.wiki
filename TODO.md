# TODO List

目前我们对Nova的开发以自用为主，欢迎各位小伙伴贡献代码

有什么想做的可以直接开一个issue，做完了可以直接开一个PR

读代码的时候遇到任何问题也可以开一个issue

## 适合新加入的小伙伴做的

### 底层

* 迁移到Addressables
    * `AssetLoader.Load`从Addressables里读东西

### 图形

* 用texture streaming来加载图片，减少内存占用
* 支持Live2D/E-mote
    * 有人知道有什么开源的框架可以用吗，比如Project AZUSA

### UI/UX

* 支持复合快捷键
    * 比如一个功能的快捷键是`Shift+A`，另一个功能是`A`，那么用户只按下`A`时，应该触发第二个功能，而不触发第一个功能
    * 偷懒的实现可以是：如果用户把一个功能的快捷键设成`A`，就把所有其他功能中的`Ctrl/Win/Alt/Shift+A`删掉
    * 真正的实现可以是：在按下`A`之后等待一小段时间，如果没有按下`Ctrl/Win/Alt/Shift`，才触发`A`的功能
    * 迁移到new input system之后，他们可能已经实现了
* 用脚本隐藏/显示对话框或改变对话框位置时，默认有淡入淡出的动画
    * 目前的对话框透明度只能让背景变透明，我们可以给对话框加一个`CanvasGroup`，使得文字和背景可以一起变透明
* 有多个通知框时，把通知框消失和向上移动的动画做得好看一点
* 音乐鉴赏的进度条点击某个地方就可以跳到那个地方
* 用快捷键切换语言
* 如果关闭了某个角色的语音，就在log界面中把这个角色的语音的播放按钮设为禁用

### 比较独立的功能

* 图片/音乐鉴赏的配置文件支持纯文本导入/导出
* 局域网内同步存档
* 语音收藏
* 预加载视频
* 绿色安装模式
    * 在Windows下，可以选择把存档和设置保存在安装文件夹下，并且不往注册表里写东西
* 没有耳机时禁止播放声音

## 一些杂七杂八的东西

* 重构一些代码，消除循环依赖
* 重构`DialogueBoxController`
    * 对话框应该是像图片和音乐一样的前端组件
    * 对话框可以不止一个
    * 不同的对话框可以有不同的外观，代替目前的theme功能
* 重构`SaveViewController`，把后端功能拿出来
* 重构`LogController`，把后端功能拿出来
* 选过的分支选项变色
* 立绘鉴赏
* 立绘裁剪支持因为max size而缩小后的图片
* 自动生成文档（包括C#和Lua）
* 优化启动游戏的速度
    * 如果把Lua代码编译成action是瓶颈，可以异步地编译
* 优化退出游戏的速度
    * 先把窗口关掉/黑屏，再在后台保存数据，否则对于galgame来说可能是致命的
* 在脚本中支持类似于`姓名（表情）：：台词`的语法
* 角色说话时BGM减轻（sidechain）
    * 设置界面中加一项
* 音乐鉴赏单曲循环改成只循环loop部分
* 画面左侧上下滑动调节亮度，右侧上下滑动调节音量
* 重构`RectTransformAnimationProperty`和`OpacityAnimationProperty`，使其初始值的行为与其他AnimationProperty一致
* 回跳时不一定停止所有动画
    * 如果回跳之前和之后在同一段持续动画之内，就不停止这段持续动画
* 编辑存档的描述
* 流程图
* 跳转到上一章/下一章/上个选项/下个选项
* 预加载选项图片
* 图片和音乐的metadata需要`id`吗
* 紧 急 回 避
* 配置asmdef
    * 支持给不在namespace Nova下的class生成Lua wrap files
* 创建`UncroppedStanding`时，如果已经存在，则更新
* Dispose `DialogueEntry.actions`中的`LuaFunction`
* 文本插值支持多语言
* Parse脚本之后检查`jump_to`和`branch`跳转到的节点存在

## 已知的bug

* 读档时应该停止语音
* 切换语言时应该终止文本动画
* 自动模式等待时间应该用剩余时间，而不是总时间
* Unity升级到2020之后，在Project中取消选中`MusicEntry`时，`MusicEntryEditor.OnDisable`里的`DestroyImmediate`会导致空指针
* 翻页之后应该有文本动画
* 对话框上面出现警告框时应该禁用快捷键
* 频繁修改全局变量可能会导致存档损坏

## 已经有人在做的

* Monkey test
* 优化存档速度和体积
* Log界面支持无限滚动
    * 参考：https://github.com/qiankanglai/LoopScrollRect
* 自动存档
    * 读档/log回跳/返回标题/退出游戏/5分钟内没有存档时
* 重写立绘合成的功能
    * 我们有一个需求：比如角色的脸和头发分成两个图层，而角色消失的时候有一段变透明的动画，那么需要先把脸和头发blend成一张图，再设成半透明，再blend到背景上
        ![立绘合成的正确效果](https://github.com/Lunatic-Works/Nova/wiki/img/standing_blend_correct.png)
    * 否则，如果先把半透明的脸blend到背景上，再把半透明的头发blend上去，就会出问题，头顶上本来应该被头发挡住的部分露出来了
        ![立绘合成的错误效果](https://github.com/Lunatic-Works/Nova/wiki/img/standing_blend_wrong.png)
    * 目前的实现需要给每个角色开一张render texture，会占用几十M的内存，而且由于render texture的大小是固定的，这个角色的每张立绘必须画在一个宽高比固定的矩形上。我们希望避免这个render texture，或者把它的大小限制为屏幕的大小
    * 如果可能，让立绘支持vfx，甚至post processing stack
* CG支持差分
    * 把上面的立绘合成的功能做完之后，可以用同样的方法处理CG
    * 还要把这个功能加到图片鉴赏里
* 迁移到Unity的new input system
    * 支持用方向键操作所有UI
    * 支持手柄操作
    * 如果用户的鼠标有很多键，支持把那些键作为快捷键

## 下个大版本中已经实现的

* 迁移到URP
* 每条对话可以有三个代码块，第一个在checkpoint之前，第二个在checkpoint之后，第三个在对话之后
    * 如果一条对话要终止上一段持续动画，并且开始下一段持续动画，就要用第一个代码块终止上一段持续动画，得到一个确定的状态，把它记录到checkpoint，然后用第二个代码块开始下一段持续动画
