# MonitoringPlugin

`MonitoringPlugin` é um **[plugin](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Plugins-pt-BR)** oficial do ASF, que permite que você monitore o processo do ASF através do **[Prometheus](https://prometheus.io)** que é um banco de dados de cronogramas.

---

## Capturas de tela

<details>
  <summary>Mostrar</summary>

![screenshot](https://github.com/JustArchiNET/ArchiSteamFarm/assets/1069029/46778d0b-1ee6-4dab-8645-eb179f09468e)

</details>

---

## Requisitos

Devido a **[restrições técnicas](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Plugins-development-pt-BR#dependências-nativas)**, este plugin requer a variante `generic` do ASF.

---

## Ativando o Plugin

O ASF **não** vem com o `MonitoringPlugin` agrupado por padrão, no entanto, ele está incluso como adição opcional toda versão do ASF. Baixe o plugin da **[versão oficial](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)** que corresponda à sua versão do ASF, depois crie um diretório dedicado `plugins/ArchiSteamFarm.OfficialPlugins.Monitoring` para o plugin e, por fim, extraia o arquivo compactado nesse local.

Na próxima inicialização do ASF, os logs indicarão que o plugin foi carregado com sucesso através do mecanismo padrão de logs do ASF. Você também pode verificar isso navegando até a URL `/Api/metrics` na sua interface IPC. Se você está usando a senha IPC, você precisará de autorização adequada, acrescentando `?password=<YourIPCPassword>` à URL `/Api/metrics`. O conteúdo que você vê deve se parecer com o mesmo conteúdo abaixo:

```text
# TYPE asf_build_info gauge
# HELP asf_build_info Build information about ASF in form of label values
asf_build_info{variant="source",version="6.0.2.5"} 1 1713715703686

# TYPE asf_runtime_info gauge
# HELP asf_runtime_info Runtime information about ASF in form of label values
asf_runtime_info{framework=".NET 8.0.4",operating_system="Debian GNU/Linux trixie/sid",runtime="linux-x64"} 1 1713715703686
(...)
```

Métricas do ASF e os bots dedicaram o prefixo `asf_` no seu nome. Outras métricas, como as relacionadas ao runtime do .NET ou ao `HttpClient` do ASF, são geradas automaticamente com base nas regras universais de processo do .NET e não possuem esse prefixo.

---

## Configuração do Prometheus

Depois de verificar que o plugin está funcionando corretamente, você pode adicionar uma configuração de scrape (coleta) à sua instância do **[Prometheus](https://prometheus.io)** da seguinte maneira:

```yaml
scrape_configs:
  - job_name: ArchiSteamFarm
    metric_name_escaping_scheme: underscores # Remova se estiver usando Prometheus V2. - leia mais abaixo
    metrics_path: /Api/metrics
    params:
      senha:
        - YourIPCPassword
    static_configs:
      - alvos:
          - 127. .0.1:1242
```

Naturalmente, você precisa garantir que sua instância do **[Prometheus](https://prometheus.io)** hospedada seja capaz de acessar a interface IPC do ASF, adaptando a `password` e `targets` de acordo com o seu uso. Caso você não definiu uma senha para o IPC (o que não é recomendado), pode pular a adição da seção `params`. Caso você esteja executando várias instâncias do ASF com senhas de IPC diferentes, você pode adicionar configurações de scrape (coleta) adicionais, uma para cada instância, pois os parâmetros de consulta não podem ser definidos individualmente para cada destino. Caso contrário, você pode declarar vários `targets` se eles compartilharem a mesma senha.

---

## Painel do Grafana

Uma vez que suas métricas são coletadas pelo Prometheus, é possível usar o **[Grafana](https://grafana.com)** para visualização. O plugin vem com o arquivo `/grafana-dashboard.json` servido pelos mecanismos padrão do IPC, então, assumindo que você está executando sua instância do ASF com as configurações padrão, você pode baixá-lo **[aqui](http://127.0.0.1:1242/grafana-dashboard.json)**. Alternativamente, você também pode obter o arquivo JSON do nosso **[repositório](https://raw.githubusercontent.com/JustArchiNET/ArchiSteamFarm/main/ArchiSteamFarm.OfficialPlugins.Monitoring/overlay/all/www/grafana-dashboard.json)**.

---

## Prometheus, painel Grafana e sistema de métricas para escapar

O ASF suporta várias métricas escapando desde `V6.3.8.4`, com uma solução completa e unificada, começando em `V6.3.9.4` (como parte de **[#3607](https://github.com/JustArchiNET/ArchiSteamFarm/issues/3607)**).

Infelizmente, isto causa uma ligeira questão no que se refere ao nosso painel de controlo do Grafana. para que isso funcione você precisa de nomes métricos precisos, como analisado pelo Prometheus, e esse software se comporta de duas maneiras diferentes por padrão, dependendo se você usa o `V2. Versão `ou `V3.x` dela. Veja **[UTF-8 Prometheus docs](https://prometheus.io/docs/guides/utf8)** para mais informações.

Enquanto esperamos que Prometheus `V3.x` seja amplamente adotado (com debian estável como o guia atual), recomendamos a abordagem antiga, que é:

- Nosso painel Grafana vem com nomes de sublinhado por padrão, que são reconhecidos pelo Prometheus `V2.x`
- Use `metric_name_escaping_scheme: underscores` como parte da configuração de scrape do ASF (como por exemplo acima), se usando Prometheus `V3.x`

Isto porque, enquanto Prometheus `V3.x` pode ser facilmente configurado para usar a abordagem legada, Prometheus `V2. ` não tem uma opção de emprego tão específica para forçar o novo a ser usado.

No futuro, iremos provavelmente refatorar nosso painel Grafana para usar os novos padrões recomendados, e a configuração não será mais necessária. Hoje, isso causaria problemas aos mais velhos utilizadores Prometeus, o que não se justifica.

Claro, o plugin no ASF suporta todas as diferentes opções de formatação, então você sempre pode escolher qual quiser e adaptar o painel do Grafana a ele mesmo - só estamos facilitando o processo com uma recomendação simples de configuração em uma linha.