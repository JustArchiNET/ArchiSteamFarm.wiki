# コマンド

ASFはさまざまなコマンドをサポートしており、プロセスやボットインスタンスの動作を制御するために使用できます。

以下のコマンドは、さまざまな方法でボットに送信できます：
- 対話式ASFコンソール
- Steamプライベート/グループチャットを通じて
- **[IPC](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/IPC)** インターフェースを通じて

ASFのアクセス許可に従ってコマンドの対象となるにはASFの対話が必要であることに注意してください。詳細は`SteamUserPermissions`と`SteamOwnerID`の設定プロパティを確認してください。

Steam チャット経由で実行されるコマンドは、`CommandPrefix` **[グローバル設定プロパティ](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-ja-JP#commandprefix)** の影響を受けます。デフォルトでは `!` です。これは、例えば`status`コマンドを実行する場合、実際には`!status`（または、代わりに設定したカスタムの`CommandPrefix`）と書く必要があることを意味する。 `CommandPrefix` はコンソールまたはIPCを使用する際には必須ではなく、省略することが可能です。

---

### インタラクティブコンソール

ASF は、[**`Headless`**](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-ja-JP#headless) モードで実行していない限り、対話型コンソールをサポートしています。コマンドモードを有効にするには、 `c` ボタンを押すだけでコマンドを入力し、Enterを押して確認します。

![スクリーンショット](https://i.imgur.com/bH5Gtjq.png)

---

### Steamチャット

SteamチャットでもASFボットにコマンドを実行できます。明らかに自分自身に直接話すことはできません。したがって、メインコマンドを実行したい場合は、少なくとも別のボットアカウントが必要です。

![スクリーンショット](https://i.imgur.com/IvFRJ5S.png)

同様に、特定のSteamグループのグループチャットを使用することもできます。このオプションは `SteamMasterClanID` プロパティを正しく設定する必要があることに留意してください。 その場合、ボットはグループチャットでもコマンドをリッスンします(必要に応じて参加します)。プライベートチャットではなく、専用のボットアカウントを必要としないため、これは「自分自身と話す」ためにも使用できます。 `SteamMasterClanID` プロパティを新しく作成したグループに設定し、自分のボットの `SteamOwnerID` または `SteamUserPermissions` を使って、自分にアクセス権を付与すれば十分です。これにより、ASF ボット (あなた自身) は選択したグループとそのチャットに参加し、自分のアカウントから送信されたコマンドを受け付けるようになります。同じグループのチャットルームに参加することで、自分自身にコマンドを送信できます (チャットルームにコマンドを送信すると、そこに自分のアカウントしか表示されていなくても、同じチャットルームに参加している ASF インスタンスがコマンドを受信します)。

グループチャットにコマンドを送信すると、リレーのように動作することに注意してください。グループチャットで、自分と一緒に参加している 3 つのボットに対して `redeem X` と発言した場合、それぞれのボットに個別で `redeem X` と送った場合と同じ結果になります。ほとんどの場合、**これは望ましい動作ではありません**。代わりに、`特定のボット` コマンドを使用してください。これは **単一のボットとのプライベートウィンドウ** に送信されるコマンドです。 ASF はグループチャットをサポートしています。多くの場合、単一のボットと通信するための便利な手段となるためです。ただし、グループチャットに2つ以上の ASF ボットが参加している場合は、ここで説明されている ASF の動作を完全に理解し、自分からのコマンドを受け付けるすべてのボットに同じコマンドを中継したい場合を除き、グループチャットでコマンドを実行することは基本的に避けてください。

*この場合でも、代わりにプライベートチャットで `[Bots]` 構文を使用することをおすすめします。*

---

### IPC

最も高度で柔軟なコマンドの実行方法であり、ユーザーによる操作 (ASF-ui) にも、サードパーティーのツールやスクリプト (ASF API) にも最適です。この方法では、ASF を `IPC` モードで実行し、**[IPC](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/IPC)** インターフェースを介してコマンドを実行するクライアントが必要です。

![スクリーンショット](https://raw.githubusercontent.com/JustArchiNET/ASF-ui/main/.github/previews/commands.png)

---

## コマンド

| コマンド                                                                                      | アクセス権限          | 説明                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ----------------------------------------------------------------------------------------- | --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `2fa [Bots]`                                                                              | `Master`        | 指定したボットインスタンスの一時的な **[2要素認証](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Two-factor-authentication-ja-JP)** トークンを生成します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `2fafinalize [Bots] <ActivationCode>`                                               | `Master`        | SMS またはメールの有効化コードを使用して、指定したボットインスタンスに新しい **[2要素認証](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Two-factor-authentication-ja-JP#creation)** の認証情報を割り当てる処理を完了します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `2fafinalized [Bots] <2FACodeFromApp>`                                              | `Master`        | 検証用の2要素認証トークンを使用して、指定したボットインスタンスに、すでに確定済みの **[2要素認証](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Two-factor-authentication-ja-JP#creation)** の認証情報をインポートします。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `2fafinalizedforce [Bots]`                                                                | `Master`        | 2要素認証トークンの検証をスキップして、指定したボットインスタンスに、すでに確定済みの **[2要素認証](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Two-factor-authentication-ja-JP#creation)** の認証情報をインポートします。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `2fainit [Bots]`                                                                          | `Master`        | 指定したボットインスタンスに新しい **[2要素認証](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Two-factor-authentication-ja-JP#creation)** の認証情報を割り当てる処理を開始します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `2fano [Bots]`                                                                            | `Master`        | 指定したボットインスタンスの保留中の **[2要素認証](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Two-factor-authentication-ja-JP)** の確認リクエストをすべて拒否します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `2faok [Bots]`                                                                            | `Master`        | 指定したボットインスタンスの保留中の **[2要素認証](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Two-factor-authentication-ja-JP)** の確認リクエストをすべて承認します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `addlicense [Bots] <Licenses>`                                                      | `Operator`      | 指定した `licenses` を、 **[以下](#licenses)** の説明に従って、指定したボットインスタンスで有効化します (無料ゲームのみ)。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `balance [Bots]`                                                                          | `Master`        | 指定したボットインスタンスのウォレット残高を表示します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `bgr [Bots]`                                                                              | `Master`        | 指定したボットインスタンスの **[BGR](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Background-games-redeemer-ja-JP)** キューに関する情報を表示します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `bgrclear [Bots]`                                                                         | `Master`        | 指定したボットインスタンスの **[BGR](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Background-games-redeemer-ja-JP)** キューをクリアします。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `encrypt <encryptionMethod> <stringToEncrypt>`                                | `Owner`         | 指定された暗号化方式を使用して文字列を暗号化します。詳しくは **[以下](#encrypt-command)** で説明します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `exit`                                                                                    | `Owner`         | ASF プロセス全体を停止します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `farm [Bots]`                                                                             | `Master`        | 指定したボットインスタンスのカード収集モジュールを再起動します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `fb [Bots]`                                                                               | `Master`        | 指定したボットインスタンスで自動カード収集の対象外としてブラックリストに登録されているアプリを一覧表示します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `fbadd [Bots] <AppIDs>`                                                             | `Master`        | 指定した `appIDs` を、指定したボットインスタンスで自動カード収集の対象外とするアプリのブラックリストに追加します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `fbrm [Bots] <AppIDs>`                                                              | `Master`        | 指定した `appIDs` (または `all`) を、指定したボットインスタンスで自動カード収集の対象外とするアプリのブラックリストから削除します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `fq [Bots]`                                                                               | `Master`        | 指定したボットインスタンスの優先カード収集キューを一覧表示します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `fqadd [Bots] <AppIDs>`                                                             | `Master`        | 指定した `appIDs` を、指定したボットインスタンスの優先カード収集キューに追加します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `fqrm [Bots] <AppIDs>`                                                              | `Master`        | 指定した `appIDs` (または `all`) を、指定したボットインスタンスのカード収集キューから削除します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `hash <hashingMethod> <stringToHash>`                                         | `Owner`         | 指定された暗号学的手法を使用して文字列のハッシュを生成します。詳しくは **[以下](#hash-command)** で説明します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `help`                                                                                    | `FamilySharing` | ヘルプを表示します (このページへのリンク)。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `input [Bots] <Type> <Value>`                                                 | `Master`        | 指定したボットインスタンスに対して、指定した入力タイプを指定した値に設定します。`Headless` モードでのみ動作します。詳しくは **[以下](#input-command)** で説明します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `inventory [Bots]`                                                                        | `Operator`      | 指定したボットインスタンスのインベントリの概要を表示します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `level [Bots]`                                                                            | `Master`        | 指定したボットインスタンスの Steam アカウントレベルを表示します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `loot [Bots]`                                                                             | `Master`        | `LootableTypes` に該当する、指定したボットインスタンスのすべての Steam コミュニティアイテムを、`Master` 権限を持つユーザーのうち、`SteamUserPermissions` で定義されているユーザーに送信します (複数いる場合は steamID が最も小さいユーザー)。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `loot@ [Bots] <AppIDs>`                                                             | `Master`        | 指定したボットインスタンスの、指定した `AppIDs` に一致するすべての `LootableTypes` Steam コミュニティアイテムを、各ボットの `SteamUserPermissions` で定義されている `Master` ユーザーへ送信します（複数いる場合は steamID が最も小さいユーザー）。これは `loot%` の反対です。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `loot% [Bots] <AppIDs>`                                                             | `Master`        | 指定されたボットインスタンスから、指定された `AppIDs` を除くすべての `LootableTypes` Steam コミュニティアイテムを、それぞれの `SteamUserPermissions` で定義された `Master` ユーザーに送信します（複数いる場合は steamID が最も低いユーザー）。これは `loot@` の反対です。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `loot^ [Bots] <AppID> <ContextID>`                                            | `Master`        | 指定したボットインスタンスの、指定した `AppID` および `ContextID` に該当するすべての Steam アイテムを、`Master` 権限を持つユーザーとして `SteamUserPermissions` で定義されているユーザーに送信します (複数いる場合は steamID が最も小さいユーザー)。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `loot& [Bots] <AppID> <ContextID> <Rarities>`                       | `Master`        | 指定されたボットインスタンスから、指定された `AppID` の `ContextID` に含まれる Steam アイテムのうち、指定された **[`Rarities`](#recognized-rarities)** に一致するものをすべて、それぞれの `SteamUserPermissions` で定義された `Master` ユーザーに送信します（複数いる場合は steamID が最も低いユーザー）。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `mab [Bots]`                                                                              | `Master`        | **[`MatchActively`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/ItemsMatcherPlugin-ja-JP#matchactively)** の自動トレードの対象外としてブラックリストに登録されているアプリを一覧表示します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `mabadd [Bots] <AppIDs>`                                                            | `Master`        | 指定した `appIDs` を、**[`MatchActively`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/ItemsMatcherPlugin-ja-JP#matchactively)** の自動トレードの対象外とするアプリのブラックリストに追加します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `mabrm [Bots] <AppIDs>`                                                             | `Master`        | 指定した `appIDs`（または `all`）を、**[`MatchActively`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/ItemsMatcherPlugin-ja-JP#matchactively)** で自動トレード対象から除外されるアプリのブラックリストから削除します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `match [Bots]`                                                                            | `Master`        | **[`ItemsMatcherPlugin`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/ItemsMatcherPlugin-ja-JP#matchactively)** 用の特殊コマンドで、`MatchActively` ルーチンを即座に実行します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `nickname [Bots] <Nickname>`                                                        | `Master`        | 指定したボットインスタンスの Steam ニックネームを、指定した `nickname` に変更します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `owns [Bots] <Games>`                                                               | `Operator`      | 指定したボットインスタンスが、指定した `games` をすでに所有しているかどうかを確認します。詳細は **[以下](#owns-games)** で説明します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `pause [Bots]`                                                                            | `Operator`      | 指定したボットインスタンスの自動カード収集モジュールを無期限に一時停止します。このセッションでは、手動で `resume` するか、プロセスを再起動しない限り、ASF は現在のアカウントのファーミングを試行しません。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `pause~ [Bots]`                                                                           | `FamilySharing` | 指定したボットインスタンスの自動カード収集モジュールを一時停止します。カード収集は、次のプレイイベント発生時またはボットの切断時に自動的に再開されます。 `resume` コマンドでカード収集の一時停止を解除できます。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `pause& [Bots] <Seconds>`                                                       | `Operator`      | 指定したボットインスタンスの自動カード収集モジュールを、指定した `seconds` 秒間一時停止します。待機時間の経過後、カード収集モジュールは自動的に再開されます。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `play [Bots] <AppIDs,GameName>`                                                     | `Master`        | 手動カード収集に切り替えます - 指定したボットインスタンスで、指定した `AppIDs` のゲームを起動します。オプションでカスタムの `GameName` も指定できます。この機能を正しく動作させるには、お使いの Steam アカウントが**必ず**、ここで指定するすべての `AppIDs` に対する有効なライセンスを所有している必要があります。これには F2P ゲームも含まれます。元の状態に戻すには、`reset` または `resume` を使用します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `points [Bots]`                                                                           | `Master`        | **[Steamポイントショップ](https://store.steampowered.com/points/shop)** のポイント数を表示します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `privacy [Bots] <Settings>`                                                         | `Master`        | 指定したボットインスタンスの **[Steam プライバシー設定](https://steamcommunity.com/my/edit/settings)** を、 **[以下](#privacy-settings)** の説明に従って選択したオプションに変更します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `redeem [Bots] <Keys>`                                                              | `Operator`      | 指定したボットインスタンスで、指定した CD キーまたはウォレットコードを引き換えます。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `redeem^ [Bots] <Modes> <Keys>`                                               | `Operator`      | 指定したボットインスタンスで、指定した CD キーまたはウォレットコードを、指定した `modes` を使用して引き換えます。詳細は **[以下](#redeem-modes)** で説明します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `redeempoints [Bots] <DefinitionIDs>`                                               | `Operator`      | 指定したボットインスタンスで、 **[Steam ポイント](https://store.steampowered.com/points/shop)** を指定したアイテムと引き換えます。デフォルトでは無料アイテムのみが許可されます。有料であっても無条件で引き換えたい各 `DefinitionID` の末尾には、`!` 文字を追加してください。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `reset [Bots]`                                                                            | `Master`        | プレイ状態を元の状態 (以前の状態) に戻します。このコマンドは、`play` コマンドによる手動カード収集中に使用されます。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `restart`                                                                                 | `Owner`         | ASF プロセスを再起動します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `resume [Bots]`                                                                           | `FamilySharing` | 指定したボットインスタンスの自動カード収集を再開します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `rmlicense [Bots] <Licenses>`                                                       | `Master`        | 指定した `licenses` を、**[以下](#licenses)** の説明に従って、指定したボットインスタンスから削除します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `start [Bots]`                                                                            | `Master`        | 指定したボットインスタンスを起動します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `stats`                                                                                   | `Owner`         | マネージドメモリの使用量など、プロセスの統計情報を表示します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `status [Bots]`                                                                           | `FamilySharing` | 指定したボットインスタンスの状態を表示します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `std [Bots]`                                                                              | `Master`        | **[`SteamTokenDumperPlugin`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/SteamTokenDumperPlugin-ja-JP)** 用の特殊コマンドで、選択したボットの更新とデータ送信を即座に実行します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `stop [Bots]`                                                                             | `Master`        | 指定したボットインスタンスを停止します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `tb [Bots]`                                                                               | `Master`        | 指定したボットインスタンスのトレードモジュールでブラックリストに登録されているユーザーを一覧表示します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `tbadd [Bots] <SteamIDs64>`                                                         | `Master`        | 指定した `steamIDs` を、指定したボットインスタンスのトレードモジュールのブラックリストに登録します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `tbrm [Bots] <SteamIDs64>`                                                          | `Master`        | 指定した `steamIDs`（または `all`）を、指定したボットインスタンスのトレードモジュールのブラックリストから削除します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `transfer [Bots] <TargetBot>`                                                       | `Master`        | 指定したボットインスタンスから対象のボットインスタンスへ、`TransferableTypes` に該当するすべての Steam コミュニティアイテムを送信します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `transfer@ [Bots] <AppIDs> <TargetBot>`                                       | `Master`        | 指定されたボットインスタンスから、指定された `AppIDs` に一致するすべての `TransferableTypes` Steam コミュニティアイテムを、対象のボットインスタンスに送信します。これは `transfer%` の反対です。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `transfer% [Bots] <AppIDs> <TargetBot>`                                       | `Master`        | 指定したボットインスタンスから対象のボットインスタンスへ、`TransferableTypes` に該当するすべての Steam コミュニティアイテムのうち、指定した `AppIDs` に該当するものを除いて送信します。これは `transfer@` の反対です。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `transfer^ [Bots] <AppID> <ContextID> <TargetBot>`                      | `Master`        | 指定したボットインスタンスの、指定した `AppID` および `ContextID` に該当するすべての Steam アイテムを、対象のボットインスタンスへ送信します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `transfer& [Bots] <AppID> <ContextID> <TargetBot> <Rarities>` | `Master`        | 指定したボットインスタンスの、指定した `AppID` および `ContextID` に該当する Steam アイテムのうち、指定した **[`Rarities`](#recognized-rarities)** に一致するものをすべて、対象のボットインスタンスへ送信します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `unpack [Bots]`                                                                           | `Master`        | 指定したボットインスタンスのインベントリに保存されているすべてのブースターパックを開封します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `update [Channel]`                                                                        | `Owner`         | GitHub で ASF の新しいリリースを確認し、利用可能な場合はそのバージョンに更新します。通常、これは `UpdatePeriod` ごとに自動的に行われます。省略可能な `Channel` 引数で **[`UpdateChannel`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-ja-JP#updatechannel)** を指定できます。省略した場合は、グローバル設定で指定されている値が使用されます。 `Channel` の末尾に `!` を付けることで、指定したチャンネルで利用可能な更新を強制的に適用できます - ダウングレードが行われる可能性もあります。                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `updateplugins [Channel] [Plugins]`                                                       | `Owner`         | 選択したプラグインを更新します。省略可能な `Channel` プロパティを使用すると、プラグインの更新に別の **[`UpdateChannel`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-ja-JP#updatechannel)** を選択できます。ただし、プラグインが複数のチャンネルをサポートしている場合に限ります。 `Channel` は `!` 文字で終えることができます。これにより、指定されたチャンネルで利用可能な更新を強制的に適用します。たとえばダウングレードが行われる可能性もありますが、正確な動作は各プラグインによって異なります。 `Plugins` が指定されていない場合、**[`PluginsUpdateList`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-ja-JP#pluginsupdatelist)** および **[`PluginsUpdateMode`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-ja-JP#pluginsupdatemode)** によって自動更新の対象と見なされるすべてのプラグインが更新されます。選択したプラグイン、特にデフォルトで自動更新が無効になっているプラグインを更新したい場合は、`Channel` と、更新対象の `Plugins` を指定する必要があります。これにより、ASF はプラグインの自動更新設定に関係なく更新を実行します。 |
| `version`                                                                                 | `FamilySharing` | ASF のバージョンを表示します。                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

---

### 備考

すべてのコマンドは大文字と小文字を区別しませんが、引数 (ボット名など) は通常、大文字と小文字を区別します。

引数は UNIX 哲学に従います。角括弧 `[Optional]` は指定された引数が任意であることを示し、山括弧 `<Mandatory>` は指定された引数が必須であることを示します。 `[Bots]` や `<Nickname>` などの指定する引数は、コマンドで実際に使用する値に置き換えてください。その際、括弧は省略します。

`[Bots]` 引数は、角括弧で示されているとおり、すべてのコマンドで省略可能です。指定されたボットでコマンドが実行されます。省略した場合、コマンドはそのコマンドを受信したボット (Steam チャット) で実行されるか、設定された **[`DefaultBot`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-ja-JP#defaultbot)** プロパティに従って実行されます (IPC および対話型コンソール)。

例として、`status A` をボット `B` に送信することは、`status` をボット `A` に送信するのと同じです。この場合、ボット `B` は単なるプロキシとして機能します。これは、通常は利用できないボットへコマンドを送信する場合にも使用できます。たとえば、停止中のボットを起動したり、メインアカウント（コマンドの実行に使用しているアカウント）でアクションを実行したりする場合です。

コマンドの **Access** は、そのコマンドを使用するために必要な **minimum** の `SteamUserPermissions` の `EPermission` を定義します。ただし、`Owner` は例外で、グローバル設定ファイルで定義された `SteamOwnerID` を指します（利用可能な最高権限です）。

`[Bots]`、`<Keys>`、`<AppIDs>` などの複数形の引数は、そのコマンドが指定された種類の引数をカンマ区切りで複数受け付けることを意味します。例えば、`status [Bots]` は `status MyBot,MyOtherBot,Primary` のように使用できます。これにより、指定されたコマンドは**すべての対象ボット**で実行されます。これは、それぞれのボットに別々のチャットウィンドウで `status` を送信する場合と同じです。コンマ `,` の後にスペースがないことに注意してください。

ASF は、スペースや改行文字など、すべての空白文字をコマンドの区切り文字として使用します。つまり、引数の区切り文字としてスペースを使用する必要はなく、他の空白文字 (タブや改行など) を使用することもできます。

ASF は、定義された引数の数を超える余分な引数を、複数の値を受け取る最後の引数に「結合」します。 `redeem bot key1 key2 key3` は、`redeem [Bots] <Keys>` において、`redeem bot key1,key2,key3` とまったく同じように動作するという意味です。コマンドの区切り文字として改行も受け付けるため、`redeem bot` と入力してから、使用可能な任意の区切り文字（改行など）、または標準の ASF 区切り文字である `,` で区切られたキーのリストを貼り付けることができます。この方法は、引数の数が最も多いコマンド形式でのみ使用できることに注意してください (この場合、`[Bots]` の指定は必須です。指定しないと、最初のキーがコマンドの実行対象となるボットとして解釈されてしまいます)。

前述のとおり、スペースはコマンドの区切り文字として使用されるため、引数内では使用できません。ただし、前述のとおり、ASF は定義された引数の数を超える引数を結合できるため、コマンドの最後に定義されている引数内では、実際にはスペースを使用できます。たとえば、`nickname bob Great Bob` は、`bob` ボットのニックネームを "Great Bob" に正しく設定します。同様の方法で、`owns` コマンドでもスペースを含む名前を確認できます。

`AppID` または `SubID` を引数として受け取るコマンドは、`store.steampowered.com` のリンクからもその情報を抽出できます。

---

一部のコマンドには別名も用意されています。主に入力の手間を省いたり、表記の違いに対応したりするためです：

| コマンド             | 別名                 |
| ---------------- | ------------------ |
| `addlicense`     | `al`, `addlicence` |
| `addlicense ASF` | `ala`              |
| `owns ASF`       | `oa`               |
| `status ASF`     | `sa`               |
| `redeem`         | `r`                |
| `redeem^`        | `r^`               |
| `redeempoints`   | `rp`               |
| `rmlicense`      | `rl`, `rmlicence`  |

---

### `[Bots]` 引数

`[Bots]` 引数は、複数の値を受け取る引数の特殊な形式です。複数の値を受け付けるだけでなく、追加機能も備えています。

まず、`[Bots]` 引数は、あらかじめ定義された「ボットグループ」をサポートしています。これらは以下のように定義されています：

| 名前            | 説明                             |
| ------------- | ------------------------------ |
| `@all`, `ASF` | インスタンス内で定義されているすべてのボット         |
| `@farming`    | 現在カード収集中のボット                   |
| `@idle`       | 現在カード収集を行って**いない**ボット          |
| `@offline`    | 現在 Steam ネットワークに接続して**いない**ボット |
| `@online`     | 現在 Steam ネットワークに接続しているボット      |

例えば、 `status ASF` コマンドは `status all,your,bots,listed,here` と同等です。これは、アクセス可能なボットを簡単に特定するためにも使用できます。`ASF` キーワードはすべてのボットを対象としますが、実際にコマンドを送信できるボットからのみ応答が得られるためです。条件を満たす特定のボットに対してのみコマンドを簡単に実行できるように、ほかのグループも用意されています。

`[Bots]` 引数は特別な「範囲」構文もサポートしており、ボットの範囲をより簡単に選択できます。この場合、`[Bots]` の一般的な構文は、 `[FirstBot]..[LastBot]` です。少なくとも1つの引数を指定する必要があります。 `<FirstBot>..` を使用すると、 `FirstBot` 以降のすべてのボットが対象になります。 `..<LastBot>` を使用すると、 `LastBot` までのすべてのボットが対象になります。 `<FirstBot>..<LastBot>` を使用すると、 `FirstBot` から `LastBot` までの範囲内にあるすべてのボットが対象になります。たとえば、ボット名が `A, B, C, D, E, F` の場合、`status B..E` を実行できます。この場合、`status B,C,D,E` と同じ意味になります。この構文を使用すると、ASF はアルファベット順に並べ替えて、指定された範囲内にあるボットを特定します。引数には ASF が認識できる有効なボット名を指定する必要があります。そうでなければ、範囲構文全体が無視されます。

上記の範囲構文に加えて、 `[Bots]` 引数は **[正規表現](https://en.wikipedia.org/wiki/Regular_expression)** によるマッチングもサポートしています。ボット名として `r!<Pattern>` を使用すると、正規表現パターンを有効化できます。ここで、`r!` は正規表現マッチング用の ASF アクティベーターであり、`<Pattern>` は使用する正規表現パターンです。正規表現ベースのボットコマンドの例としては `status r!^\d{3}` があります。これは、3 桁の数字で構成された名前を持つボット（例：`123` や `981`）に `status` コマンドを送信します。利用可能な正規表現パターンの詳しい説明や、その他の例については、 **[ドキュメント](https://docs.microsoft.com/dotnet/standard/base-types/regular-expression-language-quick-reference)** も参照してください。

---

## `privacy` 設定

`<Settings>` 引数は **最大 7 つの** 異なるオプションを受け付けます。通常のコンマASFの区切り文字で区切られます。順番は以下の通りです：

| 引数 | 名称          | 依存先    |
| -- | ----------- | ------ |
| 1  | プロファイル      |        |
| 2  | 所有ゲーム       | プロファイル |
| 3  | プレイ時間       | 所有ゲーム  |
| 4  | フレンドリスト     | プロファイル |
| 5  | インベントリ      | プロファイル |
| 6  | インベントリ内のギフト | インベントリ |
| 7  | コメント        | プロファイル |

上記のフィールドの説明については、 **[Steam プライバシー設定](https://steamcommunity.com/my/edit/settings)** をご覧ください。

すべての有効な値は次のとおりです：

| 値 | 名称       |
| - | -------- |
| 1 | `非公開`    |
| 2 | `フレンドのみ` |
| 3 | `公開`     |

大文字小文字を区別しない名前、または数値を使用できます。省略された引数はデフォルトで `Private` に設定されます。各項目に設定できる公開範囲の上限は、その項目が依存するプロパティによって決まるため、上記の依存関係に注意することが重要です。

たとえば、**不可**なのは、プレイ時間設定が `Public` で、所有ゲーム設定が `Private` の組み合わせです。しかし、所有ゲーム設定を `Private` にしつつ、プロフィールを `Public` にすることはまったく問題ありません。

### 例

**すべて** のプライバシー設定を、`Main` という名前のボットで `Private` に設定したい場合は、以下のいずれかを使用できます：

```text
privacy Main 1
privacy Main Private
```

これは、ASF がほかのすべての設定を自動的に `Private` とみなすため、それらを入力する必要がないからです。一方、すべてのプライバシー設定を `Public` に設定したい場合は、以下のいずれかを使用してください：

```text
privacy Main 3,3,3,3,3,3,3,3
privacy Main Public,Public,Public,Public,Public
```

この方法では、以下のように各オプションを個別に設定することもできます：

```text
privacy Main Public,FriendsOnly,Private,Public,Public,Private,Public
```

上記のコマンドでは、プロファイルを公開、所有ゲームをフレンドのみ、プレイ時間を非公開、フレンドリストを公開、インベントリを公開、インベントリ内のギフトを非公開、プロファイルのコメントを公開に設定します。必要に応じて、数値を使用して同じ設定を行うこともできます。

---

## ライセンス

`addlicense` と `rmlicense` コマンドは、以下の2種類のライセンスをサポートしています：

| タイプ   | エイリアス | 例            | 備考                                       |
| ----- | ----- | ------------ | ---------------------------------------- |
| `app` | `a`   | `app/292030` | ユニークな `appID` によって決定されるゲーム。              |
| `sub` | `s`   | `sub/47807`  | 1 つ以上のゲームを含むパッケージ, 固有の `サブID` によって決定します。 |

ASF はアプリに対して Steam ネットワーク経由の方法を、パッケージに対して Steam ストア経由の方法を使用するため、この区別は重要です。これら2つの方法には互換性がありません。

新しいライセンスを有効化する場合、通常は週末無料プレイや恒久的に基本プレイ無料のゲームにはアプリを、それ以外の場合にはパッケージを指定します。

既存のライセンスを削除する場合は、どちらの方法でも機能しますが、削除対象を明確に指定し、確実な結果を得るために、パッケージを指定して削除することをおすすめします。そうしないと、特にアカウントに特定のアプリへのアクセスを許可するパッケージが複数ある場合、Steam が意図しないパッケージを削除する可能性があります。これは、内部的にはライセンスが、そのライセンスによってアクセス可能になるパッケージで常に識別されるためです。`appID` を指定して削除する場合、どの `subID` を削除するかは Steam が決定します。

曖昧な結果を避けるため、各項目のタイプを明示的に指定することをおすすめします。ただし、後方互換性を維持するため、タイプを完全に省略した場合、ASF は `sub` が指定されたものとみなします。また、標準の ASF `,` デリミタを使用して、1つまたは複数のライセンスを同時に照会することもできます。

完全なコマンドの例:

```text
addlicense ASF app/292030
addlicense ASF sub/303386
rmlicense ASF app/292030,sub/303386
```

---

## `owns` コマンドのゲーム指定

`owns` コマンドの `<games>` 引数では、以下の複数のゲームタイプを指定できます:

| タイプ     | エイリアス | 例                | 備考                                                                                                                                                                                                                                   |
| ------- | ----- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `app`   | `a`   | `app/292030`     | 固有の `appID` によって識別されるゲーム。                                                                                                                                                                                                            |
| `sub`   | `s`   | `sub/47807`      | 1 つ以上のゲームを含むパッケージ, 固有の `サブID` によって決定します。                                                                                                                                                                                             |
| `regex` | `r`   | `regex/^\d{4}:` | **[Regex](https://en.wikipedia.org/wiki/Regular_expression)** は、ゲームの名前に適用され、大文字と小文字を区別します。完全な構文と他の例については、 **[ドキュメント](https://docs.microsoft.com/dotnet/standard/base-types/regular-expression-language-quick-reference)** を参照してください。 |
| `name`  | `n`   | `name/Witcher`   | ゲームの名前の一部、大文字小文字を区別しません。                                                                                                                                                                                                             |

曖昧な結果を避けるために、各エントリの型を明示的に定義することをお勧めします。 しかし後方互換性のために無効な型を与えたり 完全に省略すれば ASFは、入力が数値である場合は `アプリ` を、そうでない場合は `名前` を要求すると仮定します。また、標準 ASF `,` デリミタを使用して、ゲームの 1 つまたは複数のクエリを同時に実行することもできます。

完全なコマンド例：

```text
owns ASF app/292030,name/Witcher
```

---

## `redeem^` モード

`redeem^` コマンドを使用すると、単一のやり直しのシナリオで使用されるモードを微調整できます。これは `RedeemingPreferences` **[ボット設定プロパティ](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-ja-JP#bot-config)** の一時的な上書きとして機能します。

`<Modes>` 引数は、通常通りコンマで区切られた複数のモード値を受け取ります。使用可能なモード値は以下のとおりです：

| 値    | 名称                    | 備考                                                     |
| ---- | --------------------- | ------------------------------------------------------ |
| FAWK | ForceAssumeWalletKey  | `AssumeWalletKeyOnBadActivationCode` の有効化設定を強制的に有効にします |
| FD   | ForceDistributing     | 引き換え設定の `Distributing` を強制的に有効にする                      |
| FF   | ForceForwarding       | `Forwarding` の有効化設定を強制的に有効にします                         |
| FKMG | ForceKeepMissingGames | 引き換え設定の `KeepMissingGames` を強制的に有効にする                  |
| SAWK | SkipAsumeWalletKey    | `AssumeWalletKeyOnBadActivationCode` の有効化設定を強制的に無効にします |
| SD   | SkipDistributing      | 引き換え設定の `Distributing` を強制的に無効にする                      |
| SF   | SkipForwarding        | `Forwarding` の有効化設定を強制的に無効にします                         |
| SI   | SkipInitial           | 最初のボットでのキーの引き換えをスキップする                                 |
| SKMG | SkipKeepMissingGames  | 引き換え設定の `KeepMissingGames` を強制的に無効にする                  |
| V    | Validate              | キーの形式が正しいかを検証し、無効なキーを自動的にスキップする                        |

例えば、ゲームをまだ所有していないボットでも、 `プライマリ` ボットではなく、3つのキーを引き換えたいと考えています。それを達成するために私たちは使用することができます：

`redeem^ primary FF,SI key1,key2,key3`

高度な引き換えでは、`RedeemingPreferences` のうち、 **コマンドで指定したもの** だけが上書きされることに注意してください。たとえば、`Distributing` を `RedeemingPreferences` で有効にしている場合、`FD` モードを使用してもしなくても違いはありません。使用している `RedeemingPreferences` により、distributing はどちらにしてもすでに有効になっているためです。強制的に有効化されたオーバーライドにも強制的に無効化されたものがあるのはこのためです。 無効にするか無効にするか自分で決めればいい。

---

## `encrypt` コマンド

`encrypt` コマンドを使用すると、ASFの暗号化方法を使用して任意の文字列を暗号化できます。 `<encryptionMethod>` は、 **[セキュリティ](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Security-ja-JP)** セクションで指定・説明されている暗号化方式のいずれかである必要があります。このコマンドは、セキュアなチャネル(ASFコンソールまたはIPCインターフェース、または専用のAPIエンドポイントを持つ)を通じて使用することをお勧めします。 機密情報が様々な第三者によって記録される可能性があるため(例えばSteamサーバーによって記録されるチャットメッセージなど)。

---

## `ハッシュ` コマンド

`hash` コマンドを使用すると、ASFのハッシュメソッドを使用して任意の文字列のハッシュを生成できます。 `<hashingMethod>` は、 **[セキュリティ](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Security-ja-JP)** セクションで指定・説明されているハッシュ化方式のいずれかである必要があります。このコマンドは、セキュアなチャネル(ASFコンソールまたはIPCインターフェース、または専用のAPIエンドポイントを持つ)を通じて使用することをお勧めします。 機密情報が様々な第三者によって記録される可能性があるため(例えばSteamサーバーによって記録されるチャットメッセージなど)。

---

## `input` コマンド

`input` コマンドは `Headless` モードでのみ使用できます。ASF がユーザー操作をサポートせずに実行されている場合に、**[IPC](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/IPC-ja-JP)** または Steam チャット経由で指定したデータを入力するために使用します。

一般的な構文は `入力 [Bots] <Type> <Value>` です。

`<Type>` は大文字小文字を区別せず、ASFによって認識される入力タイプを定義します。現在ASFは以下のタイプを認識しています：

| タイプ                     | 備考                                              |
| ----------------------- | ----------------------------------------------- |
| Login                   | `SteamLogin` ボットの config プロパティが設定されていない場合。      |
| パスワード                   | ボットの設定ファイルに `SteamPassword` 設定プロパティが指定されていない場合。 |
| SteamGuard              | 2FAを使用していない場合は、認証コードをメールに送信しました。                |
| SteamParentalCode       | `SteamLogin` ボットの config プロパティが設定されていない場合。      |
| TwoFactorAuthentication | モバイルから生成された2FAトークンです。2FAを使用していてもASF2FAではありません。  |

`<Value>` は、指定された型に設定された値です。現在、すべての値は文字列です。

### 例

2FAモード以外でSteamGuardによって保護されているボットがあるとしましょう。`ヘッドレス` が `true` に設定されているボットを起動します。

そのためには、以下のコマンドを実行する必要があります:

`start MySteamGuardBot` -> ボットはログインを試行しますが、AuthCode が必要なため失敗し、その後 `Headless` モードで実行されているため停止します。 Steam ネットワークに認証コードをメールで送信させるために必要です。必要がない場合。 私たちはこのステップを完全に飛ばします。

`input MySteamGuardBot SteamGuard ABCDE` -> `SteamGuard` 入力を、`MySteamGuardBot` ボットに対して `ABCDE` に設定します。もちろん、この場合 `ABCDE` は認証コードであり、メールで取得しました。

`start MySteamGuardBot` -> We start our (stopped) bot again. 今回は自動的に以前のコマンドで設定した認証コードを使用し、適切にログインし、消去します。

同じ方法で、2FA保護されたボットにアクセスすることができます(ASF 2FAを使用していない場合)、実行時に他の必要なプロパティを設定することもできます。

---

## 認識されたレアリティ

ASF は以下のレアリティを認識します:

| レアリティ       | 別名              |
| ----------- | --------------- |
| `Unknown`   |                 |
| `Common`    |                 |
| `Uncommon`  |                 |
| `Rare`      |                 |
| `Mythical`  | `Epic`          |
| `Legendary` | `Exotic`        |
| `Ancient`   | `Extraordinary` |
| `Immortal`  | `Contraband`    |
| `Arcana`    |                 |
| `Unusual`   |                 |

ASF希少性によって認識されない(上記の定義を除く)ことは、 `Unknown` として定義されます。