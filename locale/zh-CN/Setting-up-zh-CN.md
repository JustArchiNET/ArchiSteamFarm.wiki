# 安装指南

如果您是第一次访问这里，欢迎！ 我们很高兴看到又一名旅客对我们的项目感兴趣，但能力越大，责任越大——只要您**愿意学习如何使用**，ASF 就有能力做很多与 Steam 有关的任务。 的确，阅读了维基。 遵循我们的指导方针并了解更多关于各种ASF概念的知识将最终奖励您使用到今天为止最强大的Steam工具之一的独特技能。

我们建议您**一次只做一件事**。 零星框架涉及许多不同的方面，其中一些是微不足道的，另一些则可能过于复杂。 你不需要立即理解或阅读一切，我们实际上建议你轻松理解一切。 放松，你自己选择一个饮料。 用一小时的时间潜入我们的讲课——我们可以保证它将很值得你时间。

让我们从基础知识开始 - ASF 是一个原则上的控制台应用。 这意味着它不会自动生成您通常使用的图形接口。 ASF 是通用应用程序，主要作为服务 (daemon)，而不是桌面应用。 它的一个主要用例考虑在服务器机上运行，桌面应用完全不适合使用。 That considers only the absolute core of the program though, because ASF actually **does** include its own graphical interface - in form of its built-in ASF-ui frontend, but we'll get down to that part in due time - we're just mentioning this right away so you won't panic when seeing black console screen or something.

一旦你获取 ASF 二进制文件，程序将需要你进行配置，具体说明你对ASF 的期望是什么。 您可以在没有配置的情况下启动程序，在这种情况下，ASF将在默认设置中启动，允许您使用 e。 。用于初始配置的ASF-ui，但是如果没有您的事先动作，它不会有多大作用。

我们现在就开始这么做了！

---

## 安装操作系统包

