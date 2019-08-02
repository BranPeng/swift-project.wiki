**1、Extension**

Square a number -- 求平方

普通版本
```
// Okay Version
func square(x: Int) -> Int { return x * x }

var squaredOFFive = square(x: 5)

square(x:squaredOFFive) // 625
```

进阶版本
```
// Better Version
extension Int {
 var squared: Int { return self * self }
}

5.squared // 25

5.squared.squared // 625
```

总结

普通版本如果想要对同一个数进行多次求平方，还需要创建多余的局部变量，而且代码比较冗余。

进阶版本通过给Int添加一个extension，然后在extension中给Int添加一个计算属性。这样无需创建多余的局部变量即可获取平方值。[关于计算属性相关知识可以点此了解
](https://docs.swift.org/swift-book/LanguageGuide/Properties.html)

**2、Generics**

Print all elements in an array -- 打印数组所有元素

普通版本
```
// Bad Code
var stringArray = ["Bob", "Bobby", "SangJoon"]
var intArray = [1, 3, 4, 5, 6]
var doubleArray = [1.0, 2.0, 3.0]

func printStringArray(a: [String]) { for s in a { print(s) } }

func printIntArray(a: [Int]) { for i in a { print(i) } }

func printDoubleArray(a: [Double]) {for d in a { print(d) } }
```

进阶版本
```
// Awesome Code
func printElementFromArray<T>(a: [T]) {
 for element in a { print(element) }
}
```

总结

普通版本：每个类型都要定义一个function，但是每个function的功能都是一样的，这样就造成了代码冗余。

进阶版本：使用泛型只定义一个function，每个类型都可以使用。

**3、For Loop vs While Loop**

Print “Count” 5 times -- 打印5次 count

普通版本
```
// Okay Code
var i = 0

while 5 > i {
  print("Count")
  i += 1
}
```

进阶版本
```
// Better Code
for _ in 1...5 { print("Count") }
```

总结

当我们不需要使用循环中的变量时，我们可以使用For Loop和_来代替While Loop。

记住：变量越多->问题越多->bug越多。

**4、Optional Unwrapping**

Guard let vs if let

普通版本
```
var myUsername: Double?
var myPassword: Double?

// Hideous Code
func userLogIn() {
 if let username = myUsername {
  if let password = myPassword {
   print("Welcome, \(username)"!)
  }
 }
}
```

进阶版本
```
// Pretty Code
func userLogIn() {
 guard let username = myUsername, let password = myPassword
  else { return }
 print("Welcome, \(username)!")
}
```

总结
普通版本代码结构嵌套冗余，进阶版本更加一目了然。

在判断一些前提必要条件的时候，推荐使用guard let，[详情参见文档](https://docs.swift.org/swift-book/ReferenceManual/Statements.html)

**5、Computed Property vs Function**

finding a diameter of a circle -- 计算直径

普通版本
```
// 💩 Code
func getDiameter(radius: Double) -> Double { return radius * 2}
func getRadius(diameter: Double) -> Double { return diameter / 2}

getDiameter(radius: 10) // return 20
getRadius(diameter: 200) // return 100
getRadius(diameter: 600) // return 300
```

进阶版本
```
// Good Code
var radius: Double = 10

var diameter: Double {
 get { return radius * 2}
 set { radius = newValue / 2}
}

radius // 10
diameter // 20
diameter = 1000
radius // 500
```

总结

普通版本：创建了两个互转函数，代码冗余且没有对radius和diameter建立内在联系。当你修改diameter的时候，相应的radius并没有跟着修改。

进阶版本：通过计算属性实现两者内在逻辑关联，当diameter改变的时候，radius会跟随相应改变。

**6、Enum to Type Safe**

Ticket Selling -- 售票

普通版本
```
// Simply Bad

switch person {
 case "Adult": print("Pay $7")
 case "Child": print("Pay $3")
 case "Senior": print("Pay $4")
 default: print("You alive, bruh?")
}
```

进阶版本
```
// Beautiful Code
enum People { case adult, child, senior }
var person = People.adult
switch person {
 case .adult: print("Pay $7")
 case .child: print("Pay $3")
 case .senior: print("Pay $4")
}
```

总结

普通版本：通过硬编码的方式来判断字符串，不易维护且代码可读性不高。很可能漏掉某个条件而造成bug。

进阶版本：创建enum来实现所有条件，当你在switch中漏掉某个case的时候，编译器会提示错误，强制你判断所有case。这样可以减少bug，使代码更健壮。

**7、Nil Coalescing**

User choosing Twitter theme color -- 用户选择Twitter主题颜色

普通版本
```
// Long Code

var userChosenColor: String?
var defaultColor = "Red"
var colorToUse = ""

if let Color = userChosenColor { colorToUse = Color } else
 { colorToUse = defaultColor }

```

进阶版本
```
// Concise AF

var colorToUse = userChosenColor ?? defaultColor
```

总结

使用??设置可选类型变量的默认值，减少冗余代码。

**8、Conditional Coalescing**

Increase height if you have spiky hair

普通版本
```
// Simply Verbose
var currentHeight = 185
var hasSpikyHair = true
var finalHeight = 0

if hasSpikyHair { finalHeight = currentHeight + 5}
 else { finalHeight = currentHeight }
```

进阶版本
```
// Lovely Code
finalHeight = currentHeight + (hasSpikyHair ? 5: 0)
```

总结

通过三目运算符来减少代码量，使逻辑更加清晰。

**9、Functional Programming**

Get even numbers

普通版本
```
// Imperative (a.k.a boring)
var newEvens = [Int]()

for i in 1...10 {
 if i % 2 == 0 { newEvens.append(i) }
}

print(newEvens) // [2, 4, 6, 8, 10]
```

进阶版本
```
// Declarative 😎
var evens = Array(1...10).filter { $0 % 2 == 0 }
print(evens) // [2, 4, 6, 8, 10]
```

总结

使用filter替代上面的For-Loop。这里也推荐大家更多的使用高阶函数。

**10、Closure vs Func**

普通版本
```
// Normal Function
func sum(x: Int, y: Int) -> Int { return x + y }
var result = sum(x: 5, y: 6) // 11
```

进阶版本
```
// Closure
var sumUsingClosure: (Int, Int) -> (Int) = { $0 + $1 }
sumUsingClosure(5, 6) // 11
```