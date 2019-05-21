### OC打包：

[打包 Framework 时使用 CocoaPods 引入第三方库的方法
](https://github.com/BranPeng/iOS-Project/wiki/%E6%89%93%E5%8C%85-Framework-%E6%97%B6%E4%BD%BF%E7%94%A8-CocoaPods-%E5%BC%95%E5%85%A5%E7%AC%AC%E4%B8%89%E6%96%B9%E5%BA%93%E7%9A%84%E6%96%B9%E6%B3%95)

## Swift制作framework

官方提供的是`.framework`与`.a`两种方式制作SDK的方式。
分别对应创建工程时下方的`Cocoa Touch Framework`和`Cocoa Touch Static Library`。
`.framework`与`.a`两者区别自行百度吧，简书上制作Framework相关的文章基本都有，就懒得copy了。
`.framework`其实是分动态和静态的，所以`.framework`即可满足我的要求，想要制作动态或者静态创建framework后可以修改，往后面看。

```
ps: 
在 iOS 8 之前，
iOS 平台不支持开发者使用用户自己的动态 Framework,这种限制可能是出于安全的考虑。
换一个角度讲，因为 iOS 应用都是运行在沙盒当中，不同的程序之间不能共享代码，
同时动态下载代码又是被苹果明令禁止的，没办法发挥出动态库的优势，
实际上动态库也就没有存在的必要了。

但是，iOS 8/Xcode 6 推出之后，
iOS添加了对动态库的支持，为什么 iOS 8 要添加动态库的支持？唯一的理由大概就是Extension 的出现。
Extension 和 App 是两个分开的可执行文件，同时需要共享代码，这种情况下动态库的支持就是必不可少的了。
但是这种动态 Framework 和系统的UIKit.Framework 还是有很大区别。
系统的 Framework 不需要拷贝到目标程序中，我们自己做出来的 Framework 哪怕是动态的，
最后也还是要拷贝到 App 中（App 和Extension 的 Bundle 是共享的），
因此苹果又把这种 Framework 称为 Embedded Framework
```

### 第一步：创建Framework工程

运行 XCode -> new project-> Cocoa Touch Framework -> 取个名, 语言选择 Swift -> 创建成功

### 第二步：基本设置

创建完不急着编写代码，先做一些设置：

1. 修改最低的系统要求，建议当然低一些好

![](https://github.com/BranPeng/swift-project/blob/master/frameworkswift.jpg)

2. `mach -0 type` ，即选择动态库or静态库（甚至Object File）

这里我选择默认的Dynamic Library即动态库

![](https://github.com/BranPeng/swift-project/blob/master/frameworkswift1.jpg)

