```
OC无法做到面向协议开发，而Swift可以，
因为Swift可以做到协议方法的具体实现，而OC不行
```

### 面向对象开发
---

传统的面向对象开发思维方式是将类中实现的相似方法抽取出来，接着放入一个Base类，然后继承于Base类后各个类即可找拥有相同的方法，不用再一个个手动实现。
比如：一个Person类，一个Dog类，它们都拥有方法eat，那么就可以新建一个Animal类，将eat方法抽取出来放入其中，然后将Person类和Dog类都继承于Animal。
但是，如果现在又有一个Robot类，也需要拥有eat方法，而此时也将其继承于Animal的话显然是不合理的，于是我们就需要转换思维，面向协议开发~

### 面向协议开发
---

面向协议开发的核心是：** 模块化（组件化） ** 我们先来回顾下协议的一般使用，新建一个Swift文件LXFProtocol.swift
```
import Foundation

protocol LXFProtocol {
    func eat()
}
```

我们的Person类遵守协议LXFProtocol，需要我们实现协议中的方法，如：
```
class Person: NSObject, LXFProtocol {
    func eat() {
        //
    }
}
```

那我们每个类都这样做的话跟直接复制粘贴代码并没什么不同~~ 而开头已经提到一点：
```
Swift可以做到协议方法的具体实现
```

那么现在，我们新建一个Swift文件Eatable.swift，以区分LXFProtocol.swift Eatable.swift中的代码实现如下：
```
import Foundation

protocol Eatable {
    // 可声明变量
}

extension Eatable {
    func eat() {
        // 实现具体的功能
    }
}
```

**有2个注意点**
*   protocol中可以声明变量，方便在协议方法中使用
*   协议方法的具体实现需要在extension中来实现

使Dog类遵守Eatable
```
class Dog: NSObject, Eatable {

}
```

这样我们就可以在其它地方轻松调用dog的eat方法，Person类与Robot类也是如法炮制
```
let dog = Dog()
dog.eat()
```

至此，我们就可以通过面向协议的方式给类定制不同的功能，也就是模块化。可以发现Swift的面向协议编程跟c++的多继承很相似

### 约束
---

现在的这个Eatable协议是可以被任意遵守的，如果我们有这么个需求，我们创建的协议只是被UIViewController遵守，那我们该怎么做呢？
【当然，Eatable协议只能被UIViewController遵守很扯淡，这里只是举例，不要太在意咯~~】

```
在 extension 后面加上约束关键字【where】，
并注明该协议只能被UIViewController这个类（包括子类）所遵守，
而且此时我们还可以拿到遵守该协议的控制器的view
```

```
//import Foundation
import UIKit

protocol Eatable {
    
}

extension Eatable where Self : UIViewController {
    func eat() {
        view.backgroundColor = UIColor.red
    }
}
```

### 面向对象开发

1. 新建一个UIView的FirstTypeView

2. 创建一个View的xib文件

3. 设置xib对应的class进行绑定

4. 在FirstTypeView.swift 中实现一个类方法，方便我们外部用xib来初始化FirstTypeView
```
import UIKit

class FirstTypeView: UIView {
    
}

extension FirstTypeView {
    class func loadFromNib() -> FirstTypeView {
        return Bundle.main.loadNibNamed("\(self)", owner: nil, options: nil)?.first as! FirstTypeView
    }
}
```

在外部只要调用FirstTypeView的loadFromNib方法就可以初始化一个View来使用了。好，现在又有一个类SecondTypeView，也是要求使用xib来初始化view。这时我们就会想，一样的加载xib的方法，那我们就把它抽取出来放到父类就可以了。这里的父类以BaseView.swift为例
父类的主要实现代码

```
extension BaseView {
    class func loadFromNib() -> BaseView {
        return Bundle.main.loadNibNamed("\(self)", owner: nil, options: nil)?.first as! BaseView
    }
}
```

那我们的FirstTypeView和SecondTypeView只需要直接继承于BaseView就可以了，在其它地方初始化view也很方便

```
let firstView = FirstTypeView.loadFromNib()
view.addSubview(firstView)

let secondView = SecondTypeView.loadFromNib()
view.addSubview(secondView)
```

好，现在FirstTypeView里声明了一个属性name，SecondTypeView声明的属性为age，假如我们现在要使用各自对应的属性，这时是直接点不出来的，需要先进行强转

```
let firstView = FirstTypeView.loadFromNib() as! FirstTypeView
firstView.name = "LXF"
view.addSubview(firstView)

let secondView = SecondTypeView.loadFromNib() as! SecondTypeView
secondView.age = 100
view.addSubview(secondView)
```

但是这样觉得不是很方便，还需要进行强转，我们能不能在BaseView里面搞定它呢？如果是Swift 2.x 的话是可以的

```
extension BaseView {
    class func loadFromNib() -> Self { // 注意这里是大写的S
        return Bundle.main.loadNibNamed("\(self)", owner: nil, options: nil)?.first as! Self
    }
}
```

但是现在Swift 3.0已经不支持这种写法了，会报错。这个时候如果使用面向协议的开发就很方便了。

### 面向协议开发

```
将BaseView删除，
FirstTypeView和SecondTypeView改回继承于UIView
```

1. 新建一个Swift文件 Nibloadable.swift

2. 实现协议方法

    **协议中不允许定义类方法，需改为静态方法**
```
import UIKit

protocol Nibloadable {
    
}

extension Nibloadable {
    static func loadFromNib() -> Self {
        return Bundle.main.loadNibNamed("\(self)", owner: nil, options: nil)?.first as! Self
    }
}
```

3 遵守协议

```
class SecondTypeView: UIView, Nibloadable {
    var age: Int = 10
}
```

这样就可以了，而且你在调用loadFromNib方法时可以发现，类型是对应上的

[Demo](https://github.com/LinXunFeng/LXFPOP)
