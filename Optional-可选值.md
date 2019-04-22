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