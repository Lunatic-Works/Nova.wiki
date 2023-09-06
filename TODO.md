# TODO List

目前我们对Nova的开发以自用为主，欢迎各位小伙伴贡献代码

有什么想做的可以直接开一个issue，做完了可以直接开一个PR

读代码的时候遇到任何问题也可以开一个issue

## 适合新加入的小伙伴做的

### 底层

* 资源系统迁移到Addressables
    * `AssetLoader.Load`从Addressables里读东西
    * [linsyking/Nova-WXM](https://github.com/linsyking/Nova-WXM)实现了一部分
* 支持加载未打包的文件，以方便制作mod
* 动画系统迁移到[unity-tweens](https://github.com/jeffreylanters/unity-tweens)，或者其他更合适的包（不用DOTween是因为它的开源协议与MIT协议不兼容）
* 多语言支持迁移到Unity的Localization
* 支持多个scene，把DontDestroyOnLoad的东西放到`NovaController`下面

### 图形

* 用texture streaming来加载图片，以减少内存占用
* 支持Live2D/E-mote
    * 有人知道有什么开源的框架可以用吗，比如Project AZUSA或者Inochi2D
* 在手机和低端设备上自动降低分辨率和帧率（目前`QualityManager.cs`里写了一句话）

### UI/UX

* Log界面用鼠标滚轮滚动时改成平滑滚动
* 在Windows/macOS/Linux上统一鼠标/触摸板/键盘上下键的滚动速度
* 有多个通知框时，把通知框消失和向上移动的动画做得好看一点

### 比较独立的功能

* 自动存档
    * 比如在读档/log界面回跳/返回标题/退出游戏之前，以及5分钟内有新的进度但没有新的存档时
    * 避免在读取一个选项的自动存档时新建一个自动存档
* 选过的选项变色
* 图片/音乐鉴赏的配置文件支持纯文本导入/导出
* 角色说话时BGM减轻（sidechain）
    * 设置界面中加一项
* 音效的数量过多时，停止/减弱旧的音效（polyphony）
* 画面左侧上下滑动调节亮度，右侧上下滑动调节音量，长按快进
* 局域网内同步存档
* 语音收藏
    * 其实不用单独做一个语音收藏界面，可以在存档界面里加一个播放语音的按钮
* 预加载视频
* 绿色安装模式
    * 在Windows下，可以选择把存档和设置保存在安装文件夹下，并且不往注册表里写东西
* 没有耳机时禁止播放声音
* 支持给不在namespace Nova下的class生成Lua wrap files
* 给ToLua#添加asmdef

### 文档

* 自动生成文档（包括C#和Lua）
* 把教程和文档翻译成英文

## 一些杂七杂八的东西

* 加一个接口来解锁一个没到过的开始节点
* 流程图
* 重构一些代码，消除循环依赖
* 重构`SaveViewController`，把后端功能拿出来
* 重构`LogController`，把后端功能拿出来
* 立绘鉴赏
* 立绘裁剪支持因为max size而缩小后的图片
* 在脚本中支持类似于`姓名（表情）：：台词`的语法
* 加载BGM时自动从完整的音乐素材生成loop部分
* 音乐鉴赏单曲循环改成只循环loop部分
* 重构`RectTransformAnimationProperty`和`OpacityAnimationProperty`，使其初始值的行为与其他AnimationProperty一致
* 一段动画停止，下一段动画开始时，对超出的时长进行补偿
    * 比如我要一段0.05秒的动画，但是每帧的时间是0.03秒，两帧之后这段动画的时长就超出了0.01秒，下一段动画应该从0.01秒开始，这样可以减小多段动画连续播放的时长误差
* 回跳时不一定停止所有动画
    * 如果回跳之前和之后在同一段持续动画之内，就不停止这段持续动画
* 编辑存档的描述
* 预加载头像
* 预加载选项图片
* 图片和音乐的metadata需要`id`吗
* 文本插值支持多语言
* Parse脚本之后检查`jump_to`和`branch`跳转到的节点存在
* 图片鉴赏中的缩略图支持多语言
* 优化存档体积
    * 固实压缩一条链表内的多条记录
    * 在某些时候清理存档，删除因为随机数、存档升级等原因而不会再被读取的对话
* 第一次正常关闭log界面时，出现提示：“鼠标滚轮上滚可以打开文本回顾界面”
    * 手机上不出现
* 窗口显示在最前
    * Windows参考： https://github.com/sator-imaging/AppWindowUtility
    * Linux/macOS上能实现吗
    * 手机上不出现这个选项
    * 如果窗口是全屏的，则不管这个选项有没有选中，都不要把窗口显示在最前，否则会影响玩家用自己熟悉的方法退出全屏
* 目前的`before_checkpoint`和`after_dialogue`代码块没什么用处，我们应该在每个代码块之后等待动画，具体来说，每条对话应该这样执行：
    1. 执行`before_checkpoint`代码块
    2. 等待对话内动画
    3. 创建checkpoint
    4. 执行`default`代码块
    5. 添加文本
    6. 等待对话内动画和文本动画
    7. 等待玩家点击
    8. 执行`after_dialogue`代码块
    9. 等待对话内动画
    10. 进入下一条对话

## 已知的bug

* 对话框翻页时应该有文本动画
* `Bookmark.creationTime`是创建时间（写在文件里），而`BookmarkMetadata.modifiedTime`是修改时间（写在文件系统里，不一定能跟着文件走），最新存档的判断可能出问题

## 已经有人在做的

* 重构`DialogueBoxController`
    * 不要在`DialogueBoxControllerRestoreData`里存所有历史文本，而是像`LogController`一样只存需要interpolate的文本
    * 对话框可以有多个
    * 用脚本隐藏/显示对话框时有动画
        * 可以先做一个淡入淡出的动画，再考虑能不能用现有的UI动画系统做别的动画
        * 目前的对话框透明度只能让背景变透明，我们可以给对话框加一个`CanvasGroup`，使得文字和背景可以一起变透明
* UI手柄支持