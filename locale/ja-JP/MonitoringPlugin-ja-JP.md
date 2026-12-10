# モニタリングプラグイン

`MonitoringPlugin` は公式 ASF **[プラグイン](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Plugins-ja-JP)** であり、**[Prometheus](https://prometheus.io)** 時系列データベースを介して ASF プロセスを監視できます。

---

## スクリーンショット

<details>
<summary>表示</summary>

![screenshot](https://github.com/JustArchiNET/ArchiSteamFarm/assets/1069029/46778d0b-1ee6-4dab-8645-eb179f09468e)

</details>

---

## 要件

**[技術的な制約](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Plugins-development-ja-JP#native-dependencies)** により、このプラグインには ASF の `generic` バリアントが必要です。

---

## プラグインを有効にする

ASFにはデフォルトでバンドルされている`MonitoringPlugin`は付属していませんが、すべてのASFリリースでオプションの追加として含まれています。使用している ASF のバージョンに対応する公式の \*\*[リリース]\(https\://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)\*\* からプラグインをダウンロードし、プラグイン専用の \`plugins/ArchiSteamFarm.OfficialPlugins.Monitoring\` ディレクトリを作成して、最後にそこへアーカイブを展開してください。

次回のASF起動時に、ログはプラグインが標準のASFロギングメカニズムを介して正常にロードされたことを示します。 IPCインターフェースで`/Api/metrics` URLに移動して確認することもできます。 IPCパスワードを使用している場合は、`/Api/metrics`のURLに`?password=<YourIPCPassword>`を追加するなど、適切な認証が必要です。表示されるコンテンツは以下のようになります:

```text
# TYPE asf_build_info gauge
# HELP asf_build_info Build information about ASF in form of label values
asf_build_info{variant="source",version="6.0.2.5"} 1 1713715703686

# TYPE asf_runtime_info gauge
# HELP asf_runtime_info Runtime information about ASF in form of label values
asf_runtime_info{framework=".NET 8.0.4",operating_system="Debian GNU/Linux trixie/sid",runtime="linux-x64"} 1 1713715703686
(...)
```

ASFとボットに関するメトリックには専用のプレフィックス「asf_」があります。 .NETランタイムやASFの`HttpClient`に関するその他のメトリックは、ユニバーサル.NETプロセスのルールに基づいて自動的に生成され、そのようなプレフィックスはありません。

---

## プロメテウスの設定

プラグインが正しく動作していることを確認したら、以下のように **[Prometheus](https://prometheus.io)** インスタンスにスクラップ設定を追加できます。

```yaml
scrape_configs:
  - job_name: ArchiSteamFarm
    metric_name_escaping_scheme: underscores # Prometheus V2.x を使用している場合は削除 - 詳細は以下を参照
    metrics_path: /Api/metrics
    params:
      password:
        - YourIPCPassword
    static_configs:
      - targets:
          - 127.0.0.1:1242
```

もちろん、ホストしている **[Prometheus](https://prometheus.io)** インスタンスが ASF の IPCインターフェースにアクセスできることを確認し、使用環境に合わせて `password` と `targets` を調整する必要があります。 IPCパスワードが設定されていない場合 (これは推奨されません)、`params` セクションの追加は省略できます。異なるIPCパスワードを持つ複数のASFインスタンスを実行している場合は、追加のスクレイプ構成を追加できます。 クエリパラメータをターゲットごとに設定することはできません。そうでなければ、同じパスワードを共有している場合は、複数の `targets` を宣言できます。

---

## Grafana ダッシュボード

プロメテウスによってメトリックが収集されると、**[Grafana](https://grafana.com)** を視覚化することができます。プラグインには `/grafana-ダッシュボードが付属しています。 標準的なIPCメカニズムによって提供されるson`ファイルなので、デフォルト設定でASFインスタンスを実行していると仮定します。 **[here](http://127.0.0.1:1242/grafana-dashboard.json)** をダウンロードできます。あるいは、**[repository](https://raw.githubusercontent.com/JustArchiNET/ArchiSteamFarm/main/ArchiSteamFarm.OfficialPlugins.Monitoring/overlay/all/www/grafana-dashboard.json)** から JSON ファイルを取得することもできます。

---

## Prometheus、Grafanaダッシュボードとメトリックエスケープスキーム

ASF は `V6.3.8.4` 以降、さまざまなメトリックエスケープ方式をサポートしており、`V6.3.9.4` 以降は統合された完全なソリューションを備えています (**[#3607](https://github.com/JustArchiNET/ArchiSteamFarm/issues/3607)** の一環として)。

残念ながら、Grafana ダッシュボードに関しては問題が発生します。 プロメテウスが解析するように正確なメトリック名が必要だからです ソフトウェアは`V2を使うかどうかに応じてデフォルトで2つの方法で動作します ` または `V3.x` バージョン。詳細は **[UTF-8 Prometheus docs](https://prometheus.io/docs/guides/utf8)** を参照してください。

Prometheus `V3.x`が広く採用されるのを待っている間(現在のガイドラインとしてdebian stable があります)、レガシーアプローチをお勧めします。

- Grafana ダッシュボードにはデフォルトでアンダースコア名が付いており、Prometheus `V2.x`で認識されています。
- Prometheus `V3.x`を使用する場合は、ASFスクレイプ設定の一部として`metric_name_escaping_scheme: underscores`を使用してください

なぜなら、Prometheus `V3.x`は従来のアプローチを使うように簡単に設定できますが、Prometheus \`V2。 ' は、新しいものを強制的に使用するジョブ固有のオプションがありません。

将来的には、Grafana ダッシュボードをリファクタリングして、新しい推奨されるデフォルトを使用するようにし、設定は不要になります。今日、それを行うことは、保証されていない古いPrometheusユーザーにとって問題を引き起こすでしょう。

もちろん、ASF自体のプラグインは、すべての異なるフォーマットオプションをサポートしています。 好きなものをいつでも選んで、Grafanaダッシュボードを自分で調整することができます。シンプルなワンライン設定変更のおすすめで簡単になります。