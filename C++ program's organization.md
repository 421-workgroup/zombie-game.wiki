# C++程序组织
本文讲的是一般的编程习惯，更多的是经验之谈，当然也肯定有这么做的道理。

- 一个或多个类的定义通常会写在头文件里。它只包含该类的定义与该类成员函数的声明，但不包含该类的实现。该类的实现会写在对应的cpp文件里。

- 为使得项目能够跨平台，一些代码注定得是专用于某个平台的。如Windows下的游戏开始时，加载出一个Windows窗口需要调用Windows提供的API，这些操作显然就与Android下对应的操作不同。而Android下的游戏作为Android APP，其本身也是一个Java应用，只不过它通过NDK调用了用C++写的库。

  但一些代码会与平台无关，它们被独立出来放在一个文件夹里，在本项目里就是在Classes文件夹。

  与平台相关的代码会放在各个平台对应的文件夹里，如`proj.win32`, `proj.android`，在该文件夹内可以找到`main.cpp`。

  对于每个平台，cocos命令行工具已经给我们建好了这个平台的Solution文件。如proj.win32下的zombie.sln，可以生成这个解决方案，即可得到游戏的雏形，helloworld程序。目前我已经在里面加了一个人物。

  理解别人写的大项目中各函数的调用关系的能力很重要，比较方便的方法是找到main函数，在每次关键的调用语句上点右键，点击“转到定义”。如此找下去。

  对于这个项目，重要的调用链是：

  - main.cpp L17: run()
  - zombie\cocos2d\cocos\platform\win32\CCApplication-win32.cpp L87: applicationDidFinishLaunching()
  - zombie\Classes\AppDelegate.cpp L97: HelloWorld::createScene()
  - ... create()
  - zombie\cocos2d\cocos\2d\CCScene.cpp L132: init()
  - zombie\Classes\HelloWorldScene.cpp L19: HelloWorld::init()

  即最终调用到了我们写的HelloWorld::init()，完成该Scene的初始化过程。

  当然以上调用链并没有涉及到由按键触发的位置改变函数等重要内容。其实等看多了，也不用把每个调用过程都弄的那么清楚，因为很多函数的功能在注释或文档里面也写的足够清楚了。当它们写的不够明白时，看源码以及它们之间的调用关系是一个好办法。