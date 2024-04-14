# Note

Monitoring plugin is not available just yet, this is a pre-release wiki page.

---

# MonitoringPlugin

`MonitoringPlugin` is an official ASF **[plugin](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Plugins)**, which allows you to monitor ASF process via **[Prometheus](https://prometheus.io)** time-series database.

---

## Screenshots

<details>
  <summary>Show</summary>

  ![image](https://github.com/JustArchiNET/ArchiSteamFarm/assets/1069029/8100abf6-8909-48e5-91e1-c0d5fe18f1ca)
  ![image2](https://github.com/JustArchiNET/ArchiSteamFarm/assets/1069029/5d50371e-eb74-4929-a165-3785ce57c6d4)
  ![image3](https://github.com/JustArchiNET/ArchiSteamFarm/assets/1069029/ce30a1d3-ee18-4825-b212-7859c912d32e)
  ![image4](https://github.com/JustArchiNET/ArchiSteamFarm/assets/1069029/7e9441ef-8c55-43bc-9a84-b7c6ee3efc85)
  ![image5](https://github.com/JustArchiNET/ArchiSteamFarm/assets/1069029/31aca8bc-2627-4061-a203-3ef4d0b3e9be)
</details>

---


## Requirements

Due to **[technical constraints](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Plugins-development#native-dependencies)**, this plugin requires `generic` variant of ASF.

---

## Enabling the plugin

ASF does **not** come with `MonitoringPlugin` bundled by default, however, it's included as optional addition in every ASF release. Download the plugin from the official **[release](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)** that matches your ASF version, then create a dedicated `plugins/ArchiSteamFarm.OfficialPlugins.Monitoring` directory for the plugin, and finally extract the archive there.

On the next launch of ASF, the logs will indicate that the plugin has been successfully loaded through standard ASF logging mechanism. You can also verify this by navigating to `/Api/metrics` URL in your IPC interface. If you are using IPC password, you'll need proper authorization, e.g. appending `?password=<YourIPCPassword>` to the `/Api/metrics` URL. The content you see should look similar to below:

```text
# TYPE asf_ipc_banned_ips gauge
# HELP asf_ipc_banned_ips Number of IP addresses currently banned by ASFs IPC module
asf_ipc_banned_ips{otel_scope_name="ArchiSteamFarm",otel_scope_version="6.0.1.21"} 0 1712215803518
# TYPE asf_active_plugins gauge
# HELP asf_active_plugins Number of plugins currently loaded in ASF
asf_active_plugins{otel_scope_name="ArchiSteamFarm",otel_scope_version="6.0.1.21"} 4 1712215803518
# TYPE asf_bots gauge
# HELP asf_bots Number of bots that are currently loaded in ASF
asf_bots{otel_scope_name="ArchiSteamFarm",otel_scope_version="6.0.1.21",state="configured"} 5 1712215803518
asf_bots{otel_scope_name="ArchiSteamFarm",otel_scope_version="6.0.1.21",state="online"} 4 1712215803518
asf_bots{otel_scope_name="ArchiSteamFarm",otel_scope_version="6.0.1.21",state="offline"} 1 1712215803518
asf_bots{otel_scope_name="ArchiSteamFarm",otel_scope_version="6.0.1.21",state="farming"} 0 1712215803518
(...)
```

Metrics regarding ASF and the bots have dedicated prefix `asf_` in their name. Other metrics e.g. regarding the .NET runtime or ASF's `HttpClient` are automatically generated based on universal .NET process rules and do not carry such prefix.

---

## Prometheus config

Once you verified the plugin is working correctly, you can add a scrape configuration to your **[Prometheus](https://prometheus.io)** instance as such:

```yaml
scrape_configs:
  - job_name: ArchiSteamFarm
    metrics_path: /Api/metrics
    params:
      - password:
          - YourIPCPassword
    static_configs:
      - targets:
          - 127.0.0.1:1242
```

Naturally, you need to ensure that your hosted **[Prometheus](https://prometheus.io)** instance is able to reach ASF's IPC interface, adapt `password` and `targets` accordingly to your usage. If you do not have IPC password set (which is not recommended), you can skip the addition of the `params` section. In case you're running multiple ASF instances with different IPC passwords, you can add additional scrape configurations, one per instance, as the query parameters can not be set on a per-target basis. Otherwise, you can declare several `targets` if they share the same password.

---

## Grafana dashboard

Once your metrics are gathered by Prometheus, it's possible to use **[Grafana](https://grafana.com)** for visualization. The plugin comes with `/grafana-dashboard.json` file served by standard IPC mechanisms, so assuming you're running your ASF instance with default settings, you can download it **[here](http://127.0.0.1:1242/grafana-dashboard.json)**. Alternatively, you can grab the JSON file also from our **[repository](https://raw.githubusercontent.com/JustArchiNET/ArchiSteamFarm/main/ArchiSteamFarm.OfficialPlugins.Monitoring/overlay/all/www/grafana-dashboard.json)** as well.