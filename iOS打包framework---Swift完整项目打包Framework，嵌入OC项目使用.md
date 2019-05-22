场景说明：

-之前做的App，使用Swift框架语言，混合编程，内含少部分OC代码。

-需要App整体功能打包成静态库，完整移植到另一个App使用，该App使用OC。

-所以涉及到一个语言互转的处理，以及一些AppDelegate的代码减除变化。

 

## --------------------------------打包篇-------------------------------

 

实现步骤：

### 一、新建 Project - Framework&Library - Cocoa Touch Framework，Next 语言选择Swift