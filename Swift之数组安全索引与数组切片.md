### 一、安全的索引集合元素

对一个集合索引进行安全检查是很有必要的，也是经常实用的，最常见的就是对数组和字典索引的安全检查，该部分内容就是类比这Objective-C中的数组索引的安全检查来扩充Swift的数组，从而让你的Swift数组也同样具备对数组安全检查的功能。

1. Objective-C中NSArray对索引的安全扩展

　　下方这段代码是非常简单的，它是对Objective-C中的NSArray做的扩展，该方法位于NSArray相关的延展中。在你的项目中，如果添加了此段延展代码，那么你就可以通过objectAtIndexSafe:方法对数组进行安全的索引。有代码不难看出在定义该函数参数时，我们将index声明为NSUInteger，也就是正整数，这就排除了你对下标传入一个负数。紧接着又对index的合法性进行验证，如果index不在数组有效范围内，那么就返回nil。当你查找的元素不存在时，你返回nil是不会造成程序崩溃的，因为nil的地址是0x0, 这和归零若引用有些类似。

　　当然下方只是NSArray安全扩展其中一个方法，还有许多扩展的安全方法，比如数组的增删改查都可以进行相应的安全扩展，扩展的方式和思路与下方这段简单代码类似，再次就不花过多的篇幅对其进行介绍了。
```
- (id)objectAtIndexSafe:(NSUInteger)index {
    if (index > self.count-1) {
        return nil;
    }
    return [self objectAtIndex:index];
}
```

2.Swift中对Array的安全扩展

　　上面简单的对Objective-C中的安全方法进行了简单的介绍，就算是对Swift相关内容的引子吧，下方将会给出Swift语言中类似的方法。对Swift相关方法介绍时，我会尽量的详细一些，因为毕竟本篇博客主要是关于Swift内容的。接下来将对上面Objective-C中NSArray数组索引安全验证的方法使用Swift语言进行重新。当然重写的内容也是非常容易理解的。

　　　　（1）主要是对subscript方法进行重载，在重载的subscript方法中，对index的范围通过三目运算符进行了安全检查。如果index在0..<count这个半开区间内，那么就返回当前索引的值，如果不在该范围内就返回nil, 下方就是对Array索引的安全检查。
```
extension Array {
    subscript (safe index: Int) -> Element? {
        return (0..<count).contains(index) ? self[index] : nil
    }
}
```

　　　　（2）上面是对Swift中的Array进行了安全索引扩展，接下来就是简单的使用了，下方的代码段是对上面安全扩展函数的测试。首先创建了一个数组testArray, 然后创建了一个索引数组indexs, 然后遍历indexs中的元素值，将其作为testArray的下标，对testArray进行检索。当然检索时，使用的是我们上面定义的safe方法，并且在indexs下标数组中存在非法的下标。在这种情况下，我们来验证一下我们的安全方法。

　　　　上面的延展也可以通过对整个集合类型，也就是CollectionType进行扩展，不过在扩展CollectionType时要对Index使用where子句进行限制，使Index必须符合Comparable协议，具体实现如下所示，不过下面的方法比较少用，因为一般是数组存在越界的情况，因为在字典中，如果你对一个不存在的键进行值的索引，会返回nil值，而不会崩溃。但是在数组中，你对不存在的index进行索引，就会抛出错误。下方是另一种处理方式，不过该方式用的比较少。

　　　　实现下方延展后，同样可以在数组中使用safe方法。
```
        extension Collection where Index: Comparable {
            subscript (safe index: Index) -> Element? {
                guard startIndex <= index && index < endIndex else {
                    return nil
                }
                return self[index]
            }
        }

        let testArray = [10, 20, 30, 23, 45, 80]
        print(testArray[safe:100])
```

### 二、 数组多个索引的延展实现

在这个将要实现的延展中，我们对Array进行了扩展，在延展中对subscript方法进行重载，使其可以接受多个下标，并且对多个下标对应的值进行索引，并把索引结果组成数组。在subscript方法中通过get方法获取索引相应的值，通过set方法为相应的索引值进行设置。下方代码段就是该延展的实现：　　
```
extension Array {
    subscript(i1: Int, i2: Int, rest: Int...) -> [Element] {
        //通过实现get方法，获取数组中相应的值
        get {
            var result: [Element] = [self[i1], self[i2]]
            for index in rest {
                result.append(self[index])
            }
            return result
        }
        
        //通过set方法，对数组相应的索引进行设置
        set (values) {
            for (index, value) in zip([i1, i2] + rest, values) {
                self[index] = value
            }
        }
    }
}
```

　　　　在上述延展的实现中，并没有多少困难的地方。在subs两个cript函数中，使用的是可变参数，subscript函数参数的个数是两个以上（包括两个）。然后就是通过zip()函数以及对zip()函数返回的结果集进行遍历，从而对多个下标索引进行值的设置。经过上述延展，我们就可以通过多个索引对数组进行操作了。上述延展的使用方式如下：　
```
        var multipleIndexArray = [10, 30, 60, 20, 50, 60]
        // 通过多个索引一次性获取数组的多个值
        multipleIndexArray[1, 2, 4, 5]
```


