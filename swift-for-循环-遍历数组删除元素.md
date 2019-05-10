```
        var array = ["1","2","3","4","5","6"]
        for item in array {
         if  let index = array.index(of: item)) {
                if item == "1" {
                    array.removeAtIndex(index)
                }
                if item == "5" {
                    array.removeAtIndex(index)
                }
            }
        }
        print(array)
```