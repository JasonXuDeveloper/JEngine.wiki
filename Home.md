欢迎来到JEngine的wiki！
<br>
[English](#Welcome)

### 开发环境

- Unity版本：2019.3.13f1 （请使用该版本及以上）

- U3D工程.net环境： .net 4.x

- 热更工程.net环境： .net 2.0 standard

- 开发系统：MacOS 10.15.5

  > 100%支持Windows

### 如何更新
> 更新的方法有2种，建议第一种
#### 方法一
  - 双击使用项目目录/Packages/Core.unitypackage，导入Unity内资源
    > v0.5.5开始，JEngine完成了代码热更底层和业务层分离，这代表了您可以将自己项目中的适配器、注册委托、JSON转换注册、热更加载后事件等，写入Scripts/Helpers目录中的不同文件。这代表了您可以放心导入该整合包，可以放心替换Init.cs和InitILrt.cs，因为您自己的逻辑已被分离，您只需要确保，导入该整合包的时候，如果您的项目已有Scripts/Helper目录，请勿覆盖导入
  - 覆盖更新UnityProject/HotUpdateScripts/JEngine和UnityProject/HotUpdateScripts/Examples目录
#### 方法二 
  - 覆盖更新UnityProject/Assets/Dependencies，UnityProject/Assets/Scripts/Init.cs，UnityProject/Assets/Scripts/InitILrt.cs，Init场景，手动对比HotUpdateResources的差异
  - 覆盖更新UnityProject/HotUpdateScripts/JEngine和UnityProject/HotUpdateScripts/Examples目录

> 注意，覆盖更新热更工程后，需要重新添加JEngine目录的文件至解决方案

![notice](https://s1.ax1x.com/2020/10/18/0jZToR.png)


### 热更注意事项（By 清行）
[点击阅读](https://github.com/JasonXuDeveloper/JEngine/wiki/热更注意事项)

### 中文文档：
1. 入门教程
  * [开始使用](https://github.com/JasonXuDeveloper/JEngine/wiki/开始使用)
  * [目录结构](https://github.com/JasonXuDeveloper/JEngine/wiki/目录结构)
  * [热更代码](https://github.com/JasonXuDeveloper/JEngine/wiki/热更代码)
  * [代码绑定](https://github.com/JasonXuDeveloper/JEngine/wiki/代码绑定)
  * [开发模式](https://github.com/JasonXuDeveloper/JEngine/wiki/开发模式)
  * [温馨提示](https://github.com/JasonXuDeveloper/JEngine/wiki/温馨提示)
  * [常见问题](https://github.com/JasonXuDeveloper/JEngine/wiki/常见问题)
  * [ILRuntime文档](https://ourpalm.github.io/ILRuntime/public/v1/guide/tutorial.html)
2. 框架功能
  * [基类JBehaviour教程](https://github.com/JasonXuDeveloper/JEngine/wiki/JBehaviour教程)
  * [UI解决方案JUI教程](https://github.com/JasonXuDeveloper/JEngine/wiki/JUI教程)
  * [可绑定数据教程](https://github.com/JasonXuDeveloper/JEngine/wiki/可绑定数据)
  * [资源加载JResource教程](https://github.com/JasonXuDeveloper/JEngine/wiki/JResource教程)
  * [队列解决方案JAction教程](https://github.com/JasonXuDeveloper/JEngine/wiki/JAction教程)
  * [数据持久化JSaver教程](https://github.com/JasonXuDeveloper/JEngine/wiki/JSaver教程)
  * [多语言本地化Localization教程](https://github.com/JasonXuDeveloper/JEngine/wiki/Localization教程)
  * [内存加密结构教程](https://github.com/JasonXuDeveloper/JEngine/wiki/内存加密结构)
  * [热更预制体解决方案教程](https://github.com/JasonXuDeveloper/JEngine/wiki/JPrefab教程)
  * 对象池教程（还在写）
  * [ILRuntime适配器生成](https://github.com/JasonXuDeveloper/JEngine/wiki/ILRuntime适配器生成)
  * [Proto转CS生成](https://github.com/JasonXuDeveloper/JEngine/wiki/Proto转CS生成)
3. 额外插件
  * **Redis可视化管理**，在根目录/Packages/UnityPlugins/Redis.unitypackage
  * [Redis可视化管理使用教程](https://github.com/JasonXuDeveloper/Unity-GUI-Redis)


### 由衷感谢

- Ekson（赞助）
- 程序-华仔（赞助）
- 默默的奶爸（赞助+宣传推广）
- 马三（赞助）
- L-Fone（赞助）
- 清行（文档）


<br><br>

## Welcome
Welcome to the JEngine wiki!

### Development Environment

- Debuging Unity Engine Version: 2019.3.13f1 (Please use at least this version)

- .net Environment: .net 2.0 standard

- Operating System: MacOS 10.15.5

  > Definityly supports windows

### English Document:


### Sincerely Appreciated

- Ekson (Sponsorship)
- 程序-华仔 (Sponsorship)
- 默默的奶爸 (Sponsorship + Promote)
- 马三 (Sponsorship)
- L-Fone (Sponsorship)
- 清行（Documents）