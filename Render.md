# 渲染流程

* `OnRenderImage.cs`中定义了`IOnRenderImage`，用于添加自定义的render pass
* `RenderManager.cs`中定义了`IRenderTargetConfig`，用于在渲染流程中创建动态尺寸的render texture
    * 这些render texture的尺寸与游戏画面（在加margin之前）相同，当玩家缩放窗口时，`RenderManager`会重新创建这些render texture

## 立绘合成

* `GameCamera`和`Avatar`里的`Camera` game object上面有`CompositeSpriteRenderer` component，它会找到所有`CompositeSpriteController`并将其渲染
    * `CompositeSpriteRenderer`的`mergerTag`和`CompositeSpriteController`的`tag`需要保持一致，Nova提供的立绘和CG使用的tag为`Character`，头像为`Avatar`
    * 如果`CompositeSpriteController`上面有`PostProcessing`，也会在此时处理
    * 这个render pass在渲染透明物体之前
* `CompositeSpriteController`里有两个`CompositeSpriteMerger`，用于实现立绘淡入淡出的动画
    * `CompositeSpriteController`继承自`FadeController`，用于提供一个shader来在两个texture之间渐变
    * 这个shader的混合方式是`Premul`，详见[关于shader的说明](https://github.com/Lunatic-Works/Nova/wiki/Shader)
* `CompositeSpriteMerger`会把立绘的各个部件分别作为sprite创建出来，然后用一个摄像机拍下它们
    * `CompositeSpriteMerger`所在的game object的layer要与`CompositeSpriteMerger.MergerLayer`保持一致
    * 建议在Unity Editor右上角的Layers中取消显示这个layer
* 立绘使用的`GameCharacterController`、CG使用的`OverlaySpriteController`、头像使用的`AvatarController`都继承自`CompositeSpriteController`
* `OverlaySpriteController`里有一个`RenderTarget`，把合成后的立绘渲染到动态尺寸的render texture上
    * 然后在`overlay` game object上创建一个特殊的`MeshRenderer`，把这个render texture显示到clip space中对应的位置
    * 在接下来渲染透明物体的render pass中，`GameCamera`会拍下`overlay`
    * `overlay`处于一个特殊的layer，建议在Unity Editor右上角的Layers中取消显示这个layer
* `AvatarController`没有`RenderTarget`，而是把合成后的头像渲染到一个固定尺寸的render texture上，再把render texture显示到`image`上

## 画面缩放

* `GameCamera`、`UICamera`和`PostUICamera` game object上面有`CameraRenderTarget`，每个`CameraRenderTarget`里有一个`RenderTarget`
    * `GameCamera`拍下3D场景中的所有东西，显示到`UI/MainUI/GameView/GamePanel/Game` game object上的`RawImage`上
    * `UICamera`拍下Layer为`UI`的所有东西（`priority`在`GameCamera`之后），显示到`UI/PostUI/AfterMainUI`
        * 同时显示到`UI/PostUI/ButtonRing/BackgroundBlur`，用于实现鼠标菜单背景模糊效果
    * `PostUICamera`拍下Layer为`PostUI`的所有东西（`priority`在`UICamera`之后），它的`RenderTarget.isFinal`为true，所以`RenderTarget`会作为`RenderManager.finalTarget`
* 在`RenderManager.ExecuteOnRenderImageFeature`中，通过`Nova/VFX/Final Blit`这个shader，在游戏画面周围添加margin（黑边），显示到窗口上
