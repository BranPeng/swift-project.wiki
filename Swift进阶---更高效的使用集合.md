集合是极大简化我们工作效率的一种类型，我们可以通过它存储同类型的多条数据(Array)；可以存储同类型且唯一的多条数据(Set)；也可以存储多条键值对(Dictionary)。学会高效的使用集合，不仅可以提高我们代码的性能，还可以极大地节约我们的开发时间。

下面，让我们开始吧！

### 获取集合的元素

**获取第一个元素**

在日常开发中，我们会经常获取数组的元素，那么我们应该如何获取集合的第一个元素呢？

可以通过以下三种方式：

通过下标：arr[0]

通过index：arr[arr.startIndex]

通过调用： first

通过下标：我们只能应用于 Array ，对于 Set 或者 Dictionary 是不能用的，而且如果数组为空会 crash。

通过index：可以应用于 Array 、 Set 、 Dictionary 。但数组为空也会 crash。

通过 first ：可以应用于 Array 、 Set 、 Dictionary 。而且它返回的是一个可选值，如果集合为空不会 crash。

结论：通过上面的对比，我们知道应该使用 first 来安全的获取第一个元素。

```
let nums = Array(1...10)

if let first = nums.first 
{
  print(first)
}

// 因为 Set 和Dictionary 是无序的，所以打印的第一个元素只是本次存储空间第一个位置的元素，多次运行结果会不一致。
let set: Set = [1,2,3,4]

if let first = set.first 
{
  print(first)
}

let dict = ["name": "fzh", "age": "18"]

if let first = dict.first 
{
  print(first)
}
```

说完了安全的获取第一个元素，下面我们来看一下如何获取第二个元素(放心，不会有如何获取第三个元素啦)。

**获取第二个元素**

首先，下标的方式是肯定不行的，我们来看使用 index 的方式如何获取集合的第二个元素：

```
extension Collection {
    var second: Element? {
        //集合是否为空
        guard self.startIndex != self.endIndex else { return nil}
        //获取第二个元素的index
        let index = self.index(after: self.startIndex)
        //index 是否有效
        guard index != self.endIndex else { return nil }
        //返回第二个元素
        return self[index]
    }
}
```

可以看出，上面的代码看着还是比较多的。这种情况下，我们可能会想到标准库是否有 second 属性？但是很抱歉，没有。那么我们有简化上面的代码的方式吗？这个是可以有的。我们可以通过切片(Slice)的方式来获取。

```
extension Collection {
    var second: Element? {
      // dropFirst()：丢掉第一个元素 生成一个切片；再访问切片的第一个元素，也就是 second 了
      return self.dropFirst().first
    }
}
```

![](https://github.com/BranPeng/swift-project/blob/master/images/slice)