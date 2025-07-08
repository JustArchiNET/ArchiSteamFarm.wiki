# Configurando acima

Se você chegou aqui pela primeira vez, bem-vindo! We're very happy to see yet another traveler that is interested in our project, although bear in mind that with great power comes great responsibility - ASF is capable of doing a lot of different Steam-related things, but only as long as you **care enough to learn how to use it**. Há uma curva de aprendizagem aqui e esperamos que você leia a wiki a este respeito, o que explica detalhadamente como tudo funciona.

Se você ainda está aqui significa que você suportou o nosso texto acima, o que é bom. A menos que você tenha pulado ele, você vai ter um **[mau tempo](https://www.youtube.com/watch?v=WJgt6m6njVw)** logo o suficiente... De qualquer forma, o ASF é um aplicativo de console, o que significa que o programa em si não tem uma GUI amigável que você em geral está acostumado, pelo menos fora da caixa. O ASF deveria ser executado principalmente em servidores, então ele funciona como um serviço (daemon) e não como um aplicativo da área de trabalho.

Isso não significa que você não possa usá-lo no seu PC ou que o uso é mais complicado que o normal, nada assim mesmo. O ASF é um programa autônomo que não precisa de instalação, e funciona logo de início, mas requer uma configuração antes de se tornar útil. A configuração significa dizer ao ASF o que ele deve fazer depois que você executá-lo. Se você o iniciar sem configuração, então o ASF não fará nada, simples.

---

## Configuração específica do sistema

Em geral, é isso que faremos nos próximos minutos:
- Instalar os pré-requisitos **[.NET](#net-prerequisites)**.
- Download **[latest ASF release](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)** in appropriate OS-specific variant.
- Extrair o arquivo em um novo local.
- **[Configure o ASF](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)**.
- Executar o ASF e ver a mágica.

Parece simples o bastante, certo? Então vamos ultrapassar.

---

### Pré-requisitos .NET

O primeiro passo é garantir que seu sistema operacional pode mesmo executar o ASF corretamente. O ASF é escrito em C#, com base na plataforma .NET e pode requerer bibliotecas nativas que ainda não estão disponíveis na sua plataforma. Dependendo do uso de Windows, Linux ou macOS, você terá diferentes requisitos, embora todos estejam listados no **[. Especifica os pré-requisitos](https://docs.microsoft.com/dotnet/core/install)** documento que você deve seguir. Este é o nosso material de referência que deve ser utilizado. mas por uma questão de simplicidade, nós também detalhamos todos os pacotes necessários abaixo, para que você não precise ler o documento completo.

É perfeitamente normal que algumas dependências (ou mesmo todas) já existam no seu sistema devido à instalação de um software de terceiros que você está usando. Ainda assim, você deve garantir que é realmente o caso executando o instalador apropriado para seu sistema operacional - sem essas dependências o ASF não vai abrir nada.

Tenha em mente que você não precisa fazer mais nada para as compilações específicas de SO, especialmente instalar. ET SDK ou mesmo tempo de execução, já que pacote específico para SO já inclui tudo isso. Você precisa apenas dos pré-requisitos (dependências) do .NET para rodar o tempo de execução .NET incluído no ASF.

#### **[Windows](https://docs.microsoft.com/dotnet/core/install/windows)**:
- **[Atualização Redistributável do Microsoft Visual C ++](https://docs.microsoft.com/cpp/windows/latest-supported-vc-redist?view=msvc-170#visual-studio-2015-2017-2019-and-2022)** (**[x64](https://aka.ms/vs/17/release/vc_redist.x64.exe)** para 64-bit, **[x86](https://aka.ms/vs/17/release/vc_redist.x86.exe)** para 32-bit ou **[arm64](https://aka.ms/vs/17/release/vc_redist.arm64.exe)** para 64 bits de ARM)
- É altamente recomendável garantir que todas as atualizações do Windows já estejam instaladas. Se você não os tiver habilitados, então ao menos você precisa de **[KB2533623](https://support.microsoft.com/en-us/help/2533623/microsoft-security-advisory-insecure-library-loading-could-allow-remot)** e **[KB2999226](https://support.microsoft.com/en-us/help/2999226/update-for-universal-c-runtime-in-windows)**mas mais atualizações podem ser necessárias. Você não precisa instalá-los se o seu Windows estiver atualizado.

#### **[Linux](https://docs.microsoft.com/dotnet/core/install/linux)**:
Os nomes dos pacotes dependem da distribuição do Linux que você está usando, nós listamos as mais comuns. Você pode obter todas elas com o gerenciador de pacotes nativo do seu sistema operacional (como `apt` para Debian ou `yum` para o CentOS).

- `ca-certificates` (certificados SSL padrão confiáveis para fazer conexões HTTPS)
- `libc6` (`libc`)
- `libgcc-s1` (`libgcc1`, `libgcc`)
- `libicu` (`icu-libs`, versão mais recente para a sua distribuição, por exemplo, `libicu72`)
- `libgssapi-krb5-2` (`libkrb5-3`, `krb5-libs`)
- `libssl3` (`libssl`, `openssl-libs`, versão mais recente para a sua distribuição, pelo menos `1.1.X`)
- `libstdc++6` (`libstdc++`, na versão `5.0` ou superior)
- `zlib1g` (`zlib`)

Pelo menos a maioria deles já deve estar disponível nativamente no seu sistema. A instalação mínima do Debian estável requer apenas `libicu72`.

#### **[macOS](https://docs.microsoft.com/dotnet/core/install/macos)**:
- Nenhum por enquanto, mas você deve ter a versão mais recente do macOS instalada, pelo menos 12.0+

---

### Baixando

Uma vez que já temos todas as dependências, o próximo passo é o download da versão **[mais recente do ASF](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)**. O ASF está disponível em muitas variantes, mas você está interessado em um pacote que corresponde ao seu sistema operacional e arquitetura. Por exemplo, se você estiver usando `64`-bit `Win`dows, então você quer um pacote `ASF-win-x64`. Para obter mais informações sobre as variantes disponíveis, visite **[compatibilidade](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility)**. O ASF também é capaz de rodar em Sistemas Operacionais para os quais não estamos construindo um pacote específico, tal como o format@@0 Windows **32-bit**, vá para **[configuração genérica](#generic-setup)** para isso.

![Mídias](https://i.imgur.com/Ym2xPE5.png)

Após o download, comece extraindo o arquivo zip para sua própria pasta. Se você precisar de uma ferramenta específica para isso, **[7 zip](https://www.7-zip.org)** fará isso, mas todos os utilitários padrão como `unzip` do Linux/macOS também devem funcionar sem problemas.

Be advised to unpack ASF to **its own directory** and not to any existing directory you're already using for something else - ASF's auto-updates feature will delete all old and unrelated files when upgrading, which may lead to you losing anything unrelated you put in ASF directory. Se você tiver quaisquer scripts ou arquivos extras que você deseja usar com o ASF, coloque-os numa pasta acima.

Uma exemplo de estrutura seria assim:

```text
C:\ASF (onde você coloca suas próprias coisas)
    ── ASF shortcut.lnk (opcional)
    ── atalho de configuração. nk (opcional)
    ── Commands.txt (opcional)
    ── MyExtraScript.bat (opcional)
    ── (... (qualquer outro arquivo de sua escolha, opcional)
    ─ Core (dedicado apenas ao ASF, onde você extraiu o arquivo)
         ─ ArchiSteamFarm(. xe)
         ── config
         ── logs
         ── plugins
         ── (...)
```

---

### Configuração

Agora estamos prontos para a última etapa, a configuração. Este é de longe o passo mais complicado, uma vez que envolve muitas novas informações com as quais você ainda não está familiarizado. então tentaremos fornecer alguns exemplos fáceis de entender e uma explicação simplificada aqui.

Primeiro e mais importante there is **[configuration](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** page that explains **everything** on configuration, mas é uma enorme quantidade de novas informações, muitas das quais não precisamos saber imediatamente. Em vez disso, nós ensinaremos a você como obter as informações que você está procurando.

A configuração do ASF pode ser feita de pelo menos três maneiras: através do nosso gerador de configuração web, da ASF-ui ou manualmente. Isto é explicado detalhadamente na seção **[configuração](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** , então consulte isso se você quer informações mais detalhadas. Nós vamos usar o gerador de configuração web como um ponto de partida.

Navegue para o nosso gerador de configuração web **[do site](https://justarchinet.github.io/ASF-WebConfigGenerator)** com o seu navegador favorito, você precisará ter o javascript ativado no caso de tê-lo desativado manualmente. Recomendamos o Chrome ou o Firefox, mas ele deve funcionar em todos os navegadores mais populares.

Depois de abrir a página, vá para a aba "Bot". Agora você verá uma página semelhante à abaixo:

![Bot tab](https://i.imgur.com/aF3k8Rg.png)

Se por acaso a versão do ASF que você acabou de baixar é mais antiga que a versão que o gerador de configuração está definida para ser usada por padrão escolha a versão do ASF no menu suspenso. Isso acontece porque o gerador de configuração pode ser usado para gerar configurações para as versões mais novas (pré-lançamento) do ASF que ainda não foram marcadas como estáveis. Você já baixou a última versão estável do ASF que é verificada para trabalhar de forma confiável.

Comece colocando o nome do bot no campo marcado como vermelho. Pode ser qualquer nome que você queira usar, como seu apelido, nome da conta, um número ou qualquer outra coisa. Há apenas uma palavra que você não pode usar, `ASF`, já que essa palavra-chave é reservada para o arquivo de configuração global. Além disso, o nome do bot não pode começar com um ponto (o ASF ignora esses arquivos). Também recomendamos que você evite usar espaços, você pode usar `_` como um separador de palavra, se necessário.

Após escolher seu nome, altere o interruptor `Habilitado` para estar ativado, define se seu bot deve ser iniciado automaticamente após ser executado (do programa).

Agora você pode decidir sobre duas coisas:
- Você pode colocar seu login no campo `SteamLogin` e sua senha no campo `SteamPassword`
- Ou você pode deixá-los vazios

Fazer a primeira coisa permitirá que o ASF use automaticamente suas credenciais durante a inicialização, então você não precisará colocá-los manualmente cada vez que o ASF precisar. Você pode no entanto decidir omiti-los, nesse caso eles não estão sendo salvos, então o ASF não será capaz de iniciar automaticamente sem sua ajuda e você precisará colocá-los durante o tempo de execução.

O ASF precisa de suas credenciais porque inclui a sua própria implementação do cliente Steam e precisa dos mesmos dados que você usa para se conectar. Suas credenciais de login não são salvas em nenhum lugar além do seu PC na pasta `config` do ASF apenas, nosso gerador de configuração web é baseado em clientes, o que significa que o código é executado localmente em seu navegador para gerar configurações válidas do ASF, sem dados que você vai inserir e deixar seu PC em primeiro lugar, então não há necessidade de se preocupar com qualquer possível vazamento de dados confidenciais. Ainda assim, se por qualquer motivo você não quer colocar suas credenciais lá, nós entendemos isso, e você pode colocá-los manualmente mais tarde nos arquivos gerados ou omiti-los inteiramente e colocá-los apenas no prompt de comando do ASF. Mais sobre matéria de segurança pode ser encontrado na seção **[configuração](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)**.

Você também pode decidir deixar apenas um campo vazio, como `SteamPassword`, O ASF então será capaz de usar seu login automaticamente, mas ainda vai pedir uma senha (semelhante ao cliente Steam). Se você usa o modo família Steam para desbloquear a conta, você precisará colocá-lo no campo `SteamParentalCode`.

Depois que você tomar decisões e dados opcionais, sua página da web se parecerá semelhante à abaixo:

![Bot tab 2](https://i.imgur.com/yf54Ouc.png)

Agora você pode clicar no botão "baixar" e nosso gerador de configuração web vai gerar um novo arquivo `json` com base no nome escolhido. Salve o arquivo no diretório `config` que está localizado na pasta onde você extraiu nosso arquivo zip no passo anterior.

Seu diretório `config` agora vai se parecer com isto:

![Estrutura 2](https://i.imgur.com/crWdjcp.png)

Parabéns! Você acabou de terminar a configuração básica de um bot ASF. Nós vamos ampliar isso em breve, por enquanto isso é tudo o que você precisa.

---

### Executando o ASF

Agora você está pronto para iniciar o programa pela primeira vez. Simplesmente clique duas vezes no binário `ArchiSteamFarm` na pasta do ASF. Você também pode iniciá-lo pelo console.

Depois disso, assumindo que você instalou todas as dependências necessárias na primeira etapa, o ASF deve ser executado corretamente, note seu primeiro bot (se você não se esqueceu de colocar as configurações geradas na pasta `config` ), e tente fazer login:

![ASF](https://i.imgur.com/u5hrSFz.png)

Se você forneceu o `SteamLogin` e `SteamPassword` para o ASF usar, você será solicitado apenas seu token SteamGuard (e-mail, 2FA ou nenhum, dependendo das suas configurações do Steam). Caso contrário, você também será solicitado seu login e senha do Steam.

Agora seria uma boa hora para rever nossa seção **[comunicação remota](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Remote-communication)** se você estiver preocupado com coisas que o ASF deve fazer, incluindo ações que serão tomadas em seu nome, como entrar no nosso grupo Steam.

Após passar pela porta de acesso inicial, assumindo que seus dados estejam corretos, você fará o login com sucesso, e o ASF vai começar a coletar usando as configurações padrão que você não alterou agora:

![ASF 2](https://i.imgur.com/Cb7DBl4.png)

Isso prova que o ASF está fazendo seu trabalho na sua conta, então você pode minimizar o programa e fazer outra coisa. Depois de tempo suficiente (dependendo do desempenho **[](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance)**), você verá as cartas recebidas pelo Steam lentamente. Claro, para que isso aconteça, você deve ter jogos válidos para coletar, exibindo como "você pode obter mais X cartas ao jogar este jogo" na sua página de insígnias **[](https://steamcommunity.com/my/badges)** - se não houver jogos para coletar, então o ASF indicará que não há nada a fazer, como indicado em nosso **[FAQ](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/FAQ#what-is-asf)**.

Isso conclui nosso guia de configuração básica. Agora você pode decidir se deseja configurar o ASF ainda mais ou deixá-lo fazer seu trabalho com as configurações padrão. Vamos cobrir mais alguns detalhes básicos e deixar toda a wiki para você descobrir.

---

### Configuração estendida

#### Agricultura de várias contas de uma só vez

O ASF suporta a coleta de mais de uma conta por vez, o que é sua principal função. Você pode adicionar mais contas ao ASF gerando mais arquivos de configuração de bot, exatamente da mesma forma que você gerou o seu primeiro há poucos minutos. A senhora só tem de garantir duas coisas:

- Um nome exclusivo para bot, se você já tiver o seu primeiro bot chamado "ContaPrincipal", você não pode ter outro com o mesmo nome.
- Dados de login válidos, como `SteamLogin`, `SteamPassword` e `SteamParentalCode` (se estiver usando o modo família Steam)

Em outras palavras, simplesmente volte a configurar e faça exatamente a mesma coisa, só para a segunda ou terceira conta. Lembre-se de usar nomes exclusivos para todos os seus bots.

---

#### Alterando configurações

Você altera as configurações existentes exatamente da mesma maneira - gerando um novo arquivo de configuração. Se você ainda não fechou o nosso gerador de configuração web, clique em "Alternar configurações avançadas" e veja o que há para descobrir. Para este tutorial, vamos mudar a configuração `CustomGamePlayedWhileFarming` , o que permite que você defina o nome personalizado que é exibido quando o ASF está coletando, em vez de mostrar o jogo real.

Então vamos lá, se você executar o ASF e começar a coletar, com as configurações padrão você verá que sua conta Steam já está em jogo:

![Steam](https://i.imgur.com/1VCDrGC.png)

Vamos mudar isso. Alterne as configurações avançadas no gerador de configuração web e encontre `CustomGamePlayedWhileFarming`. Depois de fazer isso, coloque lá seu próprio texto personalizado que você deseja exibir, como "Idling Cards":

![Bot tab 3](https://i.imgur.com/gHqdEqb.png)

Now download the new config file in exactly the same way, then **overwrite** your old config file with new one. Você também pode apagar seu antigo arquivo de configuração e colocar um novo no lugar, é claro.

Quando você fizer isso e iniciar o ASF novamente, você vai notar que o ASF agora mostra seu texto personalizado no lugar anterior:

![Vapor 2](https://i.imgur.com/vZg0G8P.png)

Isso confirma que você editou sua configuração com sucesso. Da mesma forma você pode alterar as propriedades globais do ASF, mudando da aba "Bot" para a aba "ASF", baixando o `ASF. o arquivo de configuração` e colocá-lo no seu diretório `config`.

Editar suas configurações do ASF pode ser feito muito mais facilmente usando nossa interface ASF-ui, que será explicada abaixo.

---

#### Usando a ASF-ui

O ASF é um aplicativo de console e não inclui uma interface gráfica de usuário. No entanto, estamos trabalhando ativamente em **[ASF-ui](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/IPC#asf-ui)** frontend para a nossa interface IPC, que pode ser uma forma muito decente e amigável de acessar vários recursos do ASF.

Para usar o ASF-ui, você precisa ter a opção `IPC` habilitada, que é a opção padrão. Ao iniciar o ASF, você deve ser capaz de confirmar que ele iniciou a interface IPC automaticamente:

![IPC](https://i.imgur.com/ZmkO8pk.png)

Você pode acessar a interface IPC do ASF sob **[este link](http://localhost:1242)** , desde que o ASF esteja rodando, no mesmo computador. Você pode usar a ASF-ui para vários fins, por exemplo, editar os arquivos de configuração no local ou enviar os comandos **[](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)**. Sinta-se à vontade para dar uma olhada e descobrir todas as funcionalidades da ASF-ui.

![ASF-ui](https://raw.githubusercontent.com/JustArchiNET/ASF-ui/main/.github/previews/bots.png)

---

### Summary

Você configurou com sucesso o ASF para que ele use suas contas Steam e você já o personalizou um pouco. Se você seguiu o guia inteiro, então você também conseguiu ajustar o ASF através da nossa interface ASF-ui e descobriu que o ASF realmente tem um tipo de interface gráfica. Agora é uma boa hora para ler toda a nossa seção **[configuração](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** para saber o que você viu realmente em todas aquelas configurações diferentes e o que o ASF tem a oferecer. Se você tropeçou em algum assunto ou você tem alguma pergunta genérica, leia nosso **[FAQ](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/FAQ)** em vez disso, o que deve cobrir todos, ou pelo menos uma grande maioria de perguntas que os senhores deputados possam ter. Se você quer aprender tudo sobre o ASF e como ele pode tornar sua vida mais fácil, vá para o resto de **[nossa wiki](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Home)**. If you found out our program to be useful for you and you appreciate the massive amount of work that was put into it, you can also consider a **[donation](https://github.com/JustArchiNET/ArchiSteamFarm?tab=readme-ov-file#archisteamfarm)** to our cause. De qualquer forma, divirta-se!

---

## Configuração genérica

Esta configuração é para usuários avançados que querem configurar o ASF para rodarem na variante **[genérica](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility#generic)**. Embora sendo mais problemático no uso do que **[variantes específicas para sistemas operacionais](#os-specific-setup)**, eles também vêm com benefícios adicionais.

Você quer usar a variante `genérica` principalmente nessas situações (mas claro que você pode usá-la independentemente disso):
- Quando você estiver usando um sistema operacional para o qual não criamos um pacote específico (como o Windows 32-bit)
- Quando você já tem .NET Runtime/SDK, ou deseja instalar e usar um
- Quando você deseja minimizar o tamanho da estrutura do ASF e o consumo de memória manipulando os requisitos de tempo de execução você mesmo
- Quando você quiser usar um **Plugin[personalizado](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Plugins)** que requer um setup `genérico` do ASF para ser executado corretamente (devido à falta de dependências nativas)

No entanto, tenha em mente que neste caso você é responsável pelo tempo de execução .NET Isso significa que se o seu .NET SDK (tempo de execução) estiver indisponível, desatualizado ou com erro, o ASF não funcionará. This is why we don't recommend this setup for casual users, since you now need to ensure that your .NET SDK (runtime) matches ASF requirements and can run ASF, as opposed to **us** ensuring that our .NET runtime bundled with ASF can do so.

Para o pacote `genérico` , você pode seguir todo o guia específico para SO acima, com duas pequenas alterações. Além de instalar os pré-requisitos .NET, você também quer instalar o .NET SDK e ao invés de ter `ArchiSteamFarm(. xe) arquivo executável` agora você tem um binário genérico `ArchiSteamFarm.dll`. Todo o resto é exactamente o mesmo.

Com etapas extras:
- Instalar os pré-requisitos **[.NET](#net-prerequisites)**.
- Instalar **[.NET SDK](https://www.microsoft.com/net/download)** (ou pelo menos ASP.NET Core e .NET runtimes) apropriado para seu sistema operacional. Você provavelmente vai querer usar um instalador. Consulte **[exigências de tempo de execução](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility#runtime-requirements)** se você não tiver certeza de qual versão instalar.
- Download **[latest ASF release](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)** in `generic` variant.
- Extrair o arquivo em um novo local.
- **[Configure o ASF](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)**.
- Abra o ASF usando um script auxiliar ou executando `dotnet /path/to/ArchiSteamFarm.dll` manualmente pelo seu shell favorito.

Scripts de ajuda (como `ArchiSteamFarm.cmd` para Windows e `ArchiSteamFarm. h` para Linux/macOS) estão localizados ao lado de `ArchiSteamFarm. ll` binário - aqueles estão incluídos na variante `genérica` apenas. Você pode usá-los se você não deseja executar o comando `dotnet` manualmente. Obviamente os scripts auxiliares não funcionarão se você não instalar. ET SDK e você não tem o executável `dotnet` disponível no seu executável `PATH`. Os scripts de ajuda são totalmente opcionais, você pode sempre usar manualmente `dotnet /path/to/ArchiSteamFarm.dll`.