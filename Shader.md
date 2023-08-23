# 关于shader的说明

Nova的转场（`trans`、`trans2`）和特效（`vfx`）的实现方式是用`MaterialPool`动态创建带有相应shader的material，添加到sprite或者摄像机上。

## Shader的特殊property

* `_MainTex`：要显示的图像本身
    * 对于第一类转场（`trans`），`_MainTex`是转场后的图像
* `_SubTex`：用于第一类转场，转场前的图像
    * 把第一类转场应用到摄像机时，先把转场前摄像机拍下的图像截图，设为`_SubTex`，再把场景设置成转场后的状态，`_MainTex`就是此时摄像机拍下的图像
* `_SubColor`：用于第一类转场，转场前的颜色（转场后的颜色由`frag`中的`i.color`输入）
* `_T`：控制特效的显示程度，0为完全不显示，1为完全显示
    * 对于第一类转场，`_T`从1变到0，`_T = 1`时显示`_SubTex`，`_T = 0`时显示`_MainTex`
    * 对于第二类转场，先把`_T`从0变到1，再把`_MainTex`换成转场后的图像，再把`_T`从1变到0
    * `vfx`动画一般只需要控制`_T`，如果需要分别控制各个property，可以用`vfx_multi`

## Shader proto与shader variant

我们需要把每个shader复制成多个变种（variant），并且比Unity提供的shader variant更加灵活。因此我们先给每个shader编写一个模板，称为shader proto，然后用`Tools/Resources/generate_shaders.py`生成正式的shader文件。

Shader proto放在`Assets/Nova/ShaderProtos/`文件夹下，生成的shader放在`Assets/Nova/Resources/Shaders/`文件夹下。

`generate_shaders.py`同时会parse所有shader的property，保存到`Assets/Nova/Sources/Generated/ShaderInfoDatabase.cs`和`Assets/Nova/Lua/shader_info.lua`，用于在C#和Lua代码中读取这些metadata。

Shader variant有如下几种：
* Default：用于sprite，普通的shader，与背景按照alpha混合，在输出前会把RGB乘上alpha
* Multiply：用于sprite，与背景混合时变暗
* Screen：用于sprite，与背景混合时变亮
* PP：用于摄像机的post processing stack，没有需要混合的背景，`_MainTex`的RGB已经与alpha相乘，会根据画面缩放来调整模糊半径等参数
* Premul：用于渲染流程，`_MainTex`的RGB已经与alpha相乘

如果shader proto的第一行是`VARIANTS: 某些variant，用英文逗号分隔`（比如`ShowSecondTexture.shaderproto`），则只会生成那些variant，否则默认生成所有variant。

Shader proto中还有一些关键词会被替换，实现详见`generate_shaders.py`：
* `$VARIANT_NAME$`：Unity的shader名称中的variant部分
* `$VARIANT_TAGS$`：variant对应的混合模式
* `$DEF_IADD_RGBA$`：定义宏`IADD_RGBA`，对于PP和Premul，展开成`x.rgb += x.a * y.rgb; x.a += y.a`
    * 对于其他variant，展开成`x += y`
* `$VARIANT_RGB$`：对于Default、Multiply和Screen，在输出颜色之前把alpha应用到RGB通道
    * 对于其他variant，什么都不做
* `$DEF_GSCALE$`：对于PP，定义变量`_GScale`，`RenderManager`会将它设为画面的缩放倍数
    * 对于其他variant，什么都不做
* `$GSCALE$`：对于PP，替换为`_GScale`，用于根据画面缩放来调整模糊半径等参数
    * 对于其他variant，替换为1.0
