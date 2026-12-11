# コンパイル

コンパイルは、実行ファイルを作成するプロセスです。 ASF に独自の変更を加えたい場合や、何らかの理由で公式 **[リリース](https://github.com/JustArchiNET/ArchiSteamFarm/releases)** で提供されている実行ファイルを信頼できない場合は、自分でコンパイルすることになります。開発者ではなく一般ユーザーであれば、ほとんどの場合、コンパイル済みのバイナリを使用するのがよいでしょう。ただし、自分でコンパイルしたものを使用したい場合や、新しいことを学びたい場合は、このまま読み進めてください。

ASF は、必要なツールがすべて揃っていれば、現在サポートされているどのプラットフォームでもコンパイルできます。

---

## .NET SDK

プラットフォームに関係なく、ASF をコンパイルするには完全な .NET SDK (ランタイムだけではなく) が必要です。インストール手順については、 **[.NET ダウンロードページ](https://dotnet.microsoft.com/download)** を参照してください。お使いの OS に適したバージョンの .NET SDK をインストールする必要があります。インストールが正常に完了すると、`dotnet` コマンドが使用できるようになります。 `dotnet --info` で正常に動作するか確認できます。また、.NET SDK が ASF の **[ランタイム要件](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility-ja-JP#runtime-requirements)** を満たしていることも確認してください。

---

## コンパイル

適切なバージョンの .NET SDK が正常に動作していることを前提として、ASF のソースディレクトリ (クローン、またはダウンロードして展開した ASF リポジトリ) に移動し、以下を実行してください:

```shell
dotnet publish ArchiSteamFarm -c "Release" -o "out/generic"
```

Linux/macOS を使用している場合は、代わりに `cc.sh` スクリプトを使用することもできます。このスクリプトは、やや複雑な方法で同じ処理を行います。

コンパイルが正常に終了した場合は、 `ソースの` フレーバーの `out/generic` ディレクトリにASFがあります。これは公式の `generic` ASF ビルドと同じですが、セルフビルドに適した設定として、`UpdateChannel` と `UpdatePeriod` が強制的に `0` に設定されています。

### OS 固有

特別な必要性がある場合は、OS 固有の .NET パッケージを生成することもできます。通常はその必要はありません。先ほどコンパイルした `generic` 版は、コンパイル時に使用したインストール済みの .NET ランタイムで実行できるためです。それでも生成したい場合は、以下のように実行してください:

```shell
dotnet publish ArchiSteamFarm -c "Release" -o "out/linux-x64" -r "linux-x64" --self-contained
```

もちろん、`linux-x64` は、`win-x64` など、対象とする OS とアーキテクチャの組み合わせに置き換えてください。このビルドでもアップデートは無効になります。 `--self-contained` でビルドする場合は、オプションとしてさらに2つのスイッチを指定できます。`-p:PublishTrimmed=true` はトリミング済みのビルドを生成し、`-p:PublishSingleFile=true` は単一ファイルを生成します。両方を追加すると、私たちがビルドに使用している設定と同じになります。

### ASF-ui

上記の手順だけで ASF が完全に動作するビルドを用意できますが、*さらに*、グラフィカルな Web インターフェースである **[ASF-ui](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/IPC#asf-ui)** のビルドにも関心があるかもしれません。 ASF 側で必要なのは、ASF-ui のビルド出力を標準の `ASF-ui/dist` に配置し、その状態で ASF をビルドすることだけです (必要であれば再度)。

ASF-ui は ASF のソースツリーの一部として **[git サブモジュール](https://git-scm.com/book/en/v2/Git-Tools-Submodules)** になっています。必要なファイルが取得されないため、リポジトリは必ず `git clone --recursive` でクローンしてください。また、正常に動作する NPM が必要です。NPM は **[Node.js](https://nodejs.org)** に付属しています。 Linux/macOS を使用している場合は、`cc.sh` スクリプトの使用をおすすめします。このスクリプトは、ASF-ui のビルドと同梱を自動的に行います (可能な場合、つまり先ほど述べた要件を満たしている場合)。

`cc.sh` スクリプトに加えて、以下に簡略化したビルド手順も記載しています。追加のドキュメントについては、 **[ASF-ui リポジトリ](https://github.com/JustArchiNET/ASF-ui)** を参照してください。上記と同様に、ASF のソースツリーのディレクトリで、以下のコマンドを実行してください:

```shell
rm -rf "ASF-ui/dist" # ASF-ui は以前のビルド出力を自動的に削除しません

npm ci --prefix ASF-ui
npm run-script deploy --prefix ASF-ui

rm -rf "out/generic/www" # ビルド出力に古いファイルが残らないようにします
dotnet publish ArchiSteamFarm -c "Release" -o "out/generic" # または、上記の説明に従って必要に応じて変更します
```

これで、`out/generic/www` フォルダー内に ASF-ui のファイルがあるはずです。 ASF はそれらのファイルをブラウザーに配信できるようになります。

または、手動で、あるいは私たちのリポジトリを利用して ASF-ui をビルドし、その出力を手動で `${OUT}/www` フォルダーにコピーすることもできます。ここで `${OUT}` は、`-o` パラメーターで指定した ASF の出力フォルダーです。これはまさに ASF がビルドプロセスの一環として行っていることです。`ASF-ui/dist` (存在する場合) を `${OUT}/www` にコピーするだけで、特別な処理はありません。このように、必要に応じてビルド後に行うこともできます。

---

## 開発

ASF のコードを編集したい場合は、任意の .NET 互換 IDE を使用できます。ただし、IDE は必須ではなく、メモ帳で編集し、上記で説明した `dotnet` コマンドでコンパイルすることもできます。

ほかに適した選択肢がなければ、 **[JetBrains Rider](https://www.jetbrains.com/rider)** と **[Visual Studio Code](https://code.visualstudio.com/download)** をおすすめします。前者は ASF チーム自身が愛用している IDE で、後者は有力な代替手段です。どちらのプログラムもクロスプラットフォームに対応しており、Linux、macOS、Windows で利用できます。

---

## タグ

`main` ブランチは、そもそも正常にコンパイルできる状態や、ASF を問題なく実行できる状態であることは保証されていません。 **[リリースサイクル](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Release-cycle-ja-JP)** で述べているように、これは開発ブランチだからです。 ASF をソースからコンパイルまたは参照したい場合は、その目的に適した **[タグ](https://github.com/JustArchiNET/ArchiSteamFarm/tags)** を使用してください。これにより、少なくとも正常にコンパイルできることが保証され、問題なく実行できる可能性も非常に高くなります（そのビルドが安定版リリースとしてマークされている場合）。ソースツリーの現在の「健全性」を確認するには、私たちの CI - **[GitHub](https://github.com/JustArchiNET/ArchiSteamFarm/actions/workflows/ci.yml?query=branch%3Amain)** を利用できます。

---

## 公式リリース

ASF の公式リリースは、 **[GitHub](https://github.com/JustArchiNET/ArchiSteamFarm/actions)** によって、ASF の **[ランタイム要件](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility-ja-JP#runtime-requirements)** を満たす最新の .NET SDK を使用してコンパイルされています。テストに合格した後、すべてのパッケージはリリースとして同じく GitHub 上にデプロイされます。 GitHub はすべてのビルドに公式の公開ソースコードを使用しており、GitHub のアーティファクトとリリースアセットのチェックサムを比較できるため、透明性も保証されます。 ASF の開発者は、非公開の開発作業やデバッグを除き、自らビルドのコンパイルや公開を行うことはありません。

上記に加えて、ASF のメンテナーは追加のセキュリティ対策として、ビルドのチェックサムを手動で検証し、GitHub から独立したリモート ASF サーバー上で公開します。この手順は、既存の ASF インスタンスがそのリリースを自動更新の有効な候補とみなすために必須です。