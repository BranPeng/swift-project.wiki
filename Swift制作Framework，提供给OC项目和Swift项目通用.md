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

这里我选择默认的`Dynamic Library`即动态库

![](https://github.com/BranPeng/swift-project/blob/master/frameworkswift1.jpg)

3. **Architectures** 该编译选项指定了工程将被编译成支持哪些指令集，支持指令集是通过编译生成对应的二进制数据包实现的，如果支持的指令集数目有多个，就会编译出包含多个指令集代码的数据包，造成最终编译的包很大。
那么指令集是什么呢：
```
**iPhone指令集**，苹果处理器支持两个不同的指令集：
32位ARM指令集（armv6｜armv7｜armv7s）和
64位ARM指令集（arm64），i386｜x86_64 是Mac处理器的指令集，
i386是针对intel通用微处理器32架构的。
x86_64是针对x86架构的64位处理器。
当使用iOS模拟器的时候会遇到i386｜x86_64，iOS模拟器没有arm指令集。
```

所以我们看看我们需要什么指令集
```
1、debug环境下
设备：arm64（测试机型有限: 6P、5、7 ）
模拟器：iPhone7-Plus：x86_64、iPhone4s：i386
2、release环境下
设备：armv7、arm64
模拟器：i386、x86_64
```

以上所生成的framework均不包含armv7s, 在 Building Setting 中设置一下 Architectures，在原有基础上添加一行 armv7s ，如下:

![](https://github.com/BranPeng/swift-project/blob/master/frameworkswift2.png)

在原有基础上增加 armv7s

![](https://github.com/BranPeng/swift-project/blob/master/frameworkswift3.png)

4. **Build Active Architecture Only** 意思是： 该编译项用于设置是否只编译当前使用的设备对应的arm指令集
当该选项设置成YES时，你连上一个armv7指令集的设备，就算你的Valid Architectures和Architectures都设置成armv7/armv7s/arm64，还是依然只会生成一个armv7指令集的二进制包
Release模式为发布模式，需要支持各种设备指令集，所以设置为NO

![](https://github.com/BranPeng/swift-project/blob/master/frameworkswift4.jpg)

![](https://github.com/BranPeng/swift-project/blob/master/frameworkswift5.jpg)

5. **Valid Architectures** 设置的支持arm指令集。指令集的版本有：armv7/armv7s/arm64。
假设**Architectures**设置的支持arm指令集版本只有：arm64时，这时Xcode只会生成一个arm64指令集的二进制包
所以这里我们都不用改，都包含进来就好了

![](https://github.com/BranPeng/swift-project/blob/master/frameworkswift6.jpg)

6. **Dead Code Stripping**, 设置为 **NO** 关闭对代码中“dead”，“unreachable”代码过滤

![](https://github.com/BranPeng/swift-project/blob/master/frameworkswift7.png)

7. **Link With Standard Libraries** 设置为 **NO** 避免重复链接

![](https://github.com/BranPeng/swift-project/blob/master/frameworkswift8.png)

9. **Build 环境** 设置build环境为`release`环境下

![](https://github.com/BranPeng/swift-project/blob/master/frameworkswift9.png)

![](https://github.com/BranPeng/swift-project/blob/master/frameworkswift10.png)

### 第三步：编写代码

在此之前，我们先`command+B` 看看是否成功

![](https://github.com/BranPeng/swift-project/blob/master/frameworkswift11.png)

`build success` 并看到`Products` 下的 文件 `XPKit.framework` 由红变黑，说明制作成功，右键`show in finder`

![](https://github.com/BranPeng/swift-project/blob/master/frameworkswift12.png)

这就是我们的framework，只是里面啥都还没写- -。  
好了，咱们抓紧写几句，饥渴难耐了吧，但是还是先跟着我来吧，弄明白了再去写自己的代码，少踩好多坑  
创建一个`Manager`类继承自 `NSObject`  

![](https://github.com/BranPeng/swift-project/blob/master/frameworkswift13.png)

写上这么个 func：
```
@objc public class XPManager: NSObject {
    
    @objc public func sayHello(){
        print("XPKit-->: hello")
    }
    
    public func sayWorld() {
        print("XPKit-->: world")
    }
    
    @objc func saySwift() {
        print("XPKit-->: Swift")
    }
}
```

完毕， `command + B` ，报错了！来看看为啥：
```
ld: symbol dyld_stub_binder not found (normally in libSystem.dylib).  Needed to perform lazy binding to function __T0s23_ContiguousArrayStorageCMa for architecture i386
clang: error: linker command failed with exit code 1 (use -v to see invocation)
```

这里提示我们少了一个系统库`libSystem.dylib`，我也不知道为啥，那我们就给加上呗，来到`PROJECT`->`Build Phases`->`Link Binary With Libraries`->`+ `加上`libSystem.tbd`

![](https://github.com/BranPeng/swift-project/blob/master/frameworkswift14.png)

这时候再回来编译，发现Build Success。目的达到了 0-0！

### 第四步：测试写好的Framework