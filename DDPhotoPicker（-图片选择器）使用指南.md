# DDPhotoPicker
####  DDCustomCamera和DDPhotoPicker合成一个组件DDCustomCamera，更多使用参考DDCustomCamera

#### 1.基本使用

```
    DDPhotoPickerManager.show {[weak self] (resultArr) in
            guard let arr = resultArr else {
                return
            }
            let model = resultArr?.first
            self?.albumView.image = model?.image
            self?.albumArr = arr
        }
```

#### 2.返回数组模型 DDPhotoGridCellModel
对于使用者来说，只需关注下面两个参数即可
```
//资源对象
 var asset: PHAsset
 //当前资源类型
 var type: DDAssetMediaType?
```
在拿到返回参数后，通过DDPhotoImageManager类，提供了多个API操作接口，以便使用者方便快捷操作资源文件

```
 /// 返回指定大小的图片 ，不管是普通图片，还是gif，或者video，都能适用获取首帧展示的图片
    ///
    /// - Parameters:
    ///   - asset: asset
    ///   - targetSize: size
    ///   - resultHandler: 回调
    /// - Returns: id
    public func requestTargetImage(for asset: PHAsset?, targetSize: CGSize, resultHandler: @escaping (UIImage?, [AnyHashable : Any]?) -> Void) -> PHImageRequestID     
    
     /// 返回原始图
    ///
    /// - Parameters:
    ///   - asset: asset
    ///   - resultHandler: 回调
    /// - Returns: id
    public func requestOriginalImage(for asset: PHAsset?, resultHandler: @escaping (UIImage?, [AnyHashable : Any]?) -> Void) -> PHImageRequestID 
    
     /// 获取原始图片的data（用于上传）
    ///
    /// - Parameters:
    ///   - asset: asset
    ///   - resultHandler: 回调
    /// - Returns: id
     public func requestOriginalImageDataForAsset(for asset: PHAsset?, resultHandler: @escaping (Data?, [AnyHashable : Any]?) -> Void) -> PHImageRequestID 
     
      /// 获取相册视屏播放的item
    ///
    /// - Parameters:
    ///   - asset: asset
    ///   - resultHandler: 回调
    /// - Returns: id
    static public func requestVideoForAsset(for asset: PHAsset?, resultHandler: @escaping (AVPlayerItem?, [AnyHashable : Any]?) -> Void) -> PHImageRequestID
    
    
     /// 获取视屏的avasset   用于视屏上传时使用
    ///
    /// - Parameters:
    ///   - asset: asset
    ///   - resultHandler: 回调
    /// - Returns: id
    static public func requestAVAssetForAsset(for asset: PHAsset?, resultHandler: @escaping (AVAsset?, [AnyHashable : Any]?) -> Void) -> PHImageRequestID 
```

#### 3.若你的项目支持所有界面的横竖屏切换，请忽略第4步骤  &&&  若你的项目只需要选取图片，不支持视屏，请忽略第4步骤

#### 4.相册视屏播放横屏处理 （若有困难，请找我）

* 1. 请在项目target中☑️ Landscape Left  &  Landscape Right  //需要系统支持横屏
* 2. 请在AppDelegate中添加如下代码即可

```
 func application(_ application: UIApplication, supportedInterfaceOrientationsFor window: UIWindow?) -> UIInterfaceOrientationMask {
        //播放界面允许横屏
        if DDLandscapeManager.shared.isForceLandscape == true {
            return .all
                
        }
        //其他界面只允许竖屏
        return .portrait
    }
```

   
