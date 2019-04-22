### 函数的三个知识点:

1. 函数可以赋值给变量，也可以作为另外一个函数的参数和返回值
   ```
    func loveSomeBody(name:String) {
       print("I love \(name)")
    }
     
    var loveSomeBodyFunc:((String) ->Void)?
    ///函数赋值给变量
    loveSomeBodyFunc = loveSomeBody
    loveSomeBodyFunc?("liaoWorking")//I love liaoWorking
    
     ///函数作为参数
     func doSomeThing(things: ((String)-> Void)?) {
         things?("NObody")
     }
     
     doSomeThing(things: loveSomeBodyFunc)///I love NObody

     ///函数作为返回值
     func lovingYou() -> ((String) ->Void)?{
         return loveSomeBody
     }
     
     loveSomeBodyFunc = lovingYou()
   ```

2. 除了func创建函数 {}也可以创建函数，这个叫闭包表达式
   ```
   ///常见的map用法，里面就用到了{}
   /// $0的含义后面再讲，一句话概况就是[闭包里面的默认值]。心急的话可以自己百度一下😆
   [1, 2, 3, 4].map{$0 * 2}
   ```
3. 闭包表达式{}可以嵌套函数
   ```
    var mArray = [3, 1, 2]
    mArray.sort() ///1 2 3
    mArray.sort(by: >)  ///3 2 1
    let animal = ["fish", "dog", "elephant"]
    ///反向比较字符串的大小  我们可以嵌套任意的比较函数  让排序功能更强大！
    let okAnimal = animal.sorted { (lhs, rhs) -> Bool in
        let l = lhs.reversed()
        let r = rhs.reversed()
        /// ⭐️核心方法⭐️ 按顺序比较两个字符串的大小   abc > abb 返回值是一个Bool 
        return l.lexicographicallyPrecedes(r)
    }
    print(okAnimal)
   ```

