# リモート通信

このセクションでは、ASFがどのように影響を与えることができるかについての詳細な説明を含む、リモート通信について説明します。 私たちは以下のものを悪意のあるものでも、望ましくないものでもないと考えていますが、どちらも法的にそれを開示する義務がありません。 特にあなたのプライバシーとデータが共有されることに関しては、プログラム機能をもっとよく理解してほしい。

## Steam

ASF は Steam ネットワーク（**[CM サーバー](https://api.steampowered.com/ISteamDirectory/GetCMList/v1?cellid=0)**）のほか、**[Steam API](https://steamcommunity.com/dev)**、**[Steam ストア](https://store.steampowered.com)**、**[Steam コミュニティ](https://steamcommunity.com)** と通信します。

上記の通信を無効にすることはできません。 ASFは基本的な機能を提供するための基盤となっています。 上記の操作に慣れていない場合は、ASFの使用を控える必要があります。

## Steam グループ

ASFは私たちの **[Steamグループ](https://steamcommunity.com/groups/archiasf)** と通信します。 グループでは、アナウンス、特に新しいバージョン、重大な問題、Steamの問題など、コミュニティを更新し続けるために重要なことを提供します。 また、質問、問題の解決、問題の報告、改善の提案など、当社のテクニカルサポートを利用することができます。 デフォルトでは、ASFで使用されているアカウントはログイン時に自動的にグループに参加します。

`SteamGroup` フラグをボットの **[`RemoteCommunication`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-ja-JP#remotecommunication)** 設定で無効にすることで、グループへの参加をオプトアウトできます。

## GitHub

ASF は **[GitHub API](https://api.github.com)** と通信し、更新機能のために **[ASF リリース](https://github.com/JustArchiNET/ArchiSteamFarm/releases)** を取得します。 これは自動更新の一部として実行されます（**[`UpdatePeriod`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-ja-JP#updateperiod)** を有効のままにしている場合）。また、`update` **[コマンド](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands-ja-JP)** でも実行されます。 ASF の GitHub との通信は、**[`UpdateChannel`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-ja-JP#updatechannel)** プロパティを通じて制御できます。これを `None` に設定すると、この関連の GitHub との通信を含む、更新機能全体が無効になります。

## ASFのサーバー

ASFは、より高度な機能のために、私たち自身のサーバー **[](https://asf.justarchi.net)** と通信します。 特に、以下が含まれます。
- すべてのダウンロードされたビルドが正当であることを確認するために、GitHubからダウンロードされたASFビルドのチェックサムを私たち自身の独立したデータベースに対して検証する (マルウェアのない) MITM 攻撃またはその他の改ざん)
- `FilterBadBots` グローバル設定を有効にしている場合は、フィルタリング用の不正なボットのリストを取得しています。
- **[私たちのリスト](https://asf.justarchi.net/STM)** にボットを掲載すること。ただし、`SteamTradeMatcher` を **[`TradingPreferences`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-ja-JP#tradingpreferences)** で有効にしており、その他の条件を満たしている場合に限ります
- **[私たちのリスト](https://asf.justarchi.net/STM)** から現在トレード可能なボットをダウンロードすること。ただし、`MatchActively` を **[`TradingPreferences`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-ja-JP#tradingpreferences)** で有効にしており、その他の条件を満たしている場合に限ります

セキュリティ対策として、ASFビルドのチェックサム検証を無効にすることはできません。 ただし、上記のGitHubセクションで説明されているように、これを避けたい場合は、自動更新を完全に無効にすることができます。

サーバーからリストを取得しないようにしたい場合は、 `FilterBadBots` 設定を無効にできます。

`PublicListing` フラグをボットの **[`RemoteCommunication`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-ja-JP#remotecommunication)** 設定で無効にすることで、リストに掲載されることをオプトアウトできます。 これは、 `SteamTradeMatcher` ボットを同時にアナウンスされずに実行したい場合に便利です。

`MatchActively` の設定では、リストからボットをダウンロードすることは必須です。それを受け入れたくない場合は、その設定を無効にする必要があります。