通常，我们只需要花费几分钟进行下列操作：
- 安装 **[.NET 依赖项](#net-依赖)**。
- 在 &#8203;**[ASF 发布页面](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)**&#8203;下载适合您操作系统的包。
- 将压缩包解压到一个新文件夹。
- **[配置 ASF](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-zh-CN)**。
- 运行并开始使用 ASF。

一些步骤是不言自明的，其他步骤则需要您稍加注意。 别担心，我们会全程帮助您。

---

### .NET 依赖

第一步是确保您的操作系统至少能够正常运行 ASF。 你不需要知道这一点，但ASF是基于 C#编写的。 ET 平台，可能需要在您的平台上尚不可用的本地库。 想想像3D游戏的 DirectX 或启动您汽车的引擎。

取决于您是否使用Windows，Linux或macOS，您将有不同的要求。 参考文档是 **[。 ET 前提条件](https://docs.microsoft.com/dotnet/core/install)**, 但为了简洁起见，我们也在下面详细列出了所有需要的软件包，所以你不需要全文阅读。

由于您安装的第三方软件，有可能您的操作系统已经满足了一部分（甚至所有）依赖项，这是很正常的。 但情况不一定如此。 所以您应该为您的操作系统运行适当的安装程序 - 如果没有这些依赖，完全不会启动 ASF。 而你几乎得不到任何有用的信息来告诉你什么是错的。

请注意，您不需要为特定操作系统包进行其他准备工作，特别是安装 .NET SDK 或者运行时环境，因为操作系统包中已包含了它们。 您只需要 .NET 前提条件(依赖关系) 运行。 包含在ASF中的ET 运行时间——所以只是我们在下面指定的东西，没有任何其他添加。

#### **[Windows](https://docs.microsoft.com/dotnet/core/install/windows)**：
- **[Microsoft Visual C++ Redistributable Update](https://docs.microsoft.com/cpp/windows/latest-supported-vc-redist?view=msvc-170#visual-studio-2015-2017-2019-and-2022)**（64 位为 **[x64](https://aka.ms/vs/17/release/vc_redist.x64.exe)**，32 位为 **[x86](https://aka.ms/vs/17/release/vc_redist.x86.exe)**，64 位 ARM 为 **[arm64](https://aka.ms/vs/17/release/vc_redist.arm64.exe)**）
- 强烈建议您确保已安装所有 Windows 更新。 如果您未启用自动更新，则至少需要安装 **[KB2533623](https://support.microsoft.com/zh-cn/help/2533623/microsoft-security-advisory-insecure-library-loading-could-allow-remot)** 和 **[KB2999226](https://support.microsoft.com/zh-cn/help/2999226/update-for-universal-c-runtime-in-windows)**，但有可能还需要更多。 如果您的窗口是最新的，或至少是最新的，您不需要担心这一点。

#### **[Linux](https://docs.microsoft.com/dotnet/core/install/linux)**：
根据您所使用的 Linux 发行版的不同，包名可能有所区别，我们会列出最常见的包名。 您可以使用系统自带的包管理器（例如 Debian 的 `apt` 或 CentOS 的 `yum`）来安装这些包。 这些是非常标准的库，无论你使用什么分布，都应该是可用的 这只是一个了解他们是如何在你选择的环境中被调用的问题。

- `ca-certificates`（标准可信 SSL 证书，用于 HTTPS 连接）
- `libc6`（`libc`）
- `libgcc-s1`（`libgcc1`、`libgcc`）
- `libicu`（`icu-libs`，您的发行版上的最新版，例如 `libicu76`）
- `libgssapi-krb5-2`（`libkrb5-3`、`krb5-libs`）
- `libssl3`（`libssl`、`openssl-libs`，您的发行版上的最新版本，并最低为 `1.1.X`）
- `libstdc++6`（`libstdc++`，`5.0` 或更高版本）
- `zlib1g`（`zlib`）

其中的大多数项目应该已经安装在您的系统中了。 例如，Debian 稳定版的最小化安装流程通常仅需要您再手动安装 `libicu76`。

#### **[macOS](https://docs.microsoft.com/dotnet/core/install/macos)**：
- 您不需要安装任何东西，但您应该安装最新版本的 macOS，至少应为 12.0+

---

### 下载

我们已经满足了所有需要的依赖项，下一步就是在 **[ASF 发布页面](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)**&#8203;下载最新版本。 ASF 提供多种不同版本的包，但您需要找到符合您的操作系统和架构的版本。 例如，假如您正在使用 `64` 位的 `Win`dows，就需要下载 `ASF-win-x64` 包。 请阅读&#8203;**[兼容性](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility-zh-CN)**&#8203;章节了解关于不同操作系统版本的详情。 ASF 也可以运行在我们尚未提供官方版本的环境上，例如 **32 位 Windows**，但您需要[**安装 Generic 包**](#安装-generic-包)。

![Assets](https://i.imgur.com/Ym2xPE5.png)

下载之后，首先将 zip 文件解压到一个文件夹中。 If you require a specific tool for that, **[7-zip](https://www.7-zip.org)** will do, but all standard utilities like built-in Windows extraction or `unzip` from Linux/macOS should work without problems as well.

Be advised to unpack ASF to **its own directory** and not to any existing directory you're already using for something else - that's important. ASF 包含自动更新功能，替换自己的文件，升级时通常删除所有旧的和无关的文件。 这反过来可能会导致您丢失任何无关的东西并存入ASF目录。 如果你有任何额外的脚本或文件想要使用 ASF, 这不是一个问题。 为此创建一个专用文件夹，您总是可以将ASF置于一个更深的文件夹中。

示例结构可以看起来像这样：

```text
C:\ASF (放置您自己与 ASF 相关的东西)
    ├── MyNotes.txt (可选)
    ├── AsfMakeMeCoffeeScript.bat (可选)
    ├── (...) (任何您选择放在这里的其他文件，可选)
    └── Core (ASF 自身专用文件夹，也就是您解压压缩包的地方)
         ├── ArchiSteamFarm(.exe)
         ├── config
         ├── logs
         ├── plugins
         ├── www
         └── (...)
```

---

### 配置

现在我们只剩下最后一步，也就是配置。 ASF使用了“机器人”的概念，每个机器人通常都是一个您想要在ASF中使用的单个Steam账户。 您可以声明你喜欢的机器人数量，但是对于起始机，我们只会关注其中的一个——通常是你的主要帐户。 ASF 还有非机器人配置文件，最重要的是全局配置文件，它影响到实例中的所有机器人。

缩略图的一般规则是 **如果您不知道，或者不理解某些设置。 你应该留下它的默认值，而不要改变任何** ASF 提供了无数的配置、自定义和调整其几乎所有功能的方法，但如上文所述。 试图理解它右边是一个兔子洞，它可能会很快将你拖入严重的混乱状态， 如果不是 **[直飞到深渊](https://www.youtube.com/watch?v=KK3KXAECte4)** Instead, we recommend to have a working example first, and only then start digging into additional options, with the help of **[configuration](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** page on the wiki, while changing **one thing at a time**.

ASF 配置可以多种方式进行——通过我们内置的 ASF-ui 前端、独立的 Web 配置生成器或手动进行。 这已经在&#8203;**[配置](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-zh-CN)**&#8203;章节中进行了深入解释，所以如果您想了解详情可以前往阅读。 我们将使用独立的 web 配置生成器作为起点，因为即使由于某些原因，ASF-ui 未能启动或正常工作，它仍然有效。

Navigate to our **[web config generator](https://justarchinet.github.io/ASF-WebConfigGenerator)** page with your favourite browser. 我们推荐使用 Chrome 或 Firefox，但只要您的浏览器能够为所有其他东西服务，它就不会有意义。

打开这个页面后，切换到“机器人”标签。 您应该会看到类似下图的界面：

![Bot tab](https://i.imgur.com/aF3k8Rg.png)

如果您刚刚下载的 ASF 版本早于配置文件生成器的默认版本，只需要在下拉菜单中选择您的 ASF 版本。 这可能(极少发生)，因为配置生成器可以用来生成配置到尚未标记为稳定的 ASF 新版本 您已经下载了最新稳定的 ASF 版本，经过验证可以可靠地工作。 这样它可能比绝对的尖端版本更旧，后者完全不适合首次使用。

从 **开始将您的bot** 的名称放入高亮为红色的字段，叫做 `名称` 您可以随意指定机器人的名字，例如您的昵称、用户名、一个数字或者任何其他内容。 只有一个词是您不能用的，`ASF`，这是为全局配置文件保留的关键字。 除此之外，您的机器人名称不能以一个点号开头（ASF 会忽略这些文件）。 我们还建议您避免使用空格， 如果需要，您可以使用 `_` 作为单词分隔符 - 不是严格的要求。 但你会有很难使用ASF命令的其他时间。

帐号名称决定？ 太好了，在下一步， **更改 `已启用` 切换至**这个定义了你的机器人是否应该在程序启动后自动由ASF启动。 不这样做将导致ASF声明您的机器人在配置文件中被禁用， 并且它将等待您的输入开始，这不是我们想要在这个例子中做的。

现在有两个敏感的属性接下来： `Steam登录` 和 `SteamPassword`。 您可以在这里做出另一个决定 — — 您可以在这两个属性中放置您的 Steam 登录详细信息， 或者你可以决定不这样做，让他们留空。

ASF 需要您的帐户凭据，因为它包含自己的 Steam 客户端实现，需要与官方客户端相同的信息来登录。 Your login credentials are not saved anywhere but on your PC in ASF `config` directory only (once you download the generated config). 我们的 web 配置生成器是基于客户端的应用程序，这意味着您在我们的独立的 Web 配置生成器网站中所做的一切都在您的浏览器中本地运行以生成有效的 ASF 配置， 没有详细信息，您输入的信息就会离开您的电脑，所以没有必要担心任何可能的敏感数据泄漏。 然而，如果你出于任何原因不想把你的凭据放在这里，我们理解， 并且你可以在以后手动将它们放在生成的文件中，或者完全省略它们，然后在没有它们的情况下操作。

如果您决定输入您的凭据，ASF将能够在启动过程中自动登录。 这将与可选的 2FA 一起有效地让您只需双击程序就能运行一切。 If you decided to omit them, then ASF will **ask you** to input those details when needed - that approach won't save them anywhere, but naturally ASF won't be able to operate without your help. 这取决于您选择更多的方式，您也可以像往常一样在 **[配置](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** 部分找到更多信息。

作为一个附带说明，你也可以决定只留一个字段空，如 `SteamPassword`。 ASF然后将能够自动使用您的登录名，但如果需要的话仍然会询问密码(类似于Steam客户端)。 如果您使用4位数的家长引脚来解锁您的帐户， 我们还建议将其放入 `SteamParentalPin` box中。 虽然在这种情况下，你也可以留下这个空，反而注意到这种保护是多么软弱， 因为ASF也可以在登录后仅几秒钟内“崩溃”。 糟糕。

After following with everything above, so once again, **bot name**, **enabled switch**, and **login credentials** , your web page will now look similar to the one below:

![Bot tab 2](https://i.imgur.com/yf54Ouc.png)

现在您可以点击“下载”按钮，配置文件生成器将会根据您输入的名称生成新的 `json` 文件。 将该文件保存到位于您在前一步已经提取了压缩文件的文件夹中的 `配置文件的` 目录。

恭喜您！ 您刚刚完成了最基本的 ASF 机器人配置。 还有更多的东西需要发现，但现在，这是你所需要的。

---

### 运行 ASF

我知道你一直在等待这个时间，我们不能再等你更长时间， 因为你已经准备好了第一次启动程序。 只需要双击 ASF 文件夹内的 `ArchiSteamFarm` 可执行文件。 您也可以在控制台中启动。

Now would be a good time to review our **[remote communication](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Remote-communication)** section if you're concerned about stuff that ASF is programmed to do, especially actions that it'll take in your name, such as joining our Steam group by default. 如果您不喜欢这些功能，您总是可以随时禁用选定的功能，ASF 只需出现合理的默认值， 而且我们不得不就适用于我们大多数用户的一般用途作出一些决定。 以及我们对该方案原则上的看法。

假定一切顺利，主要考虑在第一步安装所有必需的依赖关系。 并在第三个配置ASF，ASF应正确启动，发现您的第一个机器人，并尝试登录：

![ASF](https://i.imgur.com/u5hrSFz.png)

ASF很可能仍然需要您提供更多详细信息——2FA才能访问帐户 (除非您完全禁用Steam卫队，然后不)。 只需遵循屏幕上的指示，您可以提供身份验证器/电子邮件的代码，或接受移动应用程序中的确认。

出错了？

#### ASF 根本没有启动，没有控制台窗口

您要么缺少.NET 前提，要么您已经下载了您机器的 ASF 不正确的变体。 If you don't know what's wrong, check our **[FAQ](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/FAQ#asf-doesnt-start-the-program-window-closes-immediately)** for a possible way to find out exact problem, and if you're still stuck, reach for our **[support](https://github.com/JustArchiNET/ArchiSteamFarm/blob/main/.github/SUPPORT.md)**.

#### 没有定义机器人

You didn't put generated config into the `config` directory. 此步骤中的其他常见错误可能包括手动将扩展从 `.json` 更改为 `xt`和一些操作系统 (如Windows) 默认隐藏常见扩展 请确保您的文件在适当的地点和适当的名称。

#### 因为在配置文件中禁用此机器人未启动

你忘了翻转 `启用的` 开关，这个开关会告诉ASF 自动启动你的机器人。 Unless that was your intention of course, but then you should already know how to execute commands, simply `start` your bot after that message.

#### 所有好吗？

通过初始登录大门后，假定您的详细信息正确，您将成功登录。 和 ASF 将开始使用您目前未触及的默认设置进行耕作：

![ASF 2](https://i.imgur.com/Cb7DBl4.png)

这意味着 ASF 此时已经在您的帐户上正常运作，您可以将这个窗口最小化去做其他事。 继续前进，你应该做的，也许要填写你选择的饮料！

农产品卡是另一个像这样的漫长文章的主题。 但原则上：在足够的时间之后(取决于 **[](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance)**)， 您将会看到Steam交易卡被慢慢掉。 Of course, for that to happen you must have valid games to farm, showing as "you can get X more card drops from playing this game" on your **[badges page](https://steamcommunity.com/my/badges)** - if there are no games to farm, then ASF will state that there is nothing to do, as stated in our **[FAQ](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/FAQ#what-is-asf)**, which answers the most common question people have at this point, wondering why despite owning whopping 14 games on their account, ASF claims there's nothing to do - no, it's not a bug.

这就是我们最基本的安装指南。 像在每个RPG游戏中一样，你已经完成了教程，我们要让你整个ASF世界现在去探索。 例如，您现在可以决定是否要进一步配置 ASF，或者让它在默认设置中执行任务。 如果您想阅读更多的信息，我们会覆盖一些更多的基本信息，然后让整个维基留待您发现。

---

### 进一步配置

#### 同时挂多个帐户

ASF 支持同时挂多个帐户，这也是它的主要功能之一。 您可以通过生成更多机器人配置文件来向 ASF 添加更多帐户，其方法与您之前生成第一个机器人配置完全相同。 您只需要确保两件事：

- 唯一的机器人名字，如果你已经有名为 `MainAccount`的第一个机器人，你就不能有另一个名字相同的机器人。
- 有效登录详情，如 `Steam登录`、 `SteamPassword` 和 `SteamParentalCode` (如果您已决定填写)

换句话说，要添加其他帐户，只需要配置部分从头开始，进行同样的操作。 请记住，您所有的机器人使用唯一的名称，不要覆盖现有的配置。

---

#### 更改设置

在我们单独的 web 配置生成器中，您以完全相同的方式更改现有的设置 - 生成一个新的配置文件。 点击“切换高级设置”并查看您要发现的内容。 In this example, we'll change `CustomGamePlayedWhileFarming` setting, which allows you to set custom name being displayed when ASF is farming, instead of showing actual game.

让我们先分析这一点。 如果您运行 ASF 并开始耕作，在默认设置中，您会看到您的 Steam 帐户现在正在游戏中：

![Steam](https://i.imgur.com/1VCDrGC.png)

在所有ASF刚刚告诉Steam平台我们正在玩游戏后，我们需要卡片，对吗？ 但你好，我们可以定制这个！ 如果您尚未完成切换高级设置，然后找到 `CustomGamePlayedWhileFarming` 简单地说，您想要在这里显示的任何自定义文本，例如“身份证”：

![Bot tab 3](https://i.imgur.com/gHqdEqb.png)

现在，像之前一样下载新的配置文件，然后**覆盖**旧的配置文件。 您也可以删除您旧的配置文件并放置新的配置文件。

ASF 非常智能，它会注意到你已经改变了配置，它应该自动接收到并应用，不需要重启程序。 如果没有发生任何机会，您可以简单地重新启动程序以确保您的新配置被抓取。 在这样做之后，您应该注意到ASF现在在前面的位置显示您的自定义文本：

![Steam 2](https://i.imgur.com/vZg0G8P.png)

这证明您已经成功更改了配置文件。 您也可以用同样的方式更改全局 ASF 属性，只需要切换到“ASF”标签，下载生成的 `ASF.json` 配置文件，将其放到 `config` 文件夹内。

通过我们的 ASF-ui 前端，编辑 ASF 配置文件会更容易，我们将随后解释。

---

#### 使用 ASF-ui

正如我们前面提到的，ASF是一个控制台应用，默认情况下不启动图形用户界面。 然而，我们正在积极开发 IPC 接口的前端 **[ASF-ui](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/IPC-zh-CN#asf-ui)**，它是访问各种 ASF 功能的一种非常简便的、适合用户的方式。

若要使用 ASF-ui, 您需要启用 `IPC` 这是默认选项，所以除非您手动禁用它，否则它已经处于活动状态。 运行 ASF 后，您应该能看到表明 IPC 接口成功启动的确认消息：

![IPC](https://i.imgur.com/ZmkO8pk.png)

简言之，IPC是一个内置的 ASF网页服务器，它从本地启动您的计算机， 允许您使用您最喜欢的网络浏览器与它进行交互。 假定它正确开始，您可以通过点击 **[此](http://localhost:1242)** 链接访问ASF的 IPC 接口， 只要ASF正在同一台机器上运行。 您可以使用 ASF-ui 进行各种操作，例如直接编辑配置文件或发送&#8203;**[命令](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands-zh-CN)**。 您可以随意浏览一下，了解 ASF-ui 的所有功能。

![ASF-ui](https://raw.githubusercontent.com/JustArchiNET/ASF-ui/main/.github/previews/bots.png)

---

### 总结

您已经成功设置好了 ASF，让它管理您的 Steam 帐户，并且您也根据个人喜好对其进行了一定程度的定制。 如果你关注我们的整个指南，那么你也设法通过我们的 ASF-ui 接口调整ASF，并开始发现它的功能。 本教程已经结束，但是如果您坚持：

- 我们的 **[配置](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** 部分将向您解释您所看到的 **所有** 您所看到的那些不同的设置实际做了 和ASF可以向你提供的其他东西。 只需在阅读时记住水合金，您就会受到警告。
- If you've stumbled upon some issue or you have some generic question, consider our **[FAQ](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/FAQ)**, which should cover all, or at least a vast majority of questions and issues that you may have.
- 如果您希望了解 ASF 的一切以及 ASF 如何为您提供帮助，请继续阅读我们的 **[Wiki](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Home-zh-CN)**。
- 最后， 如果你发现我们的方案对你有用，你赞赏它所做的大量工作， 您也可以考虑向我们的事业捐赠一个小的 **[](https://github.com/JustArchiNET/ArchiSteamFarm?tab=readme-ov-file#donate)** ASF是热爱的劳动力，我们在过去10多年里一直在自由的时间里努力工作，使您能够体验到这个经历。 我们对此感到非常自豪。 不管怎样，有很多乐趣！

---

## 安装 Generic 包

本附录适用于想要设置 ASF 的 **[通用](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility#generic)** 变量中运行的高级用户。 虽然比 **[OSS专用变体](#os-specific-setup)**更难使用，但它也带来额外的好处。

您想要使用 `通用` 变式，主要是在以下情况下：
- 您正在使用操作系统，我们不会构建适合操作系统的软件包(例如32位窗口)
- 您已经有 .NET Runtime/SDK，或想要安装和使用一个
- 您想通过处理您自己的运行时间要求来最大限度地减少ASF结构大小和内存足迹
- 您想要使用自定义 **[插件](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Plugins)** 需要一个 `通用的` 设置才能正常运行 (由于缺少本地依赖关系)

当然，你也可以在你想要的任何其他场景中使用它，但以上是最有道理的。

然而，牢记通用设置带有扭曲的 - **在这种情况下，您** 负责.NET 运行时间。 这意味着，如果您的 .NET SDK (运行时间)不可用、过时或损坏，ASF 将无法工作。 这就是为什么我们完全不建议为临时用户设置此设置的原因，因为您现在需要确保您。 ET SDK (运行时间) 匹配ASF 要求，可以运行 ASF，而不是 **我们** 确保我们的 A。 与ASF捆绑的ET 运行时间可以这样做。

对于 `通用` 软件包，您只能按照上面的整个OS专用指南进行两次小改动。 除了安装 .NET 前提条件外，您还想安装 .NET SDK, 而不是下载并安装专用的 `ArchySteamFarm(.)。 xe)` 可执行文件，您现在将下载并拥有一个通用的 `ArchySteamFarm.dll` 只二进制文件。 其他的步骤都是相同的。

添加额外的步骤之后：
- 安装 **[.NET 依赖项](#net-依赖)**。
- 安装适合您操作系统的 **[.NET SDK](https://www.microsoft.com/net/download)**（或至少安装 ASP.NET Core 和 .NET 运行时环境）。 您可能需要使用一个安装器。 如果您不确定应该安装哪个版本，请参考&#8203;**[运行时环境需求](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility-zh-CN#运行时环境需求)**。
- 在 **[ASF 发布页面](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)**&#8203;下载 `generic` 包。
- 将压缩包解压到一个新文件夹。
- **[配置ASF](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)**, 其方式与上面所述完全相同。
- 使用助手脚本或者在 shell 中执行 `dotnet /path/to/ArchiSteamFarm.dll` 启动 ASF。

ASF 的通用变体没有机器特定的二进制； 出于一个原因，它被称为 `通用` 之后——它是一个能够在任何地方工作的平台-鼻子构建。

这就是为什么我们已经把它与助手脚本捆绑在一起(如Windows和 `ArchiSteam农田的 <code>ArchivSteamFarm.cmd` )。 h</code> 用于 Linux/macOS，位于 `ArchivSteamFarm.dll` binary。 如果您不想手动执行 `dotnet` 命令，您可以使用这些命令。

显然，如果你没有安装，帮助程序脚本将无法工作。 ET SDK 和您没有 `dotnet` 可执行文件可在您的 `PATH` 中找到。 They're also entirely optional to use, you can always `dotnet /path/to/ArchiSteamFarm.dll` manually if you'd like to, as under the hood with some extra tweaks, that's exactly what those scripts are doing anyway.