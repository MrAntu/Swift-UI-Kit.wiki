# CityList

<img src="https://upload-images.jianshu.io/upload_images/2026287-12245b2d7a08fe12.gif?imageMogr2/auto-orient/strip" width=200 height=400 />

#### 1.基本使用

1.
```
     let vc = CityListViewController(style: .grouped)
     vc.hotCitys = ["深圳","广州", "北京", "上海"]               
     vc.currentCity = "深圳"
     vc.selectedComplete = { city in
          // print(city)
     }
    vc.title = "城市选择"
     navigationController?.pushViewController(vc, animated: true)
```

2.组件中已经有city.plist，包含了所有城市的列表。若想换成自己数据。
    请设置下述属性，具体格式请参照plist

```
    /// 是否加载本地的city.plist数据，默认为true
    /// 若不加载请设为false。再设置cityDatas的值
    public var isLoadingNativeCityPlist: Bool = true

    public var cityDatas: [String: [String]]? 

```

#### 2.目前组件只支持push，不支持present，UI设计未出present图。若有其他问题，请直接联系