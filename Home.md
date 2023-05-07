欢迎来到LLC维基！
LLC stands for Localize Limbus Company.

在这里，您可以找到我们收集的关于风格、翻译以及工作流程的信息。

**请您先阅读本页内容后，使用右侧的边栏导航到您要去的地方。**
> 为了让珍贵的东西不被忘记，这将是记载并收集我们的思考、思想和智慧的地方。
# 整体策略
## 选取你参考的语言
- 三种语言：
  - 英语：英文本地化质量较好，但很可惜英文的本地化是针对英语使用者的本地化，因此其对中文译者的参考价值下降。并且，因英语和韩语原文不属于同一语系，其句式会有较多变化。
  - 日语：韩语以外最贴近韩语原文的翻译。~有人觉得这算是摆烂~ 但因此其具备一定参考价值。
  - 韩语：原文强权。但不是每个人都会韩语。
- 如果你是某一语言的单一翻译，使用翻译服务理解其他语言以帮助你更好的翻译是被容忍且**推荐**的。
- 另外，你应该积极参考其他人的意见。在陷入僵局时**尤其应该参考组内韩翻的意见**。
## 学会沟通
- 很可惜，QQ不算是一个优秀的社交软件。诚然，零协会在过去已经成长了相当多，以至于我们的瓶颈终于来到了QQ的沟通效率。
- 斩打突的成员**应该**使用更加高效、信息密度更高的KOOK进行讨论。但此外，我们仍然保持QQ内的交流。
- 摘取沟通和理解的果实。截图+附上你的意见+发到群里，往往能激起充分的讨论。你可以从中学习，并让其他人帮助你形成一个最好的翻译。
# 使用Paratranz
首先你需要知道，Paratranz能且**仅能**通过GitHub账户登录。不过，除首次登录需要和GitHub链接畅通以外，之后自动登录时**无需**加速GitHub。
## 设置易读昵称
请记得在**GitHub主页**设置一个让我们可以根据**QQ群内**昵称辩**认出你**的昵称。

[点此跳转到你的GitHub个人信息页面](https://github.com/settings/profile)。在“**Name**”一栏设置你的可见名称，这个名称**区别于**你注册时使用的用户名，也无需担心是否与他人重复。

你在GitHub中设置好昵称后，你的昵称将被**同步**至Paratranz，这样大家就能认出你了。
## 善用术语
![FOLUE092P3KG @6J6_JD342](https://github.com/LocalizeLimbusCompany/LocalizeLimbusCompany/assets/128023427/7218df9a-6738-4f41-ad96-6e08afc90254)
- 将鼠标悬浮在具有双横线的原文上，可以检查对应的术语。
- 选取右侧“术语”栏，查看条目涉及到的所有术语
- 注意到这里的**术语错误的匹配到了“箱李”**。韩文**偶有重复情况**，请务必根据**原文意义**判断术语可用性并形成你的最终翻译。
## 善用注释
切到注释栏目，输入并发送。所有成员**均会**得到提醒。**添加注释是提醒别人来帮助你的好办法**。此外，请积极在群内提问。
![image](https://github.com/LocalizeLimbusCompany/LocalizeLimbusCompany/assets/128023427/06c74089-c47f-43dd-8384-84f0ed112b71)
## 两次校对
有权限的人点击审核按钮会将当前词条标记为"已检查"，这意味着该词条进行了"一次校对"
另一个有权限的人再次点击拥有"已检查"标记的词条的审核按钮会将此词条标记为"已审核"，这意味着该词条进行了"二次校对"
- 校对无法对自己校对的词条标记为二次校对
- 管理可以在 [文件-管理文件-词条管理](https://paratranz.cn/projects/6860/settings/strings) 中强制标记词条
- 校对最好不要把自己翻译的词条标记为已检查
# 模组信息
模组由多个组件构成，参见[曾小皮的详细教程](https://www.bilibili.com/read/cv23668184)，向你介绍我们模组的最纯粹、最高贵、最优雅的**手动**安装方法。
## 组件
- 安装环境：[.NET 6.0 SDK](https://dotnet.microsoft.com/zh-cn/download/dotnet/thank-you/sdk-6.0.406-windows-x64-installer)
- 客制化模组框架：[MelonLoader-LLC](https://github.com/LocalizeLimbusCompany/MelonLoader-LLC)
- 模组本体：[LocalizeLimbusCompany](https://github.com/LocalizeLimbusCompany/LocalizeLimbusCompany)
- 字库：[LLC_ChineseFontAsset](https://github.com/LocalizeLimbusCompany/LLC_ChineseFontAsset)
  - > ![image](https://github.com/LocalizeLimbusCompany/LocalizeLimbusCompany/assets/128023427/749258ef-4e03-4dbb-9b97-86ddb80f19e9)
## 或者选用模组自动安装工具箱 [LLC_MOD_Toolbox](https://github.com/LocalizeLimbusCompany/LLC_MOD_Toolbox)
# LLC的工作流程
```mermaid
graph TB
  subgraph "翻译工作"
  RTCL["获得更新文本<br>(使用RunTimeCreateLocalize)"]
  RTCL-->Para[更新文本同步<br>GitHub/ParaTranz]
  Para-->Para1[粗略翻译]
  Para-->Para2[名词命名]
  Para2-->Para3[剧情翻译]
  Para1-->Para3
  end
  subgraph "校对工作"
  Para4[校对]
  Para4-->GitHub[Para工作内容同步至Git]
  GitHub-->GitHub1[测试]
  GitHub1-.内部调优.->Para4
  GitHub1-->Release[新版本]
  end
  翻译工作-->校对工作
```