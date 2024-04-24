# 语音

## 给角色设置音量

1. 按[角色创建](https://github.com/Lunatic-Works/Nova/wiki/Standing-Import#角色创建)中的说明创建角色的game object
2. 在角色的game object的`Game Character Controller` component中，将`Voice Folder`设成角色语音所在的文件夹
3. 在`Audio Volume Controller` component中：
    * 如果不需要给每个角色分别设置音量，就把`secondaryConfigKeyName`留空
    * 如果需要：
        1. 把`secondaryConfigKeyName`改成对应的名字（如`XiaomingVoice`）
        2. 在`Assets/Nova/Settings/Definitions.json`中增加这个设置项
        3. 在`Assets/Resources/LocalizedStrings/ChineseSimplified.json`和其他语言的版本中增加这个设置项的翻译
        4. 在设置界面的UI中增加这个设置项，并把`Slider` game object的`Config Float Slider` component中的`Config Key Name`改成对应的名字

## 路人的语音

如果有很多路人角色，可以让他们共用一个`Game Character Controller`。

1. 按[角色创建](https://github.com/Lunatic-Works/Nova/wiki/Standing-Import#角色创建)中的说明创建一个角色，`Lua Global Name`设为`other`，`Voice Folder`设为`Other`，不需要立绘
2. 把路人甲的语音文件放在`Resources/Voices/Other/Lurenjia`文件夹中的`001.ogg, 002.ogg, ...`，路人乙的语音文件则放在`Resources/Voices/Other/Lurenyi`文件夹中的`001.ogg, 002.ogg, ...`
3. 在脚本中用`say(other, 'Lurenjia/001')`播放路人甲的语音

## 给角色设置自动语音

如果角色的语音很多，自动语音功能可以让你不用在脚本里给每句语音写一句`say`。

1. 把每个角色的语音文件放在各自的文件夹里，把文件名设为语音的编号
    * 每个角色的语音分开编号，比如王二宫的语音是`Resources/Voices/Ergong`文件夹中的`001001.ogg, 001002.ogg, ...`，张浅野的语音则是`Resources/Voices/Qianye`文件夹中的`001001.ogg, 001002.ogg, ...`
    * 我们一般会把不同章节的语音分开编号，比如王二宫在第一章的语音是`001001.ogg, 001002.ogg, ...`，第四章的语音则是`004001.ogg, 004002.ogg, ...`
2. 在`Characters` game object的`Auto Voice` component中，设置每个角色的自动语音配置
    * `Character Name`是文本中的角色名称（如`王二宫`），而不是Lua变量名（如`ergong`）
    * 如果文本中设置了角色的显示名称和内部名称（如`ch2.txt`中的`？？？//张浅野`），而`Character Name`设为内部名称（`张浅野`），那么这条对话也会播放自动语音
    * `Prefix`是语音文件名中编号之前的字符串，比如文件名是`a001001.ogg, a001002.ogg, ...`，就应该把`Prefix`设为`a`
3. 设置`Pad Width`，就是语音文件名中的编号左边补零之后，整个编号的长度
4. 在脚本每章的第一条对话中开启或关闭每个角色的自动语音，如`auto_voice_on('王二宫', 001001)`
    * 如果所有角色很多，而每章说话的角色比较少，可以先用`auto_voice_off_all()`关闭所有角色的自动语音，再开启需要的角色
5. 如果一个角色有很多条语音，也可以按章节放到子文件夹里
    * 比如王二宫在第一章的语音是`Resources/Voices/Ergong/ch1`文件夹中的`001.ogg, 002.ogg, ...`，第二章则是`Resources/Voices/Ergong/ch2`文件夹中的`001.ogg, 002.ogg, ...`
    * 在`Auto Voice` component中，把`Pad Width`设为3
    * 在脚本的第一章中用`auto_voice_on('王二宫', {'ch1/', 001})`，就会把王二宫的`Prefix`改为`ch1/`，之后会播放`ch1/001.ogg, ch1/002.ogg, ...`等文件
