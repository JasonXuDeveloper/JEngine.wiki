## Localization

> JEngine现已支持多语言本地化
>
> Localization能干什么？
>
> - 切换语言
> - 获取不同语言的字符串
> - 缓存语言到本地，下次运行直接使用缓存语言
> - 绑定到Text上，自动切换文本


### APIs


- ```c#
  ChangeLanguage(string lang)
  ```


- ```c#
  GetString(string key)
  ```


## 如何使用

1. 在您的热更工程里，引入以下命名空间

   ```c#
   using JEngine.Core;
   ```

2. 获取字符串

   ```c#
   string val = Localization.GetString("key");
   ```

3. 切换语言

   ```c#
   Localization.ChangeLanguage("en-us");
   ```

4. Text绑定多语言

   给GameObject添加LocalizedText，输入key即可

5. 配置多语言

   打开HotUpdateResources/TextAsset/Localization.csv即可

> 下一篇，[数据持久化JSaver教程](https://github.com/JasonXuDeveloper/JEngine/wiki/JSaver教程)