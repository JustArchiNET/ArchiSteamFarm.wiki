# 新手上路

如果您是第一次來到這裡，歡迎！ 我們很高興又看到一位對我們的專案感興趣的旅客，但請記住：能力越強，責任越大⸺只要您&#8203;**足夠認真學習如何使用它**&#8203;，ASF就能完成相當多的Steam相關事務。 也對，詳讀Wiki、遵循我們的指南，並深入了解ASF的各種功能，最後將使您掌握目前Steam最強大工具之一的獨特使用技巧。

我們建議您&#8203;**一次只做一件事**&#8203;。 ASF涉及的領域非常廣泛，部分較為簡單，而另一些則相當複雜。 您不需要立即理解或閱讀一切，我們建議您以輕鬆的態度一點一點地來。 放輕鬆，拿杯喜歡的飲料，抽出一個小時進入我們的課堂⸺我們保證它值得。

讓我們從基礎開始：ASF本質上是一款控制台應用程式，這代表它不會生成您經常使用的圖形化介面。 ASF作為一個通用應用程式，主要以服務（常駐程式）的形式執行，而非桌面應用程式。 它的其中一個使用範例為在伺服器設備上執行，而桌面應用程式完全不適合在這個情境下使用。 That considers only the absolute core of the program though, because ASF actually **does** include its own graphical interface - in form of its built-in ASF-ui frontend, but we'll get down to that part in due time - we're just mentioning this right away so you won't panic when seeing black console screen or something.

Once you obtain ASF binary files, the program will require configuration from you, which specifies what exactly you expect for ASF to achieve. You can start the program without configuration, in this case ASF will launch in default settings, allowing you to use e.g. ASF-ui for the initial configuration, but other than that it won't do much without your prior action.

That will do for now, let's start!

---

## 適用於您的作業系統的設定

在一般情形下，這是我們在接下來的幾分鐘內要做的事情：
- We'll install **[.NET prerequisites](#net-prerequisites)**.
- Then we'll download **[latest ASF release](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)** in appropriate OS-specific variant.
- Next we'll extract the archive into new location.
- Then we'll **[configure ASF](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)**.
- And finally, we'll launch ASF and see its magic.

Some of the steps are self-explanatory, other will require more attention from you. Don't worry, we've got you covered.

---

### .NET 需求套件

首要步驟，是確保您的作業系統可以正確地啟動ASF。 You don't need to know that, but ASF is written in C#, based on .NET platform and may require native libraries that are not available on your platform yet. Think of it like DirectX for the 3D games, or engine for starting your car.

