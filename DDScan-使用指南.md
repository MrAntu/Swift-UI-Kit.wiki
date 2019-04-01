# DDScan

#### 1.使用方式1 (推荐)

```
     //请求授权
        DDScanPermissions.authorizeCamera {[weak self] (granted) in
            if granted == true {
                //新建controller继承 DDScanViewController，建议使用第一种方式，在controller中方便做其他操作
                let vc = ScanSecondController()
                // DDScanStyleConfig中参数可任意修，选择默认，就不需要再创建 style
                var style = DDScanStyleConfig()
                vc.scanStyle = style
                self?.navigationController?.pushViewController(vc, animated: true)
            }
        }
```
在新建的类重写下面方面方法，即可获得扫描回调
```
     /// 重写此回调方法即可
    ///
    /// - Parameter results: results
    override func handleCodeResult(results: [DDScanResult]?) {
    
    }
```

#### 2.使用方式2 

```
  //请求授权
        DDScanPermissions.authorizeCamera {[weak self] (granted) in
            if granted == true {
                //方式 2 直接使用默认的扫描控制器，需要设置代理                                                    
                let vc2 = DDScanViewController()
                vc2.delegate = self
               self?.navigationController?.pushViewController(vc2, animated: true)
            }
        }
```
遵守协议
```
extension ScanController: DDScanViewControllerDelegate {
    func scanFinished(scanResult: DDScanResult?) {
        print(scanResult?.strScanned)
    }
}
```

#### 3.配置对象DDScanStyleConfig， 可初始化配置里面信息，具体请参照此类中属性

#### 4.回调结果 DDScanResult
正常情况取值strScanned就可以了
```
    //码内容
    public var strScanned: String? = ""
    //扫描图像
    public var imgScanned: UIImage?
    //码的类型
    public var strBarCodeType: String? = ""

    //码在图像中的位置
    public var arrayCorner: [AnyObject]?

```

#### 5.生成二维码

```
  //生成二维码
  qrImageView.image = DDScanWrapper.createQrCode(codeString: "WERWRwwer", size: qrImageView.bounds.size, qrColor: UIColor.black, backgroudColor: UIColor.white)
```

#### 6.生成条形码

```
//生成条形码
qr128ImageView.image = DDScanWrapper.createCode128(codeString: "sdfsdf", size: qr128ImageView.bounds.size, qrColor: UIColor.black, backgroudColor: UIColor.white)
```

#### 7.更多详细使用，请参照DDKit Demo