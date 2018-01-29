持续更新。

- 在别的类的某个方法中访问MainRole和Teammate的方法：

    GunnerBase为MainRole和Teammate的基类。可以在GunnerBase类里面定义一个`static vector<GunnerBase*> somevar`。它用来存储当前所有的玩家对象指针。再定义一个static的方法，叫`getInstance()`，返回这个vector。

    在别的类里面就可以用GunnerBase::getInstance()来获取当前玩家的列表了。