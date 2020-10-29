# 1.1 引擎层入口
## 1.1.1 脚本
EntryPoint.h
### 1.1.2 注释
初始化日志，启动引擎。
### 1.1.3 C++语法

1. 
#ifdef  HZ_PLATFORM_WINDOWS<br>
...<br>
#endif<br>
平台判断宏，写在 属性(解决方案)—>C/C++—>预处理器—>预处理器定义，相当于在所有工程文件上都写上#define HZ_PLATFORM_WINDOWS。<br>
扩展学习：<br>
https://blog.csdn.net/qq_32378713/article/details/79257324<br>
#ifdef/#endif/#define<br>
https://www.cnblogs.com/zi-xing/p/4550246.html<br>

2. 
extern ...<br>
可以置于变量或者函数前，以标示变量或者函数的定义在别的文件中，提示编译器遇到此变量和函数时在其他模块中寻找其定义。此外extern也可用来进行链接指定。<br>
extern Hazel::Application* Hazel::CreateApplication();函数声明，如果函数的声明中带有关键字extern，仅仅是暗示这个函数可能在别的源文件里定义，没有其它作用。即下述两个函数声明没有明显的区别：<br>
extern int f(); 和int f();<br>
当然，这样的用处还是有的，就是在程序中取代include “*.h”来声明函数。<br>
扩展学习：<br>
https://www.cnblogs.com/yc_sunniwell/archive/2010/07/14/1777431.html<br>

3. 
auto ...<br>
在之前的 C++ 版本中，auto 关键字用来指明变量的存储类型，它和 static 关键字是相对的。auto 表示变量是自动存储的，这也是编译器的默认规则，所以写不写都一样，一般我们也不写，这使得 auto 关键字的存在变得非常鸡肋。<br>
C++11 赋予 auto 关键字新的含义，使用它来做自动类型推导。也就是说，使用了 auto 关键字以后，编译器会在编译期间自动推导出变量的类型，这样我们就不用手动指明变量的数据类型了。<br>
扩展学习：<br>
http://c.biancheng.net/view/6984.html<br>