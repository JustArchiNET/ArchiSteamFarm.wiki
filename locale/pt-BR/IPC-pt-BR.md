# IPC

O ASF inclui sua própria interface IPC que pode ser usada para maior interação com o processo. IPC significa **[comunicação entre processos](https://pt.wikipedia.org/wiki/Comunica%C3%A7%C3%A3o_entre_processos)** e, na definição mais simples, é a "interface web do ASF" baseada no **[servidor HTTP Kestrel](https://learn.microsoft.com/aspnet/core/fundamentals/servers/kestrel)** que pode ser usada para uma integração adicional com o processo, tanto como um frontend para o usuário final (ASF-ui), quanto como um backend para integrações de terceiros (ASF API).

O IPC pode ser usado para muitas coisas diferentes, dependendo de suas necessidades e habilidades. Por exemplo, você pode usá-lo para ver o status do ASF e de todos os bots, enviar comandos ASF, buscar e editar a configuração global ou dos bots, adicionar novos bots, excluir bots existentes, adicionar keys para o **[BGR](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Background-games-redeemer-pt-BR)** ou acessar o arquivo de log do ASF. Todas essas ações são expostas pela nossa API, o que significa que você pode codificar suas próprias ferramentas e scripts que serão capazes de se comunicar com o ASF e influenciá-lo durante o tempo de execução. Além disso, ações selecionadas (como o envio de comandos) também são implementadas em nosso ASF-ui que permite que você tenha acesso fácil através de uma interface web amigável.

---

# Uso

A menos que você tenha desabilitado manualmente o IPC através da **[propriedade de configuração global](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#global-config)** do `IPC`, ele estará habilitado por padrão. O ASF indicará a execução do IPC em seu log que você pode usar para verificar se a interface IPC foi iniciada corretamente:

```text
INFO|ASF|Start() Iniciando o servidor IPC...
INFO|ASF|Start() Servidor IPC pronto!
```

O servidor http do ASF agora vai escutar nos endpoints selecionados. Se você não fornecer um arquivo de configuração personalizado para IPC, ele será `localhost`, ambos baseados em IPv4 **[127.0.0.1](http://127.0.0.1:1242)** e baseados em IPv6 **[[::1]](http://[::1]:1242)** na porta padrão `1242`. Você pode acessar nossa interface IPC através dos links acima, mas somente na mesma máquina que executa o processo ASF.

A interface IPC do ASF pode ser acessada de três maneiras diferentes dependendo de como você planeja usá-lo.

No nível mais baixo há o **[ASF API](#asf-api)** que é o núcleo da nossa interface IPC e permite que todo o resto opere. Isso é o que você quer usar em suas próprias ferramentas, utilitários e projetos a fim de comunicar-se diretamente com o ASF.

No nível médio há a nossa **[documentação Swagger](#documentação-Swagger)** que atua como uma interface para o API do ASF. Ela apresenta uma documentação completa para a API do ASF que também permite que você o acesse mais facilmente. Isso é o que você quer checar se você está planejando escrever uma ferramenta, utilitário ou outros projetos supostos a se comunicarem com o ASF por meio da API.

No nível mais alto há a **[ASF-ui](#asf-ui)** que é baseada no nosso API do ASF e fornece uma forma amigável de executar várias ações do ASF. Essa é nossa interface IPC padrão desenvolvida para usuários finais, e um exemplo perfeito do que você pode criar com a API do ASF. Se você quiser, você pode usar sua própria interface web com o ASF, especificando o caminho com o **[](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Command-line-arguments-pt-BR#argumentos)** `--path` e utilizando a pasta `www` localizada lá.

---

# ASF-ui

A ASF-ui é um projeto da comunidade que busca criar uma interface gráfica web amigável para usuários finais. Para alcançar isso, ela age como um frontend para o nosso **[ASF API](#asf-api)**, permitindo que você faça várias ações com facilidade. Essa é a interface padrão do usuário que acompanha o ASF.

Como mencionado acima, a ASF-ui é um projeto da comunidade que não é mantido pelos principais desenvolvedores do ASF. Ela segue seu próprio fluxo de desenvolvimento no **[ASF-ui](https://github.com/JustArchiNET/ASF-ui)** que deve ser usado para todas as questões relacionadas a ela, tais como problemas, relatórios de bugs e sugestões.

Você pode usar o ASF-ui para o gerenciamento em geral do processo do ASF. Ele permite por exemplo gerenciar bots, editar configurações, enviar comandos, entre outras funcionalidades normalmente disponíveis através do ASF.

![ASF-ui](https://raw.githubusercontent.com/JustArchiNET/ASF-ui/main/.github/previews/bots.png)

---

# ASF API

Nossa API do ASF é uma típica API web **[RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer)** que é baseada em JSON como formato principal de dados. Estamos fazendo nosso melhor para descrever precisamente a resposta, usando tanto códigos de status HTTP (se for o caso), bem como uma resposta que você pode analisar por sua conta a fim de saber se a solicitação foi bem-sucedida e, se não, por que.

Nossa API do ASF pode ser acessada enviando solicitações apropriadas para determinados `/Api` endpoints. Você pode usar esses API endpoints para criar seus próprios scripts auxiliares, ferramentas, interfaces gráficas e afins. Isso é exatamente o que a nossa ASF-ui faz, e qualquer outra ferramentas podem conseguir o mesmo. O API do ASF é oficialmente suportado e mantido pela equipe principal do ASF.

Para uma documentação completa de endpoints disponíveis, descrições, solicitações, respostas, códigos de status http e tudo o mais em relação a ASF do API, consulte a **[documentação swagger](#documentação-swagger)**.

![ASF API](https://github.com/user-attachments/assets/08c3d4ad-ea77-403d-a18a-b75c3d0a3097)


---

# Configuração personalizada

Nossa interface IPC oferece suporte a arquivo de configuração extra, ele deve ser colocado na pasta `config` com o nome `IPC.config`.

Quando disponível, este arquivo especifica configurações avançadas do servidor http Kestrel do ASF, juntamente com outros ajustes relacionados ao IPC. A menos que você tenha uma necessidade específica, não há nenhuma razão para você usar esse arquivo, já que o ASF já está usando padrões razoáveis.

O arquivo de configuração baseia-se na seguinte estrutura JSON:

```json
{
    "Kestrel": {
        "Endpoints": {
            "example-http4": {
                "Url": "http://127. 0,0. :1242"
            },

            "exemplo-http6": {
                "Url": "http://[::1]:1242"
            },

            "exemplo-https4": {
                "Url": "https://127. 0,0. :1242",

                "Certificado": {
                    "Path": "/path/to/certificate. fx",
                    "Senha": "senhaToPfxFileAbove"
                }
            },

            "exemplo-https6": {
                "Url": "https://[::1]:1242",

                "Certificado": {
                    "Path": "/caminho/para/certificado. fx",
                    "Senha": "senhaToPfxFileAbove"
                }
            },

            "exemplo-unix-socket": {
                "Url": "http://unix:/run/asf-asf/asf. ock"
            }
        },

        "KnownNetworks": [
            "10. .0.0/8",
            "172. 6.0.0/12",
            "192.168.0. /16"
        ],

        "PathBase": "/"
    }
}
```

`Endpoints` - Esta é uma coleção de endpoints, cada endpoint tendo seu próprio nome exclusivo (como `exemplo-http4`) e a propriedade `Url` que especifica o endereço de escuta `Protocol://Host:Port`. Por padrão, o ASF ouve nos endereços http IPv4 e IPv6, mas nós adicionamos exemplos http para você usar caso necessário. Você deve declarar apenas os endpoints que você precisa, nós incluímos vários exemplos acima para que você possa editá-los mais facilmente.

`Host` aceita tanto`localhost`, um endereço IP fixo da interface que deve ouvir em (IPv4/IPv6), ou o valor `*` que liga o servidor http do ASF a todas as interfaces disponíveis. Usar outros valores como `mydomain.com` ou `192.168.0.*` tem o mesmo valor que usar o `*`, não há filtro de IP implementado, portanto, seja extremamente cuidadoso quando usar valores de `Host` que permitem acesso remoto. Fazer isso vai permitir o acesso a interface IPC do ASF de outros computadores, que pode causar um risco na segurança. Nós recomendamos fortemente usar **ao menos **`IPCPassword` (e de preferência seu firewall também) nesse caso.

`KnownNetworks` - Esta variável **opcional** especifica os endereços de rede que consideramos confiáveis. Por padrão, o ASF está configurado para confiar na interface de loopback (`localhost`, mesma máquina) **apenas**. Esta propriedade é usada de duas maneiras. Primeiramente, se você omitir `IPCPassword`, então permitiremos que apenas máquinas de redes conhecidas tenham acesso a API do ASF, e negaremos todas as outras como medida de segurança. Em segundo lugar, essa propriedade é crucial em relação aos proxies reversos que acessam o ASF, já que o ASF honrará seus cabeçalhos somente se o servidor de proxy reverso for de redes conhecidas. Honrar os cabeçalhos é crucial em relação ao mecanismo anti-bruteforce do ASF, pois ao invés de banir o proxy reverso em caso de um problema, ele irá banir o IP especificado pelo proxy reverso como fonte da mensagem original. Tenha muito cuidado com as redes que você especifica aqui, pois isso permite um potencial ataque de falsificação de IP e acesso não autorizado caso a máquina confiável esteja comprometida ou incorretamente configurada.

`PathBase` - Esse é o diretório base **opcional** que será usado pela interface IPC. O padrão é `/` e não deve ser necessário modificar para a maioria dos casos de uso. Mudar essa propriedade fará com que a interface IPC seja hospedada em um prefixo personalizado, por exemplo `http://localhost:1242/MeuPrefixo` ao invés de apenas `http://localhost:1242`. Usar um `PathBase` personalizado pode ser desejável em combinação com uma configuração específica de proxy reverso, onde você quer que o proxy funcione apenas em uma URL específica, por exemplo `meudomínio.com/ASF` ao invés de todo o domínio `meudomínio.com`. Normalmente isso exigiria que você escrevesse uma regra de reescrita para seu servidor web que poderia mapear `meudomínio.com/ASF/Api/X` -> `localhost:1242/Api/X`, mas em vez disso você pode definir um `PathBase` personalizado como `/ASF` e obter uma configuração mais fácil como `meudomínio.com/ASF/Api/X` -> `localhost:1242/ASF/Api/X`.

A menos que você realmente precise especificar um caminho base personalizado, é melhor deixá-lo padrão.

## Configurações de exemplo

### Alterando a porta padrão

A configuração a seguir muda a porta padrão de escuta do ASF de `1242` para `1337`. Você pode escolher qualquer porta que você quiser, mas nós recomendamos o intervalo entre `1024-32767`, pois as outras portas normalmente já são **[registradas](https://en.wikipedia.org/wiki/Registered_port)**, e podem por exemplo, exigir acesso `root` no Linux.

```json
{
    "Kestrel": {
        "Endpoints": {
            "HTTP4": {
                "Url": "http://127. 0,0. :1337"
            },

            "HTTP6": {
                "Url": "http://[::1]:1337"
            }
        }
    }
}
```

---

### Habilitando acesso de todos os IPs

A configuração à seguir permite acesso remoto de todas as fontes, portanto você **deve se certificar que leu e entendeu nosso aviso de segurança sobre isso**, disponível acima.

```json
{
    "Kestrel": {
        "Endpoints": {
            "HTTP": {
                "Url": "http://*:1242"
            }
        }
    }
}
```

Se você não precisa de acesso vindo de todos os locais, mas apenas de sua LAN, por exemplo, é uma ideia muito melhor verificar o endereço IP local da máquina que hospeda o ASF, por exemplo `192.168.0.10` e usá-lo em vez de `*` no exemplo de configuração acima. Infelizmente, isso só é possível se o endereço da sua LAN for sempre o mesmo, caso contrário, você provavelmente terá resultados mais satisfatórios com `*` e seu próprio firewall, além de permitir que apenas sub-redes locais acessem a porta da ASF.

---

### Usando soquete unix em vez de TCP

Soquetes Unix são suportados em plataformas não-janelas. O abaixo funcionará da caixa se você estiver usando nosso usuário **[systemd service](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Management#systemd-service-for-linux)** sob `asf`. Caso contrário, adapte o caminho às suas necessidades.

```json
{
    "Kestrel": {
        "Endpoints": {
            "Unix": {
                "Url": "http://unix:/run/asf-asf/asf.sock"
            }
        }
    }
}
```

O ASF tem uma lógica personalizada que automaticamente `chmod` o soquete unix para `0666` após a criação. Se por acaso isso for indesejado, recomendamos modificar a permissão da pasta subjacente do socket, por exemplo usando `RuntimeDirectoryMode=0700` em **[systemd override](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Management#overriding-part-of-the-service-unit)** em `[Service]`.

Sockets Unix podem ser usados como alternativa aos sockets TCP padrão em softwares selecionados que oferecem suporte a esse tipo de comunicação, por exemplo, como servidor upstream para diversos mecanismos de **[proxy reverso](#can-i-use-asfs-ipc-behind-a-reverse-proxy-such-as-apache-or-nginx)**.

---

# Autenticação

A interface ASF do IPC não requer qualquer tipo de autenticação por padrão, já que `IPCPassword` é definido como `null`. No entanto, se `IPCPassword` for definido com qualquer valor não-vazio, todas as chamadas à API do ASF vão requerer a senha correspondente definida em `IPCPassword`. Se você omitir a autenticação ou entrar com uma senha errada, você terá o erro `401 - Unauthorized` erro. Após 5 tentativas de autenticação não sucedidas (senha incorreta), você será temporariamente bloqueado com o erro `403 - Forbidden`.

A autenticação pode ser feita de duas formas diferentes.

## `Authentication` (autenticação) de cabeçalho

Em geral, você deve utilizar **[cabeçalhos de requisição HTTP](https://pt.wikipedia.org/wiki/Lista_de_campos_de_cabe%C3%A7alho_HTTP)**, configurando o campo `Authentication` com sua senha como valor. A maneira de fazer isso depende da ferramenta que você está usando para acessar a interface IPC do ASF, por exemplo, se você estiver usando `curl`, então você deve adicionar `-H 'Authentication: MyPassword'` como um parâmetro. Dessa forma a autenticação será passada nos cabeçalhos da solicitação, onde ele de fato deve ocorrer.

## Parâmetro `password` na string de consulta

Como alternativa você pode acrescentar o parâmetro `password` ao final da URL você está prestes a chamar, por exemplo, chamando `/Api/ASF?password=MyPassword` em vez de apenas `/Api/ASF`. Essa abordagem é boa o suficiente, mas obviamente ele expõe sua senha, o que não é necessariamente adequado. Além disso, é um argumento extra na sequência de consulta, o que desorganiza a aparência da URL e da impressão que se aplica somente a essa URL, enquanto a senha se aplica a toda comunicação do API do ASF.

---

Há suporte para ambas as formas e a escolha é totalmente sua em qual usar. Recomendamos usar cabeçalhos HTTP sempre que possível, já que esse tipo de uso é mais apropriado que uma string de consulta. No entanto, apoiamos a sequência de caracteres de consulta, principalmente por causa de várias limitações relacionadas com solicitações de cabeçalhos. Um bom exemplo inclui falta de cabeçalhos personalizados ao iniciar uma conexão de WebSockets em javascript (mesmo que seja completamente válido de acordo com a RFC). Nesta situação uma string de consulta é a única forma de autenticar.

---

# Documentação Swagger

Nossa interface IPC, da API do ASF e do ASF-ui também inclui documentação Swagger, que está disponível em `/swagger` **[URL](http://localhost:1242/swagger)**. A documentação Swagger serve como um intermediário entre a nossa implementação de API e outras ferramentas que a usam (por exemplo, ASF-ui). Ele fornece uma documentação completa e disponibilidade de todos os API endpoints nas especificações do **[OpenAPI](https://swagger.io/resources/open-api)** que pode ser facilmente usada por outros projetos, permitindo que você escreva e teste a API do ASF com facilidade.

Além de usar nossa documentação Swagger como uma especificação completa do API do ASF, você pode também usá-lo como uma maneira amigável de executar vários API endpoints, principalmente aqueles que não são implementados pelo ASF-ui. Como nossa documentação Swagger é gerada automaticamente a partir código ASF, você tem a garantia de que a documentação estará sempre atualizada com os endpoints de API inclusos na sua versão do ASF.

![Documentação Swagger](https://github.com/user-attachments/assets/ce998e08-f5db-46b0-a9e8-e6b69abd94bb)


---

# Perguntas frequentes (FAQ)

### A interface IPC do ASF é segura?

Por padrão o ASF escuta apenas nos endereços `localhost`, o que significa que acessar o IPC do ASF de qualquer outro computador **é impossível**. A menos que você modifique os endpoints padrão, um invasor precisaria de um acesso direto ao seu computador acessar o IPC do ASF, portanto ele é tão seguro quanto possível e não há possibilidade de outra pessoa acessá-lo, até mesmo de sua própria rede doméstica.

No entanto, se você decidir mudar os endereços padrão do `localhost`, então você deve configurar regras de firewall adequadas **por sua conta** para permitir apenas IPs autorizados a acessar a interface de IPC do ASF. Além de fazer isso, você precisará configurar `IPCPassword`, já que o ASF recusará outras máquinas de acessarem ASF API sem esta configuração, cujo adiciona outra camada de segurança extra. Você também pode querer rodar a interface IPC do ASF sob um proxy reverso nesse caso, que será melhor explicado abaixo.

### Posso acessar o API do ASF pelas minhas próprias ferramentas ou userscripts?

Sim, é para isso que a API do ASF foi desenvolvida e você pode usar qualquer coisa capaz de enviar uma solicitação HTTP para acessá-lo. Userscripts locais seguem a lógica **[CORS](https://pt.wikipedia.org/wiki/Cross-origin_resource_sharing)**, e permitimos o acesso a eles de todas as origens (`*`), contanto que uma `IPCPassword` (senha IPC) seja definida, como uma medida de segurança extra. Isso permite que você execute várias solicitações autenticadas da API do ASF, sem permitir que scripts potencialmente mal-intencionados façam isso automaticamente (já que eles precisariam saber sua `IPCPassword` (senha) para fazer isso).

### Posso acessar o IPC do ASF remotamente, de outro computador por exemplo?

Sim, recomendamos usar um proxy reverso para isso. Dessa forma você pode acessar seu servidor web como de costume, o qual então acessará o IPC do ASF no mesmo computador. Alternativamente, se você não quiser executar com um proxy reverso, pode usar uma **[configuração personalizada](#habilitando-acesso-de-todos-os-ips)** com a URL apropriada para isso. Por exemplo, se seu computador estiver em uma VPN com o endereço `10.8.0.1`, então você pode configurar `http://10.8.0.1:1242` como URL de escuta na configuração do IPC, o que habilitaria o acesso IPC de dentro da sua VPN privada, mas não de outro lugar.

### Posso usar o IPC do ASF atrás de um proxy reverso como Apache ou Nginx?

**Sim**, nosso IPC é totalmente compatível com tal configuração, então você também pode usá-lo com suas próprias ferramentas para maior segurança e compatibilidade, se quiser. Em geral, o servidor http Kestrel do ASF é muito seguro e não possui nenhum risco ao ser conectado diretamente à internet, mas colocá-lo atrás de um proxy reverso como Apache ou Nginx pode fornecer funcionalidades extras que não seria possível conseguir de outra forma, como garantir a interface do ASF com uma **[autenticação básica](https://en.wikipedia.org/wiki/Basic_access_authentication)**.

Segue abaixo um exemplo de configuração Nginx. Incluímos uma definição completa, completa, mas minimalista. Consulte a **[documentação nginx](https://nginx.org/en/docs)** se você precisar de mais explicações.

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

upstream asf-server {
    # Você também pode usar um unix socket, se estiver habilitado, por exemplo unix:/run/asf-asf/asf.sock
    server 127.0.0.1:1242;
}

server {
    listen *:443 ssl;

    ssl_certificate /path/to/your/fullchain.pem;
    ssl_certificate_key /path/to/your/privkey.pem;
    ssl_trusted_certificate /path/to/your/chain.pem;

    server_name asf.mydomain.com;

    location ~* /Api/NLog {
        proxy_pass http://asf-server;

        # Os cabeçalhos X devem sempre ser especificados ao encaminhar requisições para o ASF
        # Eles são essenciais para identificar corretamente o IP original, permitindo que o ASF, por exemplo, bloqueie os verdadeiros infratores em vez do seu servidor nginx
        # Especificá-los permite que o ASF resolva corretamente os endereços IP dos usuários que fazem as requisições, fazendo o nginx funcionar como um proxy reverso
        # Não especificá-los fará o ASF tratar o seu nginx como o cliente, e o nginx atuará como um proxy tradicional nesse caso
        # Se você não puder hospedar o serviço nginx na mesma máquina do ASF, provavelmente vai querer definir KnownNetworks de forma adequada além desses cabeçalhos
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Host $http_host;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Adicionamos essas 3 opções extras para o proxy de websockets, veja https://nginx.org/en/docs/http/websocket.html
        proxy_http_version 1.1;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Upgrade $http_upgrade;
    }

    location / {
        proxy_pass http://asf-server;

        # Os cabeçalhos X devem sempre ser especificados ao encaminhar requisições para o ASF
        # Eles são essenciais para identificar corretamente o IP original, permitindo que o ASF, por exemplo, bloqueie os verdadeiros infratores em vez do seu servidor nginx
        # Especificá-los permite que o ASF resolva corretamente os endereços IP dos usuários que fazem as requisições, fazendo o nginx funcionar como um proxy reverso
        # Não especificá-los fará o ASF tratar o seu nginx como o cliente, e o nginx atuará como um proxy tradicional nesse caso
        # Se você não puder hospedar o serviço nginx na mesma máquina do ASF, provavelmente vai querer definir KnownNetworks de forma adequada além desses cabeçalhos
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Host $http_host;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Segue abaixo um exemplo de configuração Apache. Consulte a **[documentação](https://httpd.apache.org/docs)** do Apache se você precisar de mais informações.

```apache
<IfModule mod_ssl.c>
    <VirtualHost *:443>
        SSLEngine On
        SSLCertificateFile /path/to/your/fullchain.pem
        SSLCertificateKeyFile /path/to/your/privkey.pem

        ServerName asf.mydomain.com

        # TODO: O Apache não consegue fazer correspondência sem diferenciar maiúsculas de minúsculas corretamente, então deixamos fixos os dois casos mais usados
        # Você também pode usar um unix socket, se estiver habilitado, por exemplo unix:/run/asf-asf/asf.sock|ws://localhost/
        ProxyPass "/api/nlog" "ws://127.0.0.1:1242/api/nlog"
        ProxyPass "/Api/NLog" "ws://127.0.0.1:1242/Api/NLog"

        # Você também pode usar um unix socket, se estiver habilitado, por exemplo unix:/run/asf-asf/asf.sock|http://localhost/
        ProxyPass "/" "http://127.0.0.1:1242/"
    </VirtualHost>
</IfModule>
```

### Posso acessar a interface IPC através do protocolo HTTPS?

**Sim**, isso pode ser feito de duas formas. O recomendado seria o uso de um proxy reverso, onde você pode acessar seu servidor web através de https como de costume, e se conectar através dele com a interface IPC do ASF no mesmo computador. Desta forma o seu tráfego será totalmente criptografado e você não precisa modificar o IPC para que ele ofereça suporte.

A segunda forma inclui especificar uma **[configuração personalizada](#configuração-personalizada)** para a interface IPC do ASF, onde você pode habilitar o endpoint https e fornecer um certificado apropriado diretamente para o nosso servidor http Kestrel. Este modo é recomendado se você não estiver executando nenhum outro servidor web e não quer executar um exclusivamente para o ASF. Caso contrário, é muito mais fácil efetuar uma configuração satisfatória por meio de um mecanismo de proxy reverso.

---

### Durante a inicialização do IPC, estou recebendo um erro: `System.IO.IOException: Falha ao vincular ao endereço, uma tentativa foi feita para acessar um soquete de uma forma proibida por suas permissões de acesso`

Este erro indica que outra coisa em sua máquina já está usando essa porta ou reservou-a para uso futuro. Isso pode ocorrer se você estiver tentando rodar uma segunda instância do ASF na mesma máquina, mas provavelmente seja o Windows bloqueando a porta `1242` para uso, portanto você precisará mover o ASF para outra porta. Para fazer isso, siga o **[exemplo de configuração](#alterando-a-porta-padrão)** acima, e simplesmente tente escolher outra porta, como `12420`.

É claro que você também pode tentar descobrir o que está bloqueando a porta `1242` e remover o bloqueio, mas isso geralmente é muito mais difícil do que simplesmente instruir o ASF a usar outra porta e não entraremos em detalhes sobre isso.

---

### Por que estou recebendo o erro `403 Forbidden` quando não estou usando `IPCPassword`?

O ASF inclui medidas adicionais de segurança que, por padrão, permitem apenas que a interface de loopback (`localhost`, sua própria máquina) acesse a API do ASF sem que `IPCPassword` esteja configurada no arquivo de configuração. Isso porque usar um `IPCPassword` deve ser a **medida mínima** de segurança definida por todos os que decidem expor mais a interface do ASF.

A mudança foi criada pelo fato de que uma enorme quantidade de ASFs hospedados globalmente por usuários desavisados estavam sendo roubados com intenções maliciosas, geralmente deixando as pessoas sem suas contas e sem os itens delas. Nós poderíamos dizer: "eles poderiam ler essa página antes de abrir o ASF para o mundo inteiro", mas faz mais sentido não permitir configurações inseguras do ASF por padrão e exigir dos usuários uma ação se eles explicitamente querem permiti-la, sobre a qual falaremos abaixo.

Em particular, você pode ignorar nossa decisão especificando as redes em que você confia para acessar o ASF sem o `IPCPassword` configurado, você pode definir quais são essas redes na propriedade `KnownNetworks` em sua configuração personalizada. No entanto, a menos que você **realmente** saiba o que está fazendo e entenda completamente os riscos, você deve usar um `IPCPassword` pois declarar `KnownNetworks` permitirá que todos os usuários nessas redes acessem incondicionalmente a API do ASF. Nós estamos falando sério, as pessoas já estavam dando um tiro no pé acreditando que seus proxies reversos e suas regras de ip estavam seguras, mas não estavam, o `IPCPassword` é o primeiro e às vezes o último guardião, se decidir optar por não usar esse mecanismo simples, porém muito eficaz e seguro, você só poderá culpar a si mesmo.