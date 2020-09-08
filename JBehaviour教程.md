## JBehaviour

> JEngine现已支持基于MonoBehaviour，却**更强大**的基类
>
> 为什么使用JBehaviour？
>
> - 更简单的周期处理
> - 少量代码，更强功能，API丰富
> - 以异步代替Update，节约开销

<img src="https://s1.ax1x.com/2020/07/19/URW5mn.png" alt="JBehaviour" style="zoom:50%;" />



1. 在您的热更工程里，引入以下命名空间：

   Add import at the top:

   ```c#
   using JEngine.LifeCycle;
   ```

2. 继承**JBehaviour**

   ```c#
   namespace HotUpdateScripts
   {
       public class Sample : JBehaviour
       {
       	//ToDo
       }
   }
   ```

3. **JBehaviour**有四个可overrdie方法

   - Init => 当类被添加到GameObject
   - Run => Init之后
   - Loop => 频率循环事件
   - End => 当脚本被销毁

4. Demo示例（包含90%以上的API使用）：

   ```c#
   using System;
   using JEngine.Core;
   using JEngine.LifeCycle;
   
   namespace JEngine.Examples
   {
       public class JBehaviourExample : JBehaviour
       {
           private int i;
   
           public override void Init()
           {
               Log.Print("JBehaviour has been created!");
           }
   
           public override void Run()
           {
               Log.Print("JBehaviour is running!");
               //Change the frequency of loop
               FrameMode = false;//Don't loop in frame
               Frequency = 1000;//Run every 1000 milliseconds
   
               i = 1;
   
               Destroy(this.gameObject, 10);
           }
   
           public override void Loop()
           {
               Log.Print("Hello JBehaviour * " + i + " times!");
               i++;
           }
   
           public override void End()
           {
               Log.Print("I have been destroyed!");
           }
       }
   }
   
   ```

5. 显而易见，在**Run**方法中，分配了**frame和frequency**数值，这两个数值影响**loop**方法。

   - FrameMode: **bool**，如果为true，**帧循环**；反之，**毫秒循环** 
   - Frequency: **int**，代表循环的**间隔时间**，代表毫秒或帧数

> 下一篇，[UI解决方案JUI教程](https://github.com/JasonXuDeveloper/JEngine/wiki/JUI教程)