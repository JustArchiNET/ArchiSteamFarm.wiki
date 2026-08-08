# MonitoringPlugin

`MonitoringPlugin` is an official ASF **[plugin](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Plugins)**, which allows you to monitor ASF process via **[Prometheus](https://prometheus.io)** time-series database.

---

## Ảnh chụp màn hình

<details>
  <summary>Hiển thị</summary>

![screenshot](https://github.com/JustArchiNET/ArchiSteamFarm/assets/1069029/46778d0b-1ee6-4dab-8645-eb179f09468e)

</details>

---

## Yêu cầu

Due to **[technical constraints](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Plugins-development#native-dependencies)**, this plugin requires `generic` variant of ASF.

---

## Kích hoạt phần mở rộng

ASF theo mặc định **không** kèm sẵn `MonitoringPlugin`, nhưng nó được kèm như một phần tùy chọn tại mọi bản ra mắt của ASF. Download the plugin from the official **[release](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)** that matches your ASF version, then create a dedicated `plugins/ArchiSteamFarm.OfficialPlugins.Monitoring` directory for the plugin, and finally extract the archive there.

On the next launch of ASF, the logs will indicate that the plugin has been successfully loaded through standard ASF logging mechanism. You can also verify this by navigating to `/Api/metrics` URL in your IPC interface. If you are using IPC password, you'll need proper authorization, e.g. appending `?password=<YourIPCPassword>` to the `/Api/metrics` URL. The content you see should look similar to below:

```text
# TYPE asf_build_info gauge
# HELP asf_build_info Build information about ASF in form of label values
asf_build_info{variant="source",version="6.0.2.5"} 1 1713715703686

# TYPE asf_runtime_info gauge
# HELP asf_runtime_info Runtime information about ASF in form of label values
asf_runtime_info{framework=".NET 8.0.4",operating_system="Debian GNU/Linux trixie/sid",runtime="linux-x64"} 1 1713715703686
(...)
```

Metrics regarding ASF and the bots have dedicated prefix `asf_` in their name. Other metrics e.g. regarding the .NET runtime or ASF's `HttpClient` are automatically generated based on universal .NET process rules and do not carry such prefix.

---

## Tùy chỉnh Prometheus

Once you verified the plugin is working correctly, you can add a scrape configuration to your **[Prometheus](https://prometheus.io)** instance as such:

```yaml
scrape_configs:
  - job_name: ArchiSteamFarm
    metric_name_escaping_scheme: underscores # Remove if using Prometheus V2.x - read more below
    metrics_path: /Api/metrics
    params:
      password:
        - YourIPCPassword
    static_configs:
      - targets:
          - 127.0.0.1:1242
```

Naturally, you need to ensure that your hosted **[Prometheus](https://prometheus.io)** instance is able to reach ASF's IPC interface, adapt `password` and `targets` accordingly to your usage. If you do not have IPC password set (which is not recommended), you can skip the addition of the `params` section. In case you're running multiple ASF instances with different IPC passwords, you can add additional scrape configurations, one per instance, as the query parameters can not be set on a per-target basis. Otherwise, you can declare several `targets` if they share the same password.

---

## Bảng điều khiển Grafana

Sau khi số liệu của bạn đã được thu thập bởi Prometheus, bạn có thể sử dụng **[Grafana](https://grafana.com)** để trực quan hóa những dữ liệu đó. The plugin comes with `/grafana-dashboard.json` file served by standard IPC mechanisms, so assuming you're running your ASF instance with default settings, you can download it **[here](http://127.0.0.1:1242/grafana-dashboard.json)**. Alternatively, you can also grab the JSON file from our **[repository](https://raw.githubusercontent.com/JustArchiNET/ArchiSteamFarm/main/ArchiSteamFarm.OfficialPlugins.Monitoring/overlay/all/www/grafana-dashboard.json)** as well.

---

## Prometheus, Grafana dashboard and metrics escaping scheme

ASF supports various metrics escaping schemes since `V6.3.8.4`, with unified, complete solution starting from `V6.3.9.4` (as part of **[#3607](https://github.com/JustArchiNET/ArchiSteamFarm/issues/3607)**).

This unfortunately causes a slight issue in regards to our Grafana dashboard, since for that to work you need precise metric names as parsed by Prometheus, and that software behaves in two different ways by default depending on whether you use `V2.x` or `V3.x` version of it. See **[UTF-8 Prometheus docs](https://prometheus.io/docs/guides/utf8)** for more info.

While waiting for Prometheus `V3.x` to get widely adopted (with debian stable as current guideline), we recommend legacy approach, that is:

- Our Grafana dashboard comes with underscore names by default, that are recognized by Prometheus `V2.x`
- Use `metric_name_escaping_scheme: underscores` as part of ASF scrape config (as in example above), if using Prometheus `V3.x`

This is because, while Prometheus `V3.x` can be easily configured to use the legacy approach, Prometheus `V2.x` has no such job-specific option to force the new one to be used.

In the future, we'll likely refactor our Grafana dashboard to use the new recommended defaults, and the setting will no longer be required. Today doing that would cause issues for older Prometheus users, which is not warranted.

Of course, the plugin in ASF itself supports all different formatting options, so you can always pick the one you like and adapt the Grafana dashboard to it yourself - we're just making it easier for you with a simple one-line config change recommendation.