Depending on whether you use Windows, Linux or macOS, you will have different requirements. The reference document is **[.NET prerequisites](https://docs.microsoft.com/dotnet/core/install)**, but for the sake of simplicity we've also detailed all needed packages below, so you don't need to read it in full.

若您已安裝並使用了其他第三方軟體，一些（甚至全部）相依性套件已存在於您的作業系統上，是很正常的。 Still, that doesn't need to be the case, so you should run appropriate installer for your OS - without those dependencies ASF won't launch at all, and you'll barely get any useful information for telling you what's wrong.

請注意，您不需要特地為特定作業系統的組建版本做其他任何事情，特別是.NET SDK的安裝或執行環境，因為它們已包含於作業系統套件中。 You need only .NET prerequisites (dependencies) to run .NET runtime included in ASF - so only the things that we specify below, without any other additions.

#### **[Windows](https://docs.microsoft.com/dotnet/core/install/windows)**&#8203;：
- **[&#8203;Microsoft Visual C++可轉散發套件更新](https://learn.microsoft.com/zh-tw/cpp/windows/latest-supported-vc-redist?view=msvc-170#visual-studio-2015-2017-2019-and-2022)**&#8203;（64位元組使用&#8203;**[x64](https://aka.ms/vs/17/release/vc_redist.x64.exe)**&#8203;、32位元組使用&#8203;**[x86](https://aka.ms/vs/17/release/vc_redist.x86.exe)**&#8203;、64位元組ARM使用&#8203;**[arm64](https://aka.ms/vs/17/release/vc_redist.arm64.exe)**&#8203;）
- 強烈建議您，務必確保已安裝所有的Windows更新。 若您尚未啟用自動更新，您最少需要安裝&#8203;**[KB2533623](https://support.microsoft.com/zh-tw/help/2533623/microsoft-security-advisory-insecure-library-loading-could-allow-remot)**&#8203;及&#8203;**[KB2999226](https://support.microsoft.com/zh-tw/help/2999226/update-for-universal-c-runtime-in-windows)**&#8203;，但有可能還需要安裝更多更新。 You don't need to worry about that if your Windows is up-to-date, or at least recent enough.

#### **[Linux](https://docs.microsoft.com/dotnet/core/install/linux)**&#8203;：
套件名稱取決於您使用的Linux發行版本，我們列出了最常見的套件名稱。 您可以使用本機中的套件管理系統，為您的作業系統取得全部套件（例如適用於Debian的&#8203;`apt`&#8203;，或適用於CentOS的&#8203;`yum`&#8203;）。 Those are pretty standard libraries that should be available regardless of what distribution you're using, it's only a matter of finding out how they're called in your environment of choice.

- `ca-certificates`&#8203;（用於建立HTTPS連線的標準可信賴的SSL憑證）
- `libc6`&#8203;（&#8203;`libc`&#8203;）
- `libgcc-s1`&#8203;（&#8203;`libgcc1`&#8203;、&#8203;`libgcc`&#8203;）
- `libicu` (`icu-libs`, latest version for your distribution, for example `libicu76`)
- `libgssapi-krb5-2`&#8203;（&#8203;`libkrb5-3`&#8203;、&#8203;`krb5-libs`&#8203;）
- `libssl3`&#8203;（&#8203;`libssl`&#8203;、&#8203;`openssl-libs`&#8203;，您的發行版本的最新版，且至少為&#8203;`1.1.X`&#8203;版本）
- `libstdc++6`&#8203;（&#8203;`libstdc++`&#8203;，&#8203;`5.0`&#8203;版本或更高）
- `zlib1g`&#8203;（&#8203;`zlib`&#8203;）

上述大多數套件應早已安裝於您的系統中。 For example, the minimal installation of Debian stable usually requires only `libicu76`.

#### **[macOS](https://docs.microsoft.com/dotnet/core/install/macos)**&#8203;：
- You don't need anything specifically, but you should have latest version of macOS installed, at least 12.0+

---

### 下載

既然我們有了所有的相依性套件，那麼接下來就是下載&#8203;**[ASF最新版本](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)**&#8203;。 ASF有許多變體版本可供使用，但您應使用符合您作業系統及其架構的版本套件。 舉例來說，假設您使用&#8203;`64`&#8203;位元&#8203;`Win`&#8203;dows，那麼您需使用&#8203;`ASF-win-x64`&#8203;版本的套件。 欲取得關於可用變體的更多資訊，請參閱&#8203;**[相容性](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility-zh-TW)**&#8203;章節。 ASF is also able to run in the environments that we're not building OS-specific package for, such as **32-bit Windows**, but you'll need **[generic setup](#generic-setup)** for that.

![資源檔案](https://i.imgur.com/Ym2xPE5.png)

下載完成後，請先解壓縮.zip檔至一個資料夾中。 If you require a specific tool for that, **[7-zip](https://www.7-zip.org)** will do, but all standard utilities like built-in Windows extraction or `unzip` from Linux/macOS should work without problems as well.

Be advised to unpack ASF to **its own directory** and not to any existing directory you're already using for something else - that's important. ASF includes auto-updates feature, which replaces its own files, and that will usually delete all old and unrelated files when upgrading, which in turn may lead to you losing anything unrelated you put into the ASF directory. If you have any extra scripts or files that you want to use with ASF, that's not a problem, create a dedicated folder for those, you can always put ASF in one folder deeper.

An example structure could look like this:

```text
C:\ASF (where you put your own things)
    ├── MyNotes.txt (optional)
    ├── AsfMakeMeCoffeeScript.bat (optional)
    ├── (...) (any other files of your choice, optional)
    └── Core (dedicated to ASF only, where you extract the archive)
         ├── ArchiSteamFarm(.exe)
         ├── config
         ├── logs
         ├── plugins
         ├── www
         └── (...)
```

---

### 組態設定

現在只剩最後一步：組態設定。 ASF works with concept of "bots", each bot is usually a single Steam account that you'd like to use inside ASF. You can declare as many bots as you'd like, but for the starter we'll focus on just one of them - usually your main account. ASF also has non-bot configuration files, the most important one is global configuration file, which affects all bots in the instance.

The general rule of thumb is that **if you don't know, or don't understand some setting, you should leave it with its default value, without changing anything**. ASF offers countless ways to configure, customize and tweak almost all of its features, but like mentioned above, trying to understand it right off the bat is a rabbit hole that may quickly drag you into severe confusion, if not **[straight into the abyss](https://www.youtube.com/watch?v=KK3KXAECte4)**. Instead, we recommend to have a working example first, and only then start digging into additional options, with the help of **[configuration](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** page on the wiki, while changing **one thing at a time**.

ASF configuration can be done in several ways - through our built-in ASF-ui frontend, a standalone web config generator, or manually. 這在&#8203;**[組態設定](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-zh-TW)**&#8203;章節中有深入的解釋，若您想要取得更多詳細資訊，請參閱此部分。 We'll use standalone web config generator as a starting point, because it works even if for some reason ASF-ui fails to start or work correctly.

Navigate to our **[web config generator](https://justarchinet.github.io/ASF-WebConfigGenerator)** page with your favourite browser. We recommend Chrome or Firefox, but it should not matter as long as your browser works for everything else.

開啟頁面後，切換到「Bot」分頁。 您應該會看見類似於下圖的頁面：

![Bot 分頁](https://i.imgur.com/aF3k8Rg.png)

如果您剛剛下載的ASF版本低於設定檔生成器的預設值，只需在下拉式選單中選擇您的ASF版本。 This can (rarely) happen, as the config generator can be used for generating configs to newer (pre-release) ASF versions that weren't marked as stable yet. You've downloaded latest stable release of ASF that is verified to work reliably, so it might be a bit older than the absolute cutting edge version, which is totally not suitable for the first-time use.

Start from **putting name for your bot** into the field highlighted as red, called `Name`. 您可以使用任何名稱，例如您的暱稱、帳號名稱、一串數字或是任何其他文字。 其中只有一個您無法使用的名稱，&#8203;`ASF`&#8203;，因為這個關鍵字是為全域設定檔保留的。 除此之外，Bot的名稱不能以一個點作為開頭（ASF會略過那些檔案）。 We also recommend that you avoid using spaces, you can use `_` as a word separator if needed - not a strict requirement, but you'll have hard time using ASF commands otherwise.

Bot name decided? Great, in the next step, **change `Enabled` switch to be on**, that one defines whether your bot is supposed to be started by ASF automatically after launch (of the program). Not doing that will cause ASF to state that your bot is disabled in the configuration file, and it'll wait for your input to start it, which is not what we want to be doing in this example.

Now, there are two sensitive properties coming up next: `SteamLogin` and `SteamPassword`. You can make another decision here - either you can put your Steam login details in those two properties, or you can decide against doing that, leaving them empty.

ASF需要您的登入憑證，因為它是透過內建的Steam用戶端來實現的，且需要跟您自己使用的用戶端相同的登入資訊。 Your login credentials are not saved anywhere but on your PC in ASF `config` directory only (once you download the generated config). Our web config generator is client-based application which means that everything you're doing inside our standalone web config-generator website is running locally in your browser to generate valid ASF configs, without details you're inputting ever leaving your PC in the first place, so there is no need to worry about any possible sensitive data leak. Still, if you for whatever reason don't want to put your credentials there, we understand that, and you can put them manually later in generated files, or omit them entirely and operate without them.

If you decided to input your credentials, ASF will be able to automatically log in during startup, which together with optional 2FA will effectively allow you to just double-click the program to run everything. If you decided to omit them, then ASF will **ask you** to input those details when needed - that approach won't save them anywhere, but naturally ASF won't be able to operate without your help. It's up to you which way you prefer more, and you can also find additional information in **[configuration](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** section, as usual.

As a side note, you can also decide to leave just one field empty, such as `SteamPassword`. ASF will then be able to use your login automatically, but will still ask for password if needed (similar to Steam Client). If by any chance you're using 4-digit parental pin to unlock your account, we also recommend to put it inside `SteamParentalPin` box, although also in this case you can just leave this empty, and instead observe how weak that protection is, because ASF can also "crack" it itself within mere seconds after logging in. Oops.

After following with everything above, so once again, **bot name**, **enabled switch**, and **login credentials** , your web page will now look similar to the one below:

![Bot 分頁 2](https://i.imgur.com/yf54Ouc.png)

現在您可以點擊「下載」按鈕，設定檔生成器會生成一個名為您剛才輸入的名稱的&#8203;`.json`&#8203;檔。 Save that file into `config` directory which is located in the folder inside which you've extracted the zip file in the previous step.

恭喜！ 您剛剛完成了最基本的ASF Bot組態設定。 There's a lot more to discover, but for now this is everything that you need.

---

### 執行 ASF

I know you've been waiting for this moment, and we can't hold you longer, as you're now ready to launch the program for the first time. 只需雙擊ASF資料夾中的&#8203;`ArchiSteamFarm`&#8203;二進制執行檔即可。 您也可以使用控制台來開啟它。

Now would be a good time to review our **[remote communication](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Remote-communication)** section if you're concerned about stuff that ASF is programmed to do, especially actions that it'll take in your name, such as joining our Steam group by default. You can always disable selected functionalities later on if you won't like them, ASF simply comes with sensible defaults, and we had to make some decision about general use that applies to the majority of our userbase, as well as our own view on the program in its principle.

Assuming everything went well, which mostly considers installing all required dependencies in the first step, and configuring ASF in the third one, ASF should launch properly, discover your first bot, and attempt to log in:

![ASF](https://i.imgur.com/u5hrSFz.png)

ASF will most likely still require one more detail from you - 2FA to access the account (unless you disabled SteamGuard completely, then no). Simply follow the instructions on the screen, you can provide code from authenticator/e-mail, or accept the confirmation in the mobile app.

Something went wrong?

#### ASF doesn't start at all, no console window

Either you're missing .NET prerequisites, or you've downloaded incorrect variant of ASF for your machine. If you don't know what's wrong, check our **[FAQ](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/FAQ#asf-doesnt-start-the-program-window-closes-immediately)** for a possible way to find out exact problem, and if you're still stuck, reach for our **[support](https://github.com/JustArchiNET/ArchiSteamFarm/blob/main/.github/SUPPORT.md)**.

#### No bots defined

You didn't put generated config into the `config` directory. Some other common mistakes in this step might include manually changing extension from `.json` e.g. to `.txt`, and some operating systems (like Windows) like to hide common extensions by default, so ensure your file is in appropriate place and also with appropriate name.

#### Not starting this bot because it's disabled in configuration file

You forgot to flip the `Enabled` switch which tells ASF to start your bot automatically. Unless that was your intention of course, but then you should already know how to execute commands, simply `start` your bot after that message.

#### All good?

After passing through initial login gate, assuming your details are correct, you'll successfully log in, and ASF will start farming using default settings that you didn't touch as of now:

![ASF 2](https://i.imgur.com/Cb7DBl4.png)

這代表ASF現在已成功地在您的帳號上運作，您可以將程式最小化，然後去做其他事情。 Go ahead, you deserved it, maybe refill that drink of your choice at least!

Farming cards is a subject for another lengthy article like this, but in principle: after enough of time (depending on **[performance](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance)**), you'll see Steam trading cards slowly being dropped. Of course, for that to happen you must have valid games to farm, showing as "you can get X more card drops from playing this game" on your **[badges page](https://steamcommunity.com/my/badges)** - if there are no games to farm, then ASF will state that there is nothing to do, as stated in our **[FAQ](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/FAQ#what-is-asf)**, which answers the most common question people have at this point, wondering why despite owning whopping 14 games on their account, ASF claims there's nothing to do - no, it's not a bug.

我們最基本的新手上路指南到此結束。 Like in every RPG game, you've finished the tutorial, and we're leaving you whole ASF world to explore now. For example you can now decide whether you want to configure ASF further, or let it do its job in default settings. We'll cover a few more basic details if you'd like to read a bit more, then leave you entire wiki for discovery.

---

### 延伸設定

#### 同時掛卡多個帳號

ASF支援一個帳號以上的同時掛卡，這也是它的主要功能。 您可以透過生成更多Bot設定檔來增加更多帳號，方法跟您幾分鐘前產生的第一個設定檔完全相同。 您只需要確保兩件事：

- Unique bot name, if you already have your first bot named `MainAccount`, you can't have another one with the same name.
- Valid login details, such as `SteamLogin`, `SteamPassword` and `SteamParentalCode` (if you've decided to fill them)

也就是說，就是再次回到組態設定的部分，然後做完全一樣的事情，只不過這次要填入您第二或是第三個帳號的資訊。 Remember to use unique names for all of your bots, to not overwrite existing configs.

---

#### 修改設定

In our standalone web config-generator, you change existing settings in exactly the same way - by generating a new config file. Click on "toggle advanced settings" and see what is there for you to discover. In this example, we'll change `CustomGamePlayedWhileFarming` setting, which allows you to set custom name being displayed when ASF is farming, instead of showing actual game.

Let's analyze this a bit first. If you run ASF and start farming, in default settings you'll see that your Steam account is in-game now:

![Steam](https://i.imgur.com/1VCDrGC.png)

That makes sense, after all ASF just told the Steam platform that we're playing the game, we need cards from it, right? But hey, we can customize this! Toggle advanced settings if you haven't done in yet, then find `CustomGamePlayedWhileFarming`. Simply put any custom text that you want to display there, such as "Idling cards":

![Bot 分頁 3](https://i.imgur.com/gHqdEqb.png)

現在跟之前一樣下載新的設定檔，然後用新的設定檔&#8203;**取代**&#8203;舊的。 You can also delete your old config file and put the new one in its place of course.

ASF is pretty smart and it'll notice that you've changed the config, which it should automatically pick up and apply, without a program restart. If by any chance that didn't happen, you can simply restart the program to ensure your new config is picked up. After doing that, you should notice that ASF now displays your custom text in the previous place:

![Steam 2](https://i.imgur.com/vZg0G8P.png)

這證明了您已成功修改您的設定。 您也可以使用相同的方式來修改ASF全域屬性，切換至「ASF」分頁，下載生成出來的&#8203;`ASF.json`&#8203;設定檔，並放到&#8203;`config`&#8203;資料夾中。

使用我們的ASF-ui前端，可以更輕鬆地編輯您的ASF設定，我們在接下來會有更深入的說明。

---

#### 使用 ASF-ui

As we mentioned before, ASF is a console app and doesn't launch a graphical user interface by default. 但是，我們也積極開發使用IPC介面的&#8203;**[ASF-ui](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/IPC-zh-TW#ASF-ui)**&#8203;前端，它能夠存取各種ASF功能，是個非常方便的使用者友好方式。

In order to use ASF-ui, you need to have `IPC` enabled, which is the default option, so unless you manually disabled it, it's already active. 啟動ASF之後，您應該能夠看到它自動成功開啟IPC介面的訊息：

![IPC](https://i.imgur.com/ZmkO8pk.png)

IPC, in a nutshell, is built-in ASF's web server that starts locally on your machine, allowing you to interact with it using your favourite web browser. Assuming that it started correctly, you can access ASF's IPC interface by clicking **[this](http://localhost:1242)** link, as long as ASF is running, from the same machine. 您可以使用ASF-ui來進行各種操作，例如直接編輯設定檔，或是傳送&#8203;**[指令](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands-zh-TW)**&#8203;。 您可以隨意瀏覽它，來發現ASF-ui的全部功能。

![ASF-ui](https://raw.githubusercontent.com/JustArchiNET/ASF-ui/main/.github/previews/bots.png)

---

### 總結

您已成功設定了ASF，讓它使用您的Steam帳號，並依據您的喜好進行了客製化。 If you followed our entire guide, then you also managed to tweak ASF through our ASF-ui interface and started discovering its functionality. This concludes our tutorial, but we're leaving you with some additional pointers to stuff that you may be interested in, "side quests", if you insist:

- Our **[configuration](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** section will explain to you  what **all** those different settings you've seen actually do, and what else ASF can offer to you. Just remember to hydrate properly while reading, you've been warned.
- If you've stumbled upon some issue or you have some generic question, consider our **[FAQ](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/FAQ)**, which should cover all, or at least a vast majority of questions and issues that you may have.
- 如果您想了解關於ASF的一切資訊，及它如何讓您的掛卡事半功倍，請閱讀&#8203;**[ASF Wiki](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Home-zh-TW)**&#8203;的剩餘部分。
- And finally, if you found out our program to be useful for you and you appreciate the massive amount of work that was put into it, you can also consider a small **[donation](https://github.com/JustArchiNET/ArchiSteamFarm?tab=readme-ov-file#donate)** to our cause. ASF is labor of love, we've been working hard in our free time for the last 10+ years to make this experience possible for you, and we're very proud of it. In any case, have lots of fun!

---

## 安裝 Generic 版本套件

This appendix is for advanced users that want to set up ASF to run in **[generic](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility#generic)** variant. While being more troublesome in usage than **[OS-specific variants](#os-specific-setup)**, it also comes with additional benefits.

You want to use `generic` variant mainly when:
- You're using OS that we don't build OS-specific package for (such as 32-bit Windows)
- You already have .NET Runtime/SDK, or want to install and use one
- You want to minimize ASF structure size and memory footprint by handling runtime requirements yourself
- You want to use a custom **[plugin](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Plugins)** which requires a `generic` setup of ASF to run properly (due to missing native dependencies)

Of course, you can use it also in any other scenario you want, but the above make the most sense.

However, keep in mind that generic setup comes with a twist - **you** are in charge of .NET runtime in this case. This means that if your .NET SDK (runtime) is unavailable, outdated, or broken, ASF simply won't work. This is why we totally don't recommend this setup for casual users, since you now need to ensure that your .NET SDK (runtime) matches ASF requirements and can run ASF, as opposed to **us** ensuring that our .NET runtime bundled with ASF can do so.

For `generic` package, you can follow entire OS-specific guide above, with only two small changes. In addition to installing .NET prerequisites, you also want to install .NET SDK, and instead of downloading and having OS-specific `ArchiSteamFarm(.exe)` executable file, you'll now download and have a generic `ArchiSteamFarm.dll` binary only. 而其他步驟都是完全相同的。

增加了額外步驟之後：
- 安裝&#8203;**[.NET需求套件](#net-需求套件)**&#8203;。
- 安裝適合您的作業系統的&#8203;**[.NET SDK](https://www.microsoft.com/net/download)**&#8203;（或至少安裝ASP.NET Core及.NET執行環境）。 大部分情形下您會需要一個安裝程式。 如果您不知道要安裝.NET Core的哪一個版本，請參閱&#8203;**[執行環境需求](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility-zh-TW#執行環境需求)**&#8203;。
- 在&#8203;**[ASF發布頁面](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)**&#8203;下載&#8203;`Generic`&#8203;版本變體。
- 將壓縮檔解壓縮至一個新資料夾中。
- **[Configure ASF](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)**, in exactly the same way as described above.
- 透過輔助腳本或是手動在Shell中執行&#8203;`dotnet /路徑/至/ArchiSteamFarm.dll`&#8203;指令來啟動ASF。

Generic variant of ASF does not have machine-specific binary, after all it's called `generic` for a reason - it's platform-agnostic build that can work everywhere.

This is why we've bundled it with helper scripts (such as `ArchiSteamFarm.cmd` for Windows and `ArchiSteamFarm.sh` for Linux/macOS), which are located next to `ArchiSteamFarm.dll` binary. You can use those if you don't want to execute `dotnet` command manually.

Obviously, helper scripts won't work if you didn't install .NET SDK and you don't have `dotnet` executable available in your `PATH`. They're also entirely optional to use, you can always `dotnet /path/to/ArchiSteamFarm.dll` manually if you'd like to, as under the hood with some extra tweaks, that's exactly what those scripts are doing anyway.