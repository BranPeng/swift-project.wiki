**解包后可选值的作用域**

```
if let obj = Optional {
//obj的作用域
}
```

**注:有时候我们需要提前退出来避免烦人的if嵌套，这个时候 guard let 的优点马上就体现出来了.**

```
//为空提前退出
guard let obj = Optional else{return}
```

**可选链**

OC中对nil发送消息nothing had happened。 在swift中可以通过可选链（Optional chaining）达到一样的效果

那么问题来了，什么是可选链？ `可选链` 中的可选是`?`,可以把链理解成swift中的点语法,可以在《swift链式编程》一书中对这个有更深的理解

```
delegate?.callback() //就是一个可选链。

//当上面的delegate为可选时编译器会发出警告。 确实有值方法会被调用。没有值时候方法不会被调用。
```

写了这么多年swift的delegate和闭包 直到自己写笔记的时候才发现自己写复杂了(一点swift的优点都没体现出来。。。)

```
var voidCallback:(()-> Void)?
    
    ///对于闭包调用的两种写法
    //❌不推荐
    if voidCallback != nil {
        voidCallback!()
    }
    
    //✅ 推荐
    voidCallvack?()
```

**多个可选链的调用。**

```
extension Int {
    
    var half: Int? {
        guard self > 1 else {return nil}
        return self/2
    }
    
}
///多可选链调用
20.half?.half?.half //Optional(2)
```

**nil合并运算符 ?? **

`使用场景`: 当去解包`!`一个可选值，且当这个可选值为nil时，我们要去赋一个`默认值`防止崩溃 这个时候就用到了 `??`
```
    var number: Int?
    number = nil
    String(number ?? 5) //5 
```

```
protocol OptinalListProtocol {
    // 定义方法
    func callback()
}

class OptionalFunc: NSObject {
    
    // delegate
    var delegate: OptinalListProtocol?
    
    // 闭包
    var voidCallback:(()-> Void)?
    
    static func basicFunc() {
        
        /*
         if var
         var 出来的obj实际上是一个本地副本 你对obj做任何更改都不会影响原来的值
        */
        let dict: [String: String]?
        
        dict = ["key1": "value1"]
        // 解包后可选值的作用域
        if var varDict = dict {
            //varDict的作用域
            varDict["key1"] = "value2"
        }
        
        // 有时候我们需要提前退出来避免烦人的if嵌套，这个时候 guard let 的优点马上就体现出来了.
        guard let obj = dict else {
            //为空提前退出
            return
        }
        
        print("dict: \(dict)")//原来的值
        
        /*
         nil合并运算符 ??
         当去解包!一个可选值，且当这个可选值为nil时，我们要去赋一个默认值防止崩溃 这个时候就用到了 ??
         */
        var number: Int?
        number = nil
        let value = String(number ?? 5) //5
        print("value: \(value)")
        
        /*
         通过特定的方法让可选值变成必选值，从而巧妙的避开强制解包。 可以先用filter去对序列进行排空处理，再通过map进行映射和排序
         */
        let ages = ["liao": 17, "wang": 18]
        //有强制解包
        let result = ages.keys.filter { name in ages[name]! < 50 }.sorted()
        
        //巧妙的避开了强制解包
        let result1 = ages.filter { (_, age) in age < 18 }
            .map { (name, _) in name }
            .sorted()
        
        print("result: \(result)")
        print("result1: \(result1)")
    }
    
    // 可选链
    // 什么是可选链？ 可选链 中的可选是?,可以把链理解成swift中的点语法
    func optionalList() {
        // delegate
        delegate?.callback() //就是一个可选链。
        
        // 闭包
        voidCallback?()
        
        //多可选链调用
        let value = 20.half?.half?.half //Optional(2)
        print("value: \(value ?? 90)")
    }
    
    // 可选值flatMap
    //将一个网络图片加载出来的奇淫方法！！！ --- 常规方法
    func optionalFlatMap() {
        
        let urlString = "http://www.objc.io/logo.png"
        let view = URL(string: urlString)
            .flatMap { (url) -> Data? in
                try? Data(contentsOf: url)
            }
            .flatMap { (data) -> UIImage? in
                UIImage(data: data)
            }
            .map { (image) -> UIImageView in
                UIImageView(image: image)
        }
        
        if let view = view {
            UIView().addSubview(view)
        }
    }
    
    // 利用swift中的$0语法简化上面的代码
    func optionalFlatMapSimple() {
        
        let urlString = "http://www.objc.io/logo.png"
        let view2 = URL(string: urlString)
            .flatMap {
                try? Data(contentsOf: $0)
            }
            .flatMap {
                UIImage(data: $0)
            }
            .map {
                UIImageView(image: $0)
        }
        
        if let view2 = view2 {
            UIView().addSubview(view2)
        }
    }
    
    // 使用flatMap过滤nil
    // 求一个字符串数组中的数字和
    func optionalSum() {
        let numbers = ["1","2","3","4","liaoworking"]
        // 1.普通方法
        var sum = 0
        for case let i? in numbers.map({
            Int($0)
        }) {
            sum += i// Int($0)为nil就不走这里了
        }
        
        // 2.优质方法
        //当我们用?? 把nil替换成0
        let sum1 = numbers.map { Int($0) }.reduce(0) { $0 + ($1 ?? 0)} //10
        
        // 3.文艺方法
        let sum2 = numbers.compactMap { Int($0) }.reduce(0, +) // 10
        
        print("sum: \(sum)")
        print("sum1: \(sum1)")
        print("sum2: \(sum2)")
    }
}

// 多个可选链的调用
extension Int {
    
    var half: Int? {
        guard self > 1 else {return nil}
        return self/2
    }
    
}
```