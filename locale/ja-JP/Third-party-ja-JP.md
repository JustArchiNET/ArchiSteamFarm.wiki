# サードパーティー

このセクションには、ASFと一緒に使用するために排他的に(または主に)書かれたさまざまなサードパーティーの追加が含まれます。 ASFプラグインから、シンプルなWebアプリケーション、統合用の内部ライブラリまで、他のプラットフォーム向けの完全な機能を備えたボットで終了します。リストに何かを追加したい場合は、DiscordまたはSteamグループでお知らせください。

以下のプログラムは ASF 開発者によって保守されて**いない**ため、特にセキュリティ、安全性、Steam 利用規約への準拠に関して、**私たちはそれらのいずれについても保証しません**。このリストは参照のみでメンテナンスされます。あなたが使用しようとしているサードパーティのユーティリティが安全で合法であることを常に確認する必要があります。 全てを自分の責任で使っているのです

---

## ASF plugins

### **[CatPoweredPlugins](https://github.com/CatPoweredPlugins)** (**[Rudokhvist](https://github.com/Rudokhvist)**)

- **[ASFAchievementManager](https://github.com/CatPoweredPlugins/ASFAchievementManager)**, Steam の実績を管理できるASF用プラグイン.
- **[BirthdayPlugin](https://github.com/CatPoweredPlugins/BirthdayPlugin)**, asfの誕生日おめでとうございます。
- **[CaseInsensitiveASF](https://github.com/CatPoweredPlugins/CaseInsensitiveASF)**, ボット名を大文字小文字を区別しないようにするためのASF用プラグイン.
- **[CommandAliasPlugin](https://github.com/CatPoweredPlugins/CommandAliasPlugin)**, ASFコマンドのカスタムコマンドエイリアスをセットアップするためのASFプラグイン.
- **[コマンド交換](https://github.com/CatPoweredPlugins/CommandlessRedeem)**, コマンドなしで使用するキーを再実装するためのASFプラグイン.
- **[ItemDispenser](https://github.com/CatPoweredPlugins/ItemDispenser)**, 特定の種類のアイテムに対する取引要求を自動的に受け入れるためのASF用プラグイン.
- **[SelectiveLootAndTransferPlugin](https://github.com/CatPoweredPlugins/SelectiveLootAndTransferPlugin)**, Steamアイテムを転送するための高度な `transfer` コマンドを提供するASFプラグイン.

### **[Citrinate](https://github.com/Citrinate)**

- **[BoosterManager](https://github.com/Citrinate/BoosterManager)**, 宝石をブースターパックに変えるための使いやすいインターフェースを提供するASF用のプラグインや、在庫や市場上場を管理するためのさまざまな機能。
- **[CS2Interface](https://github.com/Citrinate/CS2Interface)**。**[IPC](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/IPC-ja-JP)** を使用して Counter-Strike 2 とやり取りできる ASF 用プラグイン。
- **[FreePackages](https://github.com/Citrinate/FreePackages)**, Steamで無料パッケージを見つけてアカウントに追加するASF用のプラグイン.

### **[Vita](https://github.com/ezhevita)**

- **[FriendAccepter](https://github.com/ezhevita/FriendAccepter)**, ASF用のプラグインがすべての友達招待を自動的に受け入れます。
- **[GameRemover](https://github.com/ezhevita/GameRemover)**, 選択したボットインスタンスのSteamライセンスを削除するコマンドを実装するASF用プラグイン.
- **[GetEmail](https://github.com/ezhevita/GetEmail)**, 与えられたボットインスタンスのメールアドレスをSteamから直接取得するコマンドを実装するASF用プラグイン.
- **[ResetAPIKey](https://github.com/ezhevita/ResetAPIKey)**, 選択したボットインスタンスのAPIキーをリセットするコマンドを実装するASF用プラグイン.

### その他

- **[ASFEnhance](https://github.com/chr233/ASFEnhance)**, ASF向けのプラグイン, 特にコマンド.
- **[ASFFreeGames](https://github.com/maxisoft/ASFFreeGames)**, redditに投稿された無料の蒸気ゲームを自動的に収集できるASF用プラグイン.

---

## 統合

- **[ASFBot](https://github.com/dmcallejo/ASFBot)**, asF統合でPythonで書かれたテレグラムボット.
- **[ASF STM ユーザースクリプト](https://greasyfork.org/en/scripts/404754-asf-stm)**。ASF が提供する `MatchActively` 機能を使用せず、Web ブラウザーを通じて、私たちの **[ASF STM リスト](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/ItemsMatcherPlugin-ja-JP#publiclisting)** 上のボットに自動トレードオファーを送信したい人向け。
- **[simple-asf-bot](https://github.com/deluxghost/simple-asf-bot)**, asf-integrationを搭載したPythonで書かれた別の(最小)テレグラムボット.

---

## ライブラリ

- **[ASF-IPC](https://github.com/deluxghost/ASF_IPC)**, ASFのIPCインターフェイスとのさらなる統合のためのPythonライブラリ.

---

## パッケージ

- **[AUR repo #1](https://aur.archlinux.org/packages/asf)**, arch linux に簡単にASFをインストールできます。
- **[AUR repo #2](https://aur.archlinux.org/packages/archisteamfarm-bin)**, arch linux に簡単にASFをインストールできます。
- **[Homebrew](https://formulae.brew.sh/formula/archi-steam-farm)**, macOSに簡単にASFをインストールできます。
- **[Nix](https://search.nixos.org/packages?channel=unstable&show=ArchiSteamFarm&from=0&size=50&sort=relevance&type=packages&query=ArchiSteamFarm)** を使用すると、Nix に対応したディストリビューションに ASF を簡単にインストールできます。
- **[NixOS](https://search.nixos.org/options?channel=unstable&from=0&size=50&sort=relevance&type=packages&query=ArchiSteamFarm)**, NixOS でASFを設定してインストールすることができます。
- **[Scoop](https://scoop.sh/#/apps?q=ArchiSteamFarm)** を使用すると、Windows に ASF を簡単にインストールできます。
- **[Winget](https://github.com/microsoft/winget-pkgs/tree/master/manifests/j/JustArchiNET/ArchiSteamFarm)**, Windows に ASF を簡単にインストールできます。

---

## ツール

- **[CS2Script](https://github.com/Citrinate/CS2Script)** を使用すると、 **[CS2Interface](https://github.com/Citrinate/CS2Interface)** プラグインを利用して Counter-Strike 2 のストレージユニットを管理できます。
- **[Steam Key Extension](https://umaim.github.io/SKE)** を使用すると、さまざまな形式のキーをコピー＆ペーストし、ASF 用の `redeem` コマンドを作成できます。詳細については、 **[GitHubリポジトリ](https://github.com/PixvIO/SKE)** を確認してください。
- **[ASF Mass Config Editor](https://github.com/genesix-eu/ASF_MCE)**, 複数のASF設定をより簡単に管理できます.

---

## もっと知りたいですか？

ASF と連携するすべてのプロジェクトには、GitHub 上の **[ArchiSteamFarm](https://github.com/topics/archisteamfarm)** トピックを使用することをおすすめします。ただし、ASFプロジェクトとは無関係にタグを使用しようとすることもあることに留意してください。 通常は自己宣伝をするのでダブルチェックするのは良いアイデアです