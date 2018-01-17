本文打算梳理一些cocos提供的API

如文档所述，一个游戏可包含多个场景(Scene)。在文档( http://cocos2d-x.org/docs/cocos2d-x/en/ )里有详细介绍场景之间进行切换的函数(包括调用式切换，即切换后还可以回到原场景；和替换式切换)，此处不再赘述。

从Helloworld项目里的Classes\HelloWorldScene.cpp可以看到，每个场景可以有一个init函数，用来初始化一些元素，如菜单、背景图片等。这些元素很多都是静态的(如果你不想一些动态生成的元素如敌人一开始就出现的话)。也可以不用init，见之后提到的Scene的初始化。

每个元素，其基类是Node。每个Scene会有多个Node作为它的孩子。孩子结点可以组成一棵树，渲染该Scene时，按先序遍历的顺序去依次渲染出每个孩子。渲染顺序很重要，比如人物必须后于背景渲染，否则人物就会被背景遮住。

你可以为每个Scene，或者每个Node，写一个someEventCallBack函数（这个名字可以随便取，但这样命名可读性更好），用来响应各个客观事件(如键盘的某个键按下)。这样就可以实现控制人物移动。

在该Scene或Node初始化时，创建一个listener，再将该listener注册到Director内包含的Dispatcher中。具体操作参考两个地方：
1. http://cocos2d-x.org/docs/cocos2d-x/en/event_dispatcher/registering.html

2. 比较完整的操作过程： https://github.com/chukong/programmers-guide-samples/blob/v3.10/cpp/src/chapter7/Chapter7_1.cpp#L58

看了看代码，Scene的初始化可以用两种方式：
1. 从Scene类的create()函数得到一个Scene对象，再用addChild加各种想要的东西，以及上面提到的加listener与注册listener操作。其中回调函数(callback)用lambda表达式写好而无需在别处定义。整个过程都写在一个独立的create…Scene()函数里。Programmers-guide-sameples这个项目就是这样做的。

2. 继承Scene类，回调函数作为该类的成员函数加入该类；重写init()方法，在init()方法里面做1中的这些事情。我们的helloworld项目就是这样做的。

为Node对象写“回调函数”的例子好像未在文档提供的demo中出现。但我们估计得用到。

以上谈到的基于事件驱动的动作，可以用来使游戏中的一部分动作正确地发生，如人物的控制，按钮的点击。但一些连续发生的动作不能用这种方式保证发生，比如敌人的随机游走，或者跟踪我们的动作。这就用到Node类里的与调度相关的各函数，可以好好看看：
ocos2d\cocos\2d\CCNode.h里的相关函数。
如：void schedule(SEL_SCHEDULE selector, float interval)就可以使得函数selector每过interval时间就发生一次。



