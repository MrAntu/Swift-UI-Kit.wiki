# Video Player
#### 1.实现功能
* 支持url和本地视频播放
* 支持横竖屏切换
* 支持seek
* 支持音量，亮度调节
* 支持当前网络监测，非wifi经用户同意在播放

#### 2.使用方式 (使用时，请详细看完四个步骤)
1.先导入头文件
```
import DDKit
```

2.初始化参数
```
let url = URL(string: "http://tb-video.bdstatic.com/videocp/12045395_f9f87b84aaf4ff1fee62742f2d39687f.mp4")!

self.player.replaceVideo(url)

//设置frame，请使用下面CGRect，暂时还没兼容Snapkit，后续改进 //原因： 需要在init中获取displayView的frame。 Snapkit在初始化方法中不能获取
self.player.displayView.frame = CGRect(x: 0, y: 64, width: DDVPScreenWidth, height: DDVPScreenWidth * (9.0/16.0))

view.addSubview(self.player.displayView)

//后台模式，关于前后台切换回来的播放模式
self.player.backgroundMode = .proceed

//横盘设置要显示的标题
self.player.displayView.titleLabel.text = "DD01"

//是否需要设置代理
self.player.delegate = self
self.player.displayView.delegate = self
```

3.两个代理 DDVideoPlayerDelegate & DDPlayerViewDelegate
* DDVideoPlayerDelegate

```
 // play state
func ddPlayer(_ player: DDVideoPlayer, stateDidChange state: DDPlayerState)

// playe Duration
func ddPlayer(_ player: DDVideoPlayer, playerDurationDidChange currentDuration: TimeInterval, totalDuration: TimeInterval)

// buffer state
func ddPlayer(_ player: DDVideoPlayer, bufferStateDidChange state: DDPlayerBufferstate)
    
// buffered Duration
func ddPlayer(_ player: DDVideoPlayer, bufferedDidChange bufferedDuration: TimeInterval, totalDuration: TimeInterval)

// play error
func ddPlayer(_ player: DDVideoPlayer, playerFailed error: DDVideoPlayerError)
```

* DDPlayerViewDelegate

```
//是否进入及退出全屏
 func ddPlayerView(_ playerView: DDVideoPlayerView, willFullscreen isFullscreen: Bool)
    
//是否点击返回按钮
 func ddPlayerView(didTappedClose playerView: DDVideoPlayerView)
```

4.如果你的app支持本身就支持系统横竖屏，请忽略此步骤和第5步

5.<font color=red>**如根控制器为tabBarController中添加如下方法**---- **此步骤非常重要**</font>
<font color=red>**如根控制器为navigationController中添加如下方法**---- **此步骤非常重要**</font>
<font color=red>**在viewController中添加如下方法**---- **此步骤非常重要**</font>

因为屏幕横屏，同时需要强制状态栏也要横屏，不重写下面方法，不会生效

```
  override var shouldAutorotate: Bool {
        return false
    }
```
6.关于tabViewCell播放和详情页播放详细的操作，请参照DDKitDemo


#### 3.技术实现方案
###### 1.播放器类型  --- 基于系统AVPlayer
###### 2.核心文件结构
```
//核心，初始化AVPlayer，AVPlayerItem，AVURLAsset,各种监听，通知事件
1.DDVideoPlayer.swift
//代理声明及枚举类型的声明
2.DDVideoPlayerDelegate.swift

//添加avplayerLayer到此视图上，以及界面展示的各种UI
3.DDVideoPlayerView.swift
//viewDelegated的声明
4.DDVideoPlayerViewDelegate.swift

//进度条显示
5.DDVideoPlayerSlider.swift

//左侧滑动，屏幕亮度显示UI
6.DDPlayerBrightnessView.swift

//非wifi网络播放提示视图
7.DDVideoPlayerTipsView.swift

//正在加载中loading转圈视图
8.DDVideoPlayerLoadingIndicator.swift
```
###### 3.流程架构图

![1541143492213.jpg](https://upload-images.jianshu.io/upload_images/2026287-3998bdfd05bd80a6.jpg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

###### 4.屏幕旋转的方案选择

* 方案一
直接通过在xcode中选择Landscape left & right, 在app中可自由的选择横竖屏切换，方便快捷。但是使用有局限性，在一般情况下，并不希望app页面横屏显示，只需在视屏播放界面横屏，此时需要在navigationController中全局控制，并此方案只适合图一情景，在图二情景中，处理会比较麻烦，正常情况下点击横屏，不想整个列表旋转

* 方案二 （**本组件使用此方案**）
每次横屏，只需旋转playerView单个视图，横屏触发时，将playerView添加到keyWindow上，在通过transfom和动画，完成整个旋转过渡过程。
```
 if orientation == .landscapeLeft || orientation == .landscapeRight {
            let rectInWindow = convert(bounds, to:  UIApplication.shared.keyWindow)
            self.frame = rectInWindow
            UIApplication.shared.keyWindow?.addSubview(self)
            UIApplication.shared.keyWindow?.bringSubview(toFront: self.brightnessView)
            
            //执行动画
            UIView.animate(withDuration: duration, animations: {
            //旋转-pi/2 或 pi/2
                self.transform = self.getTransformRotationAngle(orientation: orientation)
               self.brightnessView.transform = self.getTransformRotationAngle(orientation: orientation)
               //改变当前的bounds，width和height一定要分清楚，此时横屏后，view的width就转变成window的height
                self.bounds = CGRect(x: 0, y: 0, width: self.superview?.bounds.height ?? 0.0, height: self.superview?.bounds.width ?? 0.0)
                self.center = CGPoint(x: self.superview?.bounds.midX ?? 0.0, y: self.superview?.bounds.midY ?? 0.0)
                self.playerLayer?.frame = self.bounds
               
            }) { (finished) in
                self.isFullScreen = fullScreen
                self.fullscreenButton.isSelected = fullScreen
                self.delegate?.ddPlayerView(self, willFullscreen: self.isFullScreen)
                self.setNeedsLayout()
                self.layoutIfNeeded()
            }
        }
```

<center class="half">
<img src="https://upload-images.jianshu.io/upload_images/2026287-7e1d88171ab25629.jpeg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240" width=200 height=300 />

<img src="https://upload-images.jianshu.io/upload_images/2026287-ccb128160131aa50.jpeg?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240" width=200 height=300 />
</center>



