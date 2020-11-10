## ILRuntime适配器生成

> JEngine现已支持自动生成ILRuntime适配器

## 如何使用

1. 在Unity顶部，选择JEngine/ILRuntime/Generator/Cross Bind Adapter

2. 会弹出面板，输入想给适配器分配的命名空间，所在程序名，需要生成适配器的类名
  ![img](https://s1.ax1x.com/2020/11/10/Bqvmo6.png)

3. 点击生成，会自动创建

4. 在Unity工程，Assets/Scripts/Helpers/RegisterCrossBindingAdaptorHelper.cs里，加入适配器注册到```Register(AppDomain appdomain)```方法
```c#
appdomain.RegisterCrossBindingAdaptor(new 你的适配器类());
```

5. **恭喜！成功使用！**
