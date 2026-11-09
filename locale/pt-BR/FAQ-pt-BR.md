# Perguntas frequentes (FAQ)

A seção de perguntas frequentes traz respostas à questões comuns que você possa ter. Para questões menos comuns, por favor visite a seção de **[perguntas frequentes adicionais](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Extended-FAQ-pt-BR)**.

# Tabela de conteúdos

* [Geral](#general)
* [Comparação com ferramentas similares](#comparison-with-similar-tools)
* [Segurança / Privacidade / VAC / Banimentos / Termos de serviço](#security--privacy--vac--bans--tos)
* [Diversos](#misc)
* [Problemas](#issues)

---

## Geral

### O que é o ASF?
### Por que o programa diz que não há nada para ser coletado na minha conta?
### Por que o ASF não detecta todos os meus jogos?
### Por que minha conta está limitada?

Antes de tentar entender o que é o ASF, certifique-se de que você entende o que são as cartas Colecionáveis Steam e como obtê-las, o que é muito bem descrito na seção oficial de perguntas frequentes **[aqui](https://steamcommunity.com/tradingcards/faq)**.

Em resumo, as Cartas Colecionáveis são itens que você obtém ao jogar certos jogos, elas podem ser usadas para criar insígnias, serem vendidas no Mercado da Comunidade Steam ou qualquer outro objetivo de sua escolha.

Os pontos principais são apresentados aqui novamente, pois geralmente as pessoas não querem concordar com eles e preferem fingir que eles não existem:

- **Você precisa ter o jogo na sua Biblioteca Steam para ser elegível a ganhar cartas dele. O compartilhamento de biblioteca não é propriedade e não conta.**
- **Seu jogo não pode estart marcado como [privado](https://help.steampowered.com/faqs/view/1150-C06F-4D62-4966), o ASF automaticamente ignorará esses jogos durante a coleta de cartas.**
- **Você não pode coletar de um jogo infinitamente, cada jogo tem um número fixo de cartas. Quando você terminar de coletar todas elas (cerca de metade do conjunto completo), o jogo não dará mais cartas. Não importa se você vendeu, trocou, criou insígnias ou esqueceu o que aconteceu com as cartas que você obteve, assim que acabarem as cartas disponíveis para determinado jogo. ele estará concluído.**
- **Não é possível coletar cartas de jogos F2P (gratuitos para jogar) sem gastar nenhum dinheiro neles. Isso significa jogos permanentemente gratuitos como Team Fortress 2 ou Dota 2. Possuir jogos F2P não te garante cartas.**
- **Você não pode coletar cartas em [contas limitadas](https://help.steampowered.com/faqs/view/71D3-35C2-AD96-AA3A), independentemente dos jogos possuídos e do método de ativação.**
- **Jogos pagos que você obteve de graça durante alguma promoção não são legíveis para coleta de cartas, independente do que é mostrado na página da loja.**

Então, como você pode ver, Cartas Colecionáveis Steam são concedidas a você por jogar um jogo que você comprou, ou um jogo gratuito no qual você colocou dinheiro. Se você jogar tais jogos por tempo suficiente, todas as cartas para aquele jogo vão eventualmente aparecer no seu inventário, tornando possível que você complete uma insígnia (após obter a metade restante do jogo de cartas), venda-as, ou faça o que mais você quiser.

Agora que nós explicamos o básico do Steam, nós podemos explicar o ASF. O programa em si é bastante complexo para se entender totalmente, então ao invés de explicar todos os detalhes técnicos, vamos oferecer uma explicação mais simples abaixo.

O ASF se conecta à sua conta Steam através de um Cliente Steam personalizado codificado internamente usando as credenciais que você forneceu. Uma vez conectado, ele analisa suas **[insígnias](https://steamcommunity.com/my/badges)** a fim de encontrar jogos com cartas disponíveis para coleta (`X` drops de carta restante). Após analisar todas as páginas e fazer a lista final de jogos que estão aptos, o ASF escolhe o algoritmo de coleta mais eficiente e inicia o processo. O processo depende do **[algorítimo de coleta de cartas](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance-pt-BR)** escolhido, mas geralmente consiste em jogar um jogo elegível e periodicamente (também em cada drop de item) verificar se o jogo já está totalmente coletado - se sim, o ASF pode prosseguir com o próximo título, usando o mesmo procedimento, até que todos os jogos sejam totalmente coletados.

Tenha em mente que a explicação acima é simplificada e não descreve as dezenas de recursos e funções extras que o ASF oferece. Visite o resto da **[nossa wiki](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Home-pt-BR)** se você quiser conhecer cada detalhe do ASF. Eu tentei fazê-la simples o bastante para que todos a entendam, sem entrar em detalhes técnicos - usuários avançados são encorajados a cavar mais fundo.

Agora como programa - o ASF oferece um pouco de magia. Em primeiro lugar, ele não precisa baixar nenhum arquivo de jogo, ele pode jogar os jogos imediatamente. Em segundo lugar, ele é inteiramente independente do seu cliente Steam normal - você não precisa ter o cliente Steam rodando, nem mesmo instalado. Em terceiro lugar, é uma solução automatizada - o que significa que o ASF faz tudo sozinho para você, sem a necessidade de dizer a ele o que fazer - o que te poupa aborrecimento e tempo. Por último, ele não tem que enganar a Rede Steam emulando o processo (que, por exemplo, é o método usado pelo Idle Master), já que ele pode se comunicar diretamente com ele. Ele também é super rápido e leve, sendo uma solução surpreendente para aqueles que querem obter cartas facilmente e sem muita trabalheira - é especialmente útil deixá-lo rodando em segundo plano enquanto está fazendo outra coisa, ou mesmo jogando no modo off-line.

Tudo isso é bom, mas o ASF também tem algumas limitações técnicas que são impostas pelo Steam - nós não podemos coletar de jogos que você não possui, nós não podemos coletar de jogos jogos para sempre a fim de obter cartas extras após o limite imposto e nós não podemos coletar de jogos enquanto você está jogando. Tudo isso deve ser "óbvio" considerando a maneira como o ASF funciona, mas é bom saber que o ASF não tem super poderes e não vai fazer algo que é fisicamente impossível, então tenha isso em mente - é basicamente a mesma coisa que se você dissesse a alguém para se conectar na sua conta de outro PC e coletar desses jogos para você.

Então resumindo - o ASF é um programa que ajuda a pegar as cartas que você é apto a pegar, mas sem muita trabalheira. Ele também oferece várias outras funções, mas vamos nos ater a esta por enquanto.

---

### Tenho que colocar minhas credenciais de conta?

**Sim**. O ASF exige suas credenciais de conta da mesma forma que o cliente oficial do Steam, já que ele está usando o mesmo método para interagir com a Rede Steam. Isso não significa, porém, que você tenha que colocar suas credenciais de conta nas configurações do ASF, você pode continuar usando o ASF usando o `SteamLogin` e/ou `SteamPassword`, e inserir esses dados cada vez que o ASF for executado, quando necessário (assim como várias outras credenciais de login, consulte a configuração). Desta forma, seus dados não são salvos em lugar nenhum, mas é claro, assim o ASF não poderá auto-reiniciar sem a sua ajuda. O ASF também oferece várias outras formas de aumentar a sua **[segurança](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Security)**, então sinta-se a a vontade para ler essa parte da wiki se você for um usuário avançado. Se você não for, e não quiser colocar suas credenciais nas configurações do ASF, então simplesmente não o faça, apenas insira-as quando o ASF as pedir.

Tenha em mente que o ASF é uma ferramenta para seu uso pessoal e as suas credenciais nunca deixarão seu computador. Você também não está compartilhando com ninguém, o que cumpre o **[Acordo de Assinatura do Steam](https://store.steampowered.com/subscriber_agreement)** - uma coisa muito importante da qual muitas pessoas esquecem. Você não vai mandar seus dados para nossos servidores ou o servidor de algum terceiro, somente diretamente para os servidores do Steam operados pela Valve. Nós não sabemos suas credenciais e não somos capazes de recuperá-las para você, independentemente de você as ter colocado nas configurações ou não.

---

### Quanto tempo tenho que esperar para ganhar as cartas?

**O quanto for preciso** - sério. Cada jogo tem uma dificuldade de coleta diferente, definida pelo(a) desenvolvedor(a) e/ou editora, e cabe totalmente a eles decidir o quão rápido as cartas serão fornecidas. A maioria dos jogos segue o padrão de 1 carta a cada 30 minutos de jogo, mas também há jogos que exigem que você jogar várias horas antes de dar uma carta. Além disso, sua conta pode ser impedida de receber cartas de jogos que você não jogou por determinado tempo ainda, como consta na seção **[desempenho](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance)**. Não tente supor quanto tempo o ASF deve coletar de determinado título - não cabe a você, nem ao ASF decidir. Não há nada que você possa fazer para torná-lo mais rápido, e não há "bugs" relacionados a cartas não serem recebidas em tempo hábil - você não controla o processo de recebimento de cartas, nem o ASF. Na melhor das hipóteses, você receberá a média de 1 carta a cada 30 minutos. Na pior, você não receberá qualquer carta em menos de 4 horas desde que iniciou o ASF. Ambas as situações são normais e estão explicadas na seção **[desempenho](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance)**.

---

### A coleta está demorando muito, posso adiantá-la de alguma forma?

A única coisa que afeta fortemente a velocidade de coleta é o **[algorítimo de coleta de cartas](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance-pt-BR)** escolhido para sua conta bot. Todo o resto tem efeitos insignificantes e não vai deixar o processo de coletas mais rápido, enquanto algumas ações, tal como iniciar o processo do ASF várias vezes pode até **piorar**. Se você realmente deseja fazer uso de cada segundo do processo de coleta, então o ASF permite que você configure algumas variáveis principais, como `FarmingDelay`; todas elas são explicadas em **[configuração](https://github.com/JustArchi/ArchiSteamFarm/wiki/Configuration-pt-BR)**. No entanto, como eu disse, o efeito é insignificante, e escolher o algorítimo de coleta de cartas adequado para determinada conta é a única escolha crucial que pode afetar fortemente a velocidade da coleta, tudo o resto é pura cosmética. Em vez de se preocupar com a velocidade de coleta, apenas abra o ASF e deixe ele fazer seu trabalho - posso assegurar-lhe que ele está fazendo isso da forma mais eficaz que eu poderia conseguir. Quanto menos você se importar, mais você ficará satisfeito.

---

### Mas o ASF disse que vai levar cerca de X!

O ASF te mostra um tempo aproximado com base no número de cartas que você precisa coletar e seu algoritmo escolhido - isso não garante em nada o tempo real que você gastará coletando, que geralmente é maior que esse, como o ASF assume a melhor das hipóteses, ele ignora falhas na Rede Steam, quedas de internet, sobrecarga dos servidores Steam entre outros. Esse tempo deve ser considerado simplesmente como um indicador de quanto você deve esperar na melhor das hipóteses, e esse tempo real pode ser diferente, às vezes até de maneira significativa. Como dito acima, não tente adivinhar por quanto tempo um jogo ficará coletando, não cabe a você, nem ao ASF decidir.

---

### O ASF funciona no meu android/smartphone?

O ASF é um programa C# que requer a implementação funcional do .NET. O Android tornou-se uma plataforma válida começando com .NET 6.0, no entanto, atualmente há a impossibilidade de fazer o ASF rodar no Android devido à **[falta do runtime ASP.NET disponível para ele](https://github.com/dotnet/aspnetcore/issues/35077)**. Embora não haja uma opção nativa disponível, existem compilações próprias e funcionais para GNU/Linux na arquitetura ARM, portanto, é totalmente possível usar algo como o **[Linux Deploy](https://play.google.com/store/apps/details?id=ru.meefik.linuxdeploy)** para instalar o Linux e, usar o ASF nesse Linux chroot normalmente.

Quando/Se todos os requisitos do ASF forem satisfeitos, consideraremos lançar uma compilação oficial para o Android.

---

### O ASF pode coletar itens de jogos Steam, como CS:GO e Unturned?

**Não**, isso é contra o **[Acordo de Assinatura do Steam](https://store.steampowered.com/subscriber_agreement)** e a Valve deixou isso muito claro com a última onda de banimentos da comunidade por coleta de itens do TF2. O ASF é um programa de coleta automática de Cartas Colecionáveis Steam, não de itens de jogos - ele não tem qualquer capacidade de coletar itens de jogo e não temos planos de adicionar tal característica no futuro, nunca, principalmente por violar os termos de uso do Steam. Não peça isso - o melhor que você vai conseguir é uma denúncia de algum usuário ofendido e um problema por conta disso. O mesmo vale para todos os outros tipos de coleta, como drops de transmissões ao vivo do CS:GO. O ASF é focado exclusivamente em cartas colecionáveis Steam.

---

### Posso escolher quais jogos coletar?

**Sim**, de diversas formas. Se você quiser mudar a lista padrão de coleta é só usar o **[parâmetro de configuração do bot](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-pt-BR#configura%C3%A7%C3%A3o-do-bot)** `FarmingOrders`. Se quiser bloquear manualmente alguns jogos, você pode usar a blacklist disponível com o **[comando](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands-pt-BR)** `fb`. Se quiser coletar tudo, mas dar preferência a alguns jogos, você pode usar a lista de prioridade disponível com o **[comando](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands-pt-BR)** `fq`. E, finalmente, caso você deseja coletar apenas jogos específicos de sua escolha, você pode declarar `FarmPriorityQueueOnly` nas **[`FarmingPreferences`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-pt-BR#farmingpreferences)** do bot para alcançar esse objetivo, juntamente com a adição de seus aplicativos selecionados à fila de prioridade.

Além de gerenciar o módulo de coleta automática que foi descrito acima, você também pode mudar o ASF para o modo manual com o **[comando](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands-pt-BR)** `play`, ou usar uma mistura de configurações externas como o **[parâmetro de configuração do bot](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-pt-BR#configura%C3%A7%C3%A3o-do-bot)** `GamesPlayedWhileIdle`.

---

### Não estou interessado em receber cartas. Gostaria apenas de aumentar minhas horas de jogo, isso é possível?

Sim, o ASF permite que você faça isso de várias maneiras.

A melhor maneira para isso é configurar **[`GamesPlayedWhileIdle`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-pt-BR#gamesplayedwhileidle)**, que vai rodar seus appIDs escolhidos quando o ASF não tiver cartas para coletar. Caso você queira jogar seus jogos o tempo todo, mesmo que tenha drops de cartas de outros jogos, você pode combiná-los com **[`FarmPriorityQueueOnly`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-pt-BR#farmingpreferences)**, para que o ASF farme apenas os jogos que você definiu explicitamente para drops de cartas ou, alternativamente, com **[`FarmingPausedByDefault`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-pt-BR#farmingpreferences)**, o que fará com que o módulo de coleta de cartas fique pausado até que você o reative manualmente.

Você também pode fazer uso do comando **[`play`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands-pt-BR#comandos-1)**, que fará com que o ASF jogue seus jogos selecionados. No entanto, tenha em mente que `play` deve ser usado apenas para jogos que você deseja rodar temporariamente, pois como ele não é um estado persistente o ASF reverterá para o estado padrão após desconexão da Rede Steam, por exemplo. Portanto, recomendamos que você use o `GamesPlayedWhileIdle`, a menos que você realmente deseje iniciar seus jogos selecionados apenas por um curto período de tempo e depois reverter para o fluxo padrão.

---

### Eu sou usuário do Linux / macOS, o ASF coleta de jogos que não estão disponíveis para o meu Sistema Operacional? O ASF rodará jogos 64-bit mesmo se eu tiver um Sistema Operacional 32-bit?

Sim, o ASF não vai baixar nenhum arquivo de jogo, então ele funciona com todas as licenças que estejam ligadas a sua conta Steam, independente de qualquer requisito técnico ou de plataforma. Ele também deve funcionar com jogos que tenham bloqueio regional, mesmo quando você não estiver na região correta, embora não garantimos isso (funcionou na última vez que testamos).

---

## Comparação com ferramentas similares

---

### O ASF é similar ao Idle Master?

A única semelhança é o propósito geral de ambos os programas, que é rodar jogos Steam a fim de coletar drop de cartas. Todo o resto, incluindo o método de coleta atual, estrutura do programa, funcionalidade, compatibilidade, algoritmos utilizados, especialmente o próprio código-fonte, é completamente diferente, e esses dois programas não têm nada em comum, nem mesmo a base central - o IM é executado no .NET Framework, enquanto o ASF no .NET (Core). O ASF foi criado para resolver alguns problemas do IM que não eram possíveis de serem resolvidos com uma simples edição no código - é por isso que o ASF foi escrito do zero, sem usar nem uma simples linha de código ou mesmo a ideia geral do IM, pois aquele código e aquelas idéias eram totalmente falhas para começo de conversa. O IM e o ASF são como Windows e Linux - ambos são sistemas operacionais e ambos podem ser instalados no seu PC, mas eles não compartilham nada entre si além de servirem para o mesma finalidade.

Por esse motivo também você não deve comparar o ASF com o IM baseado no que é esperado do IM. Você deve tratar o ASF e o IM como programas completamente diferentes com suas características próprias e exclusivas. Algumas dessas características podem se sobrepor e você poderá encontrar uma característica particular em ambos, mas muito raramente, uma vez que o ASF serve a esse propósito de uma madeira muito diferente comparado ao IM.

---

### Vale a pena usar o ASF se eu estiver usando o Idle Master e ele funciona bem para mim?

**Sim**. O ASF é muito mais confiável e inclui muitas funções **cruciais**, independente de como você coleta, e isso o IM simplesmente não oferece.

O ASF implementa uma lógica correta para **jogos não lançados** - o IM tentará rodar esses jogos, mesmo que eles ainda não tenham sido lançados. Claro, não há como coletar desses jogos até a data de lançamento, então seu processo de coleta ficará travado. Isso fará com que você tenha que adicioná-lo a blacklist, esperar pelo lançamento ou pular manualmente. Nenhuma dessas é uma boa solução e todas requerem sua atenção - o ASF pula (temporariamente) a coleta desses jogos e a retoma assim que forem lançados, evitando completamente problemas e lidando eficientemente com isso.

O ASF também trata corretamente vídeos de qualquer **espécie**. Há muitos videos no Steam que tem cartas mas são anunciados com o `appID` errado na página de insígnias, como o **[Double Fine Adventure](https://store.steampowered.com/app/402590)** por exemplo - o IM tentará rodar o `appID` errado, então você não vai conseguir nenhuma carta e o processo vai travar. Novamente, você vai ter que bloquear ou pular manualmente, ambos os casos requerendo sua atenção. Já o ASF descobre automaticamente o `appID` correto e faz a coleta.

Além disso, o ASF é **muito mais estável e confiável** quando se trata de problemas de rede e peculiaridades do Steam - ele funciona na maioria das vezes e, uma vez configurado, não requer a sua atenção em tudo, enquanto o IM trava muitas vezes, requer correções extras ou simplesmente não funciona. Ele também é totalmente dependente do seu cliente Steam, o que significa que ele pode não funcionar se você estiver com problemas no cliente. O ASF funcionará corretamente enquanto puder se conectar à Rede Steam e não necessita que o cliente Steam esteja sendo executado, nem mesmo instalado.

Essas são 3 razões **muito importantes** pelas quais você deve considerar usar o ASF, já que elas afetam diretamente todos que coletam cartas Steam e não há como alguém dizer "isso não me preocupa", pois as manutenções do Steam e suas falhas acontecem com todos. Há outras dezenas de motivos mais ou menos importantes que você verá no resto desse FAQ. Então resumindo, **sim**, você deve usar o ASF mesmo se não precisar de nenhuma função extra do ASF que não exista no IM.

Além do mais, o IM está oficialmente descontinuado e pode parar de funcionar completamente no futuro sem que ninguém se preocupe em consertá-lo, considerando a existência de soluções muito mais poderosas (não apenas o ASF). O IM já não funciona para um monte de gente, e esse número só aumenta. Deve-se evitar o uso de softwares obsoletos, não apenas o IM, mas qualquer outro programa descontinuado. A ausência de um mantenedor ativo significa que ninguém se importa se funciona ou não e **ninguém é responsável por sua funcionalidade**, o que é uma questão crucial em termos de segurança. Pode ser que occora algum bug crítico que cause problemas na infraestrutura do Steam - sem que haja alguém para consertá-lo o Steam pode emitir outra onda de banimento na qual você será atingido sem sequer estar ciente do problema, como já aconteceu no passado com pessoas usando, adivinhe: uma versãoo obsoleta do ASF.

---

### Que funcionalidades interessantes o ASF oferece que o Idle Master não?

Depende do que é "interessante" para você. Se você planeja coletar automaticamente de mais de uma conta, então a resposta é obvia já que o ASF permite que você faça isso da melhor forma, poupando recursos, aborrecimento e problemas de compatibilidade. No entanto, se você está perguntando isso é por que provavelmente você não tem essa necessidade, então vamos avalir outros benefícios que se aplicam a uma única conta usada no ASF.

Primeiro e mais importante, você tem algumas funcionalidades padrão mencionadas **[acima](#vale-a-pena-usar-o-ASF-se-eu-estiver-usando-o-idle-master-e-ele-funciona-bem-parar-mim)** que são cruciais para o processo de coleta automático independente do seu objetivo final, e muitas vezes isso já é o suficiente para considerar usar o ASF. Mas você já sabe disso, então vamos avançar para algumas características mais interessantes:

- **Você pode coletar cartas offline** (`OnlineStatus` com configuração `Offline`). Coletar cartas off-line torna possível que você evite completamente de exibir o status "Em Jogo" no Steam, o que te permite coletar cartas com o ASF enquanto exibe seu status como "Disponível" no Steam ao mesmo tempo, sem que seus amigos se quer percebam que o ASF está jogando algum jogo em seu nome. Essa é uma característica muito boa, pois ela permite que você fique on-line no seu cliente Steam sem atormentar seus amigos com constantes mudanças de jogos, ou sem confundi-los a acharem que você está jogando um jogo quando de fato não está. Se você respeita seus amigos esse ponto sozinho já faz valer a pena usar o ASF, mas é apenas o começo. Também é bom notar que esse recurso não tem nada a ver com as configurações de privacidade do Steam - se você iniciar um jogo o estado "Em jogo" vai aparecer normalmente para seus amigos, ele torna apenas a parte do ASF invisível e não afeta em nada a sua conta.

- **Você pode ignorar jogos reembolsáveis** (`SkipRefundableGames` na funcionalidade `FarmingPreferences` do bot). O ASF tem uma lógica própria para tratar jogos reembolsáveis e você pode configurá-lo para não rodar automaticamente esses jogos. Isso permite que você avalie se um jogo recém comprado na Loja Steam valeu o seu dinheiro, sem que o ASF tente coletar cartas dele cedo demais. Se você jogar um jogo por mais de 2 horas ou se passarem 2 semanas desde sua compra, então o ASF vai rodar ele, pois ele já não será mais reembolsável. Até lá você já tem tempo suficiente para saber se gostou dele ou não e você pode facilmente pedir reembolso se for preciso, sem ter que bloqueá-lo manualmente ou não usar o ASF durante esse período.

- **Você pode ignorar jogos nunca jogados** (`SkipUnplayedGames` na funcionalidade `FarmingPreferences` do bot). O ASF possui uma lógica interna apropriada para as horas de jogo, e você pode configurá-lo para não fazer a coleta automaticamente de jogos nunca jogados. Isso permite que você controle os jogos que joga e coleta, sem precisar incluir manualmente todos eles na blacklist ou evitar o uso completo do ASF.

- **Itens podem ser marcados automaticamente como recebidos** (função `DismissInventoryNotifications` de `BotBehaviour`). Coletar cartas com o ASF resultará na sua conta recebendo novos drops de cartas. Você já sabe que isso vai acontecer, então você pode deixar que o ASF limpe essas notificações inúteis, certificando-se que apenas notificações importantes chamem sua atenção. É claro, isso apenas se você quiser.

- **Você pode personalizar a ordem de coleta com diversas opções** (função `FarmingOrders`). Talvez você queira coletar cartas dos seus jogos mais novos primeiro? Ou os mais velhos? De acordo com a quantidade de cartas disponíveis? Pelo nível das insígnias que você já fabricou? Horas jogadas? Em Ordem Alfabética? De acordo com os AppIDs? Ou talvez em ordem totalmente aleatória? Isto é inteiramente uma escolha sua.

- **O ASF pode te ajudar a completar seus conjuntos** (função `TradingPreferences` de `SteamTradeMatcher`). Com um pouco de configuração avançada, você pode transformar seu ASF em um bot que automaticamente aceita ofertas **[STM](https://www.steamtradematcher.com)**, te ajudando diariamente a completar seus conjuntos sem nenhuma interação de usuário. O ASF ainda inclui seu próprio módulo ASF 2FA que te permite importar seu autenticador móvel Steam e tornar o processo totalmente automático. Ou, talvez você queira aceitar manualmente e deixar que o ASF apenas prepare essas trocas para você? Mais uma vez, essa escolha é inteiramente sua.

- **O ASF pode resgatar keys em segundo plano para você** (função **[ativador de keys em segundo plano](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Background-games-redeemer-pt-BR)**). Talvez você tenha centenas de keys de vários bundles e está com preguiça de ativar todas, passando por um monte de janelas e concordando com termos e condições do Steam todas as vezes. Por que não copiar e colar sua lista de keys no ASF e deixr ele fazer o seu trabalho? O ASF vai ativar automaticamente todas essas keys em segundo plano, fornecendo depois umas lista indicando qual o resultado de cada tentativa de ativação. Além disso, se você tem centenas de keys, é certo que você atingirá o limite de ativações permitido pelo Steam uma hora ou outra e o ASF sabe disso, então ele vai esperar pacientemente o fim do bloqueio e retomar de onde parou.

Nós poderíamos continuar com toda a **[wiki do ASF](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Home-pt-BR)**, apontando cada função do programa, porém temos que por um limite em algum ligar. É isso, esta é uma lista de recursos que você pode desfrutar como usuário do ASF, onde só um desses poderia facilmente ser considerado a principal razão para nunca olhar para trás, e na verdade listamos **vários** deles, há muito mais que você pode aprender na nossa wiki. E sim, a gente nem entrou em detalhes em coisas como a API do ASF que permite que você codifique seus próprios comandos, ou a gestão maravilhos de bots, pois queremos manter ela simples.

---

### O ASF é mais rápido que o Idle Master?

**Sim**, embora a explicação seja bastante complicada.

Em cada novo processo gerado e finalizado no seu sistema, o cliente Steam automaticamente envia uma solicitação que contém todos os jogos que você está jogando atualmente - dessa forma a Rede Steam pode calcular as horas jogadas e liberar as cartas. No entanto, a Rede Steam conta seu tempo de jogo em intervalos de 1 segundo, e enviar uma nova solicitação redefine o estado atual. Em outras palavras, se você gerar/matar um novo processo a cada 0,5 segundos você nunca vai conseguir uma carta porque o cliente Steam vai enviar uma nova solicitação a cada 0,5 segundos e a Rede Steam nunca vai contar nem 1 segundo de jogo. Além disso, por conta da forma que o sistema operacional funciona, é muito comum ver novos processos sendo gerados/finalizados sem que você tenha feito algo, então mesmo que você não esteja usando seu PC - há muitos processos trabalhando em segundo plano, iniciando/terminando outros processos o tempo todo. O Idle Master é baseado no cliente Steam, então esse mecanismo é afetado se você o estiver usando.

O ASF não é baseado no cliente Steam, ele tem sua própria implementação do cliente Steam. Graças a isso, o ASF não cria nenhum processo, mas simplesmente envia um pedido real para a Rede Steam indicando que começamos a jogar um jogo. Esse é o mesmo pedido que seria enviado pelo cliente Steam, mas como nós temos total controle sobre o cliente Steam do ASF nós não precisamos criar novos processos, nem imitar o cliente Steam no envio de solicitações em cada mudança de processo, então o mecanismo descrito acima não nos afeta. Graças a isso, nós nunca interrompemos aquele intervalo de 1 segundo no lado do servidor Steam, e isso aumenta nossa velocidade de coleta.

---

### Mas a diferença é realmente notável?

Não. As interrupções que acontecem com o cliente Steam normal e com o Idle Master tem muito pouco efeito na coleta de cartas, portanto não é uma diferença perceptível que tornaria o ASF superior.

No entanto, **há** uma diferença, que pode ser notada, pois dependendo de como seu SO for carregado, as cartas **serão** coletadas mais rapidamente, os ganhos podem variar de alguns segundos a vários minutos na pior das hipóteses. Embora eu não consideraria usar o ASF só porque ele coleta mais rápido já que tanto o ASF quanto o Idle Master são afetados pela forma que a Rede Steam funciona, o ASF apenas interage com a rede Steam de forma mais eficaz, enquanto o Idle Master não pode controlar o que o cliente Steam faz (portanto, não é culpa do Idle Master, mas do próprio cliente Steam).

---

### O ASF pode farmar múltiplos jogos de uma só vez?

**Sim**, embora o ASF saiba quando é útil usar esse recurso, baseado no **[algorítimo de coleta de cartas](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance)** selecionado. A taxa de drop de cartas quando estamos farmando vários jogos ao mesmo tempo é próxima de zero, é por isso que o ASF impulsiona horas de múltiplos jogos exclusivamente para aumentar as horas de jogo, e com isso, superando `HoursUntilCardDrops` de forma mais rápida, para até `32` jogos de uma só vez. É por isso que você também deve se concentrar na parte de configuração do ASF e deixar os algoritmos decidirem qual é a melhor maneira de atingir o objetivo - o que você acha que é certo, não é necessariamente certo na realidade, farmar vários jogos de uma só vez não te dará nenhum drop de cartas.

---

### O ASF pode alternar rapidamente entre jogos?

**Não**, o ASF não suporta e não incentiva o uso de **[falhas do Steam](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance#steam-glitches)**.

---

### O ASF pode jogar automaticamente cada jogo por X horas antes que as cartas sejam adicionadas?

**Não**, a mudança no sistema de cartas do Steam foi feito para lutar contra falsas estatísticas e jogadores fantasmas. O ASF não contrubui pra isso mais que o necessário, adicionar tal recurso não está planejado e não vai acontecer. Se o seu jogo recebe cartas normalmente, o ASF vai coletá-las o mais rápido possível.

---

### Posso jogar algum jogo enquanto o ASF estiver coletando?

**Não**. O ASF, ao contrário de algumas outras ferramentas que se integram ao seu cliente Steam, inclui uma implementação independente desse cliente, e a rede Steam permite que apenas **um cliente Steam por vez** jogue um jogo. No entanto você pode desconectar o ASF sempre que quiser apenas iniciando um jogo (e clicando em "OK" quando perguntado se a Rede Steam deve desconectar o outro Cliente) - O ASF então vai esperar pacientemente até que você termine o jogo, e retomará o processo após isso. Como alternativa, você pode jogar no modo off-line sempre que quiser, se isso for satisfatório para você.

Tenha em mente que a taxa de coleta de cartas quando se joga vários jogos é próxima a zero, Portanto, não há benefícios directos de ser capaz de fazer isso com outros instrumentos, enquanto há fortes benefícios de não interferir com outros jogos lançados com o ASF, o que é crucial. . VAC-wise.

---

## Segurança / Privacidade / VAC / Banimentos / Termos de serviço

---

### Posso ser banido pelo VAC por isso?

Não, não é possível porque o ASF (diferente de outras ferramentas, como Idle Master, SGI ou SAM) não interferem de forma alguma com o cliente Steam nem com os seus processos. É fisicamente impossível tomar um banimento VAC por usar o ASF, mesmo jogando em servidores seguros enquanto o ASF estiver rodando - isso porque **o ASF nem mesmo precisa que o cliente Steam esteja instalado** para funcionar corretamente. O ASF é um dos únicos programas de coleta que pode garantir ser livre de banimento VAC.

---

### Usar o ASF pode impedir que eu jogue em servidores protegidos pelo VAC, como descrito **[aqui](https://help.steampowered.com/faqs/view/22C0-03D0-AE4B-04E8)**?

O ASF não precisa que o cliente Steam esteja sendo executado e nem mesmo que ele seja instalado. De acordo com esse conceito, ele **não** deve causar nenhum problema relacionado ao VAC, pois o ASF garante não interferir com o cliente Steam nem seus processos - esse é o ponto principal quando se fala na garantia que o ASF oferece em termos do VAC.

De acordo com usuários e pelo que sei, esse é o melhor caso agora, já que ninguém reportou qualquer problemas como os descritos no link acima enquanto usava o ASF. Também não pudemos reproduzir tal comportamento com o ASF, enquanto pudemos com o Idle Master.

No entanto, tenha em mente que a Valve ainda pode adicionar o ASF a sua lista de bloqueio um dia, mas seria completamente absurdo, pois você ainda poderia jogar jogos protegidos pelo VAC em seu PC enquanto roda o ASF em um servidor por exemplo. Portanto tenho plena certeza de que eles sabem que o ASF não é suspeito e eles não vão dificultar nossas vidas bloqueando o ASF sem motivo. Então, no pior dos casos você seria impossibilitado de jogar, como descrito acima, pois a garantia de o ASF ser livre do VAC ainda permanece se o Steam bloquear o binário do ASF ou não (e você ainda poderia executar o ASF em outro computador onde o cliente Steam não estiver instalado). No momento não há motivo para fazer isso e esperamos que continue assim.

---

### Ele é seguro?

Se você pergunta se o ASF é seguro como um software, que ele não vai causar qualquer dano ao seu computador, não vai roubar seus dados privados, instalar vírus ou qualquer outra coisa nesse sentido - a resposta é sim. ASF é livre de malware, roubo de dados, mineradores de criptomoeda e quaisquer outros comportamentos duvidosos que possam ser considerados maliciosos ou indesejados pelo usuário. Além disso, temos uma seção dedicada à **[comunicação remota](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Remote-communication-pt-BR)** que cobre nossa política de privacidade e comportamento do ASF que vai além da configuração que você fez no programa.

Nosso código é aberto e os executáveis distribuídos são sempre compilados por **[ ferramentas de integração contínua automáticas e confiáveis](https://pt.wikipedia.org/wiki/Automa%C3%A7%C3%A3o_de_compila%C3%A7%C3%A3o)** de **[ fontes disponíveis publicamente](https://pt.wikipedia.org/wiki/Software_de_c%C3%B3digo_aberto)** e não pelos próprios desenvolvedores. Cada compilação pode ser reproduzida seguindo nosso script de compilação e terá resultado exatamente igual, um executável de código IL (binário) **[determinístico](https://en.wikipedia.org/wiki/Deterministic_system)**. Se por algum motivo você não acredita em nossas compilações você pode compilar e usar o ASF pela fonte, incluindo todas as bibliotecas que o ASF usa (como o SteamKit2), que também são de código aberto.

Porém, no fim, é sempre uma questão de confiança no(s) desenvolvedor(es) do programa, então é você quem deve decidir se considera o ASF seguro ou não, provavelmente apoiando sua decisão com argumentos técnicos especificados acima. Não acredite cegamente em algo só porque nós dissemos isso - verifique você mesmo, pois essa é a única maneira de ter certeza.

---

### Posso banido por isso?

Para poder responder essa pergunta nós devemos dar uma olhada no **[Acordo de Assinatura do Steam](https://store.steampowered.com/subscriber_agreement)**. No entanto, podemos encontrar principalmente um argumento forte contra o ASF:

> Você não pode usar nenhum tipo de scripts, bots, macros, ou outros sistemas não-controlados pelo homem ("Automação") para interagir com o Conteúdo e os Serviços no Steam, de qualquer maneira.

Especialmente porque:

> A Valve pode restringir ou cancelar sua Conta ou qualquer Assinatura específica a qualquer momento, caso (a) a Valve deixe de fornecer tais Assinaturas a Assinantes situados de forma semelhante, ou (b) você viola quaisquer termos deste Acordo (incluindo quaisquer Termos de Assinatura ou Regras de Uso).

Portanto, assim como todos os softwares da Valve, o ASF não é autorizado por ela e não posso garantir que você não vai ser suspenso se a Valve decidir de repente que vão banir contas que usem o ASF. Isso é muito improvável, considerando o fato de que o ASF está sendo usado em mais de alguns milhões de contas Steam, desde a sua primeira libertação que aconteceu há mais de 11 anos - mas continua a ser uma possibilidade, independentemente da probabilidade real.

> Em relação a todas as Assinaturas, Conteúdo e Serviços que não sejam de autoria da Valve, a Valve não examina esses conteúdos de terceiros disponíveis no Steam ou por meio de outras fontes. A Valve não assume qualquer responsabilidade ou responsabilidade por esses conteúdos de terceiros, a menos que na medida fornecida pela lei obrigatória. É possível que determinados softwares aplicativos de terceiros sejam usados pelas empresas para propósitos empresariais; contudo, você poderá adquirir esse Software apenas por meio do Steam para uso privado.

No entanto, a Valve reconhece claramente a existência de "Steam Idlers" (programas que rodam jogos automaticamente) conforme afirmado **[aqui](https://help.steampowered.com/faqs/view/22C0-03D0-AE4B-04E8)**, então se você me perguntasse eu diria que tenho certeza de que se a Valve não os quer, eles já teriam feito algo mais concreto que apenas apontar que isso pode causar problemas com o VAC. A palavra chave aqui é **Steam** idlers, por exemplo o ASF, e não **game** idlers.

Perceba que o que foi dito acima é apenas a nossa interpretação do **[Acordo de Assinatura do Steam](https://store.steampowered.com/subscriber_agreement)** e alguns pontos - o ASF é licenciado pela Licença Apache 2.0, que diz claramente:

```
A menos que exigido por lei aplicável ou acordado por escrito, o software
distribuído sob a Licença é distribuído em uma BASE "COMO ESTA (AS IS)",
SEM GARANTIAS OU CONDIÇÕES DE QUALQUER TIPO, expressas ou implícitas.
```

Você está usando este software por sua conta e risco. É extremamente improvável que você possa ser banido por isso, mas caso aconteça, você pode culpar apenas a si mesmo por isso.

---

### Alguém foi banido por isso?

**Sim**, tivemos pelo menos alguns incidentes até agora que resultaram em algum tipo de suspensão do Steam. Se o ASF em si foi a causa principal ou não é outra história que nós provavelmente nunca saberemos.

O primeiro caso foi de um cara com mais de 1000 bots que teve um bloqueio de trocas (juntamente com todos os bots), provavelmente devido ao uso excessivo de `loot ASF` executado em todos os bots de uma vez, ou por muitas trocas suspeitas onde apenas um lado tinha vantagem em um curtíssimo período de tempo.

> Olá, XXX, Obrigado por contatar o Suporte Steam. Parece que esta conta foi usada para gerenciar uma rede de contas bot. O uso de bots viola o Acordo de Assinatura do Steam.

Por favor, use o bom senso e não assuma que você pode fazer essas coisas malucas só porque o ASF te dá essa possibilidade. Usar o `loot ASF` em mais de mil de bots pode ser facilmente considerado um ataque **[DDoS](https://pt.wikipedia.org/wiki/Ataque_de_nega%C3%A7%C3%A3o_de_servi%C3%A7o#Ataque_distribu%C3%ADdo)** e eu pessoalmente não estou chocado que alguém foi banido para uma coisa dessas. Mantenha o mínimo de uso justo em relação ao serviço Steam e **muito provavelmente** você estará bem.

O segundo caso foi de um cara com mais de 170 bots que foi banido durante a Promoção de Inverno 2017 do Steam.

> Sua conta foi bloqueada por violação do Acordo de Assinatura do Steam. Julgando pelas trocas e outros fatores, essa conta foi usada para coletar ilegalmente cartas colecionáveis do Steam, assim como atividades comerciais relacionadas, entre outras. A conta foi bloqueada permanentemente e o Suporte Steam não pode fornecer suporte adicional sobre esta questão.

Este é mais um caso muito difícil de analisar, por causa resposta vaga do Suporte Steam que mal oferece os detalhes. Baseado em meus pensamentos pessoais, este usuário provavelmente trocou cartas Steam para algum tipo de dinheiro (algum bot para subir de nível?) ou de alguma outra maneira tentou retirar fundos do Steam. Caso você não esteja ciente: isso também é ilegal de acordo com o **[Acordo de Assinatura do Steam](https://store.steampowered.com/subscriber_agreement)**. Nós não estamos em condições de dizer o que você pode fazer com as cartas colecionáveis obtidas através do ASF, mas o usuário em questão definitivamente não criou apenas insígnias com elas.

O terceiro caso envolveu um usuário com mais de 120 bots ser banido por quebrar o **[Código de Conduta Online do Steam](https://store.steampowered.com/online_conduct?l=brasilian)**.

> Olá, XXX, Obrigado por contatar o Suporte Steam. Essa e outras contas foram usadas para inundar nossa infraestrutura de rede, o que é uma violação da conduta on-line do Steam. A conta foi bloqueada permanentemente e o Suporte Steam não pode fornecer suporte adicional sobre esta questão.

Este caso é um pouco mais fácil de analisar por causa de detalhes extras fornecidos pelo usuário. Aparentemente o usuário estava usando **uma versão muito desatualizada do ASF** que incluía um bug que fazia com que o ASF enviasse um número excessivo de solicitações para os servidores Steam. O bug em si não existia no início, mas foi ativado devido a uma mudança no Steam que causou falhas e que foi corrigida na próxima versão. **O ASF é suportado apenas na [versão estável mais recente](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest) lançada no GitHub**.

Você não pode assumir que uma versão desatualizada do ASF funcionará da mesma forma que ela funciona para sempre, especialmente porque o Steam está constantemente mudando independentemente de você gostar ou não. Se tal coisa acontecer globalmente, ela está sendo rapidamente corrigida e liberada para todos os usuários como uma correção de erros. A Valve não vai banir mais de um milhão de usuários do ASF de repente devido a nosso ou seu erro, por razões óbvias. No entanto, se você intencionalmente não quer usar a versão atualizada do ASF, então você faz parte de uma minoria muito pequena de usuários que estão **expostos a incidentes como esse** devido a **falta de suporte**, já que ninguém está se preocupando com a sua versão desatualizada, ninguém vai consertá-la nem garantir que você não seja banido apenas por executá-la. **Por favor, utilize o software atualizado**, não só o ASF, mas todos os outros aplicativos também.

O caso mais recente aconteceu por volta de junho de 2021, de acordo com o usuário:

> Usando seu programa, eu tenho feito pacotes bônus com 28 contas há 3 anos e com 128 contas nos últimos 6 meses. Estive online com um máximo 15 contas simultaneamente para criar os pacotes bônus e enviá-los para a conta principal. No mês passado eu aumentei o número de contas online simultâneas para 20 e, 1 semana depois, todas as minhas contas foram banidas. Este email não é para culpá-lo, pelo contrário, sempre tive consciência das consequências. Eu queria que você soubesse que esse tipo de comportamento resultam em um banimento permanente.

É difícil dizer se o aumento das contas online simultaneamente foi a razão direta do banimento, eu não apostaria nisso, eu acredito que o número de contas foi o principal culpado, o aumento do número de contas online ao mesmo tempo provavelmente chamou a atenção para o usuário em questão, já que ele claramente tinha muito mais bots do que o recomendado.

---

Todos os incidentes acima têm uma coisa em comum — o ASF é apenas uma ferramenta, e a decisão de como usá-la é **sua**. Você não é banido por usar o ASF diretamente, mas por **como** você o utiliza. Ele pode ser uma ferramenta auxiliar para farmar apenas uma única conta ou uma rede massiva de farming composta por milhares de bots. Em qualquer caso, não estou oferecendo aconselhamento legal, e você deve decidir por si mesmo sobre o uso do ASF em primeiro lugar. Não estou escondendo nenhuma informação que possa ajudá-lo, como o fato de que o ASF já levou algumas pessoas a serem banidas (e em qual contexto), pois não tenho motivo para isso — a escolha do que fazer com essa informação é sua.

Se quiser minha opinião: use o bom senso, evite ter mais bot que a quantidade que recomendamos, não envie centenas de trocas ao mesmo tempo, sempre utilize o ASF atualizado e tudo _deverá_ dar certo. Cada incidente desta natureza por **alguma razão** sempre aconteceu com pessoas que ignoraram nossas recomendações, as melhores práticas e sugestões, acreditando que sabem melhor do que nós. . quantos bots eles podem executar. Se isso é apenas coincidência ou algum fator real, cabe a você decidir. Não estamos oferecendo qualquer aconselhamento legal, apenas passando nossos pensamentos que você pode achar útil, ou ignore-os totalmente e opere apenas em fatos acima relacionados.

---

### Quais informações de privacidade o ASF divulga?

Você pode encontrar uma explicação detalhada em **[comunicação remota](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Remote-communication).**. Você deve revê-la se você se preocupa com sua privacidade, por exemplo, se você está se perguntando por que contas usadas no ASF estão entrando em nosso grupo Steam. O ASF não coleta quaisquer informações confidenciais e não as compartilha com quaisquer terceiros.

---

## Diversos

---

### Estou usando um sistema operacional não suportado, como Windows 32-bit por exemplo, ainda posso usar a última versão do ASF?

Sim e essa versão não tem falta de suporte, ela só não é oficialmente compilada. Confira a secção **[compatibilidade](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility)** para a variante genérica. O ASF não tem nenhuma grande dependência em relação ao Sistema Operacional, e pode rodar em qualquer lugar onde você consiga rodar o tempo de execução .NET, o que inclui o Windows 32-bit, mesmo que não tenhamos um pacote específico `win-x86`.

---

### O ASF é maravilhoso! Posso fazer uma doação?

Sim, e estamos muito felizes em saber que você está gostando do nosso projeto! Você pode encontrar várias possibilidades de doação sob cada **[liberar](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)** e também **[na página principal](https://github.com/JustArchiNET/ArchiSteamFarm)**. Vale notar que além de doações em dinheiro nós também aceitamos itens do Steam, então nada te impede de doar skins, chaves ou uma pequena parte das cartas que você coletou com o ASF caso você queira. Obrigado desde já por sua generosidade!

---

### Eu uso o PIN do modo família para proteger minha conta, eu preciso colocá-lo em algum lugar?

Sim, você deve colocá-lo no parâmetro `SteamParentalCode` na configuração do bot. Isso porque o ASF acessa muitas partes da sua conta Steam que são protegidas e é impossível que o ASF opere sem isso.

---

### Eu não quero que o ASF colete cartas de nenhum jogo por padrão, mas ainda quero usar os recursos extras dele. É possível?

Sim, caso você queira iniciar o ASF com o módulo de coleta de cartas pausado, você pode definir `FarmingPausedByDefault` na propriedade de configuração do bot `FarmingPreferences` para conseguir isso. Isso permitirá que você `retome` a coleta durante o tempo de execução.

Se você deseja desativar completamente o módulo de coleta de cartas e garantir que ele nunca será executado a menos que você o instrua explicitamente, recomendamos definir `FarmPriorityQueueOnly` nas `FarmingPreferences` do bot, que, em vez de apenas pausá-lo, desativará completamente a coleta até que você adicione os jogos à fila de coleta prioritária.

Com o módulo de coleta pausado/desabilitado, você pode utilizar as demais funcionalidades do ASF normalmente, tais como `GamesPlayedWhileIdle`.

---

### Posso minimizar o ASF para a bandeja?

O ASF é um aplicativo de console, não há janela para ser minimizada pois as janelas são criadas para você pelo seu SO. No entanto, você pode usar qualquer ferramenta de terceiros capaz de fazer isso, como **[RBTray](https://github.com/benbuck/rbtray)** para Windows, or **[screen](https://linux.die.net/man/1/screen)** para Linux/macOS. Essas são apenas exemplos, existem muitas outras aplicações com funções semelhantes.

---

### Usar o ASF mantém a elegibilidade para receber pacotes de cartas?

**Sim**. O ASF usa o mesmo método para se conectar a Rede Steam que o cliente oficial, então ele também preserva a habilidade de receber pacotes para as contas que estão sendo usadas no ASF. Além disso, preservar essa capacidade não requer nem mesmo o login na comunidade Steam, então você pode usar com segurança a configuração `OnlineStatus` em `Offline`, caso desejar.

---

### Existe alguma maneira de se comunicar com o ASF?

Sim, de diversas formas. Confira **[comandos](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)** na seção para mais informações.

---

### Eu gostaria de ajudar com a tradução do ASF, o que eu preciso fazer?

Obrigado pelo seu interesse! Você pode encontrar todos os detalhes na nossa seção de **[localização](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Localization)**.

---

### Tenho apenas uma conta (principal) adicionada ao ASF, eu posso emitir comandos através do chat Steam?

**Sim**, é explicado no comando **[](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands#notes)** seção. Você pode fazer isso pelo chat de grupo da Steam, embora usar o **[ASF-ui](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/IPC#asf-ui)** possa ser mais fácil para você.

---

### O ASF parece estar funcionando, mas eu não estou conseguindo cartas!

A taxa de coleta de cartas difere de jogo para jogo, pois você pode ler em **[desempenho](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance)**. Demora um pouco, geralmente **várias horas por jogo**, e você não deve esperar que as cartas apareçam em seu inventário apenas alguns minutos após inciar o programa. Se você notar que o ASF analisa o estado das cartas ativamente e troca de jogo quando o atual está totalmente coletado, então tudo está funcionando bem. É possível que você tenha habilitado alguma opção tal como `DismissInventoryNotifications` em `BotBehaviour` que dispensa automaticamente as nitificações de inventário. Confira **[configuração](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** para detalhes.

---

### Como parar completamente o processo ASF para minha conta?

Simplesmente feche o processo ASF, por exemplo, clicando em [X] no Window. Se, em vez disso, você quiser parar um bot específico de sua escolha, mas mantenha outros executados, em seguida, dê uma olhada no parâmetro `Ativado` **[do bot](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#bot-config)**, ou `parar` **[comando](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)**. Caso você queira interromper o processo de farm automático, mas manter o ASF em execução para sua conta, então essa é a finalidade da opção `FarmingPausedByDefault` em `FarmingPreferences` na **[propriedade de configuração do bot](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-pt-BR#configuração-do-bot)** e do **[comando](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands-pt-BR)** `pause`.

---

### Quantos bots posso rodar com o ASF?

Como programa, o ASF não tem nenhum limite máximo de instâncias de bot, então você pode rodar o quanto quiser, enquanto você tiver memória disponível em seu computador, no entanto, você ainda estará limitado pela rede e pelos outros serviços do Steam. Atualmente você pode rodar de 100 a 200 bots por IP e por instância do ASF. É possível rodar mais bots com mais IPs e mais instâncias do ASF, contornando as limitações de IP. Tenha em mente que se você estiver usando uma grande quantidade de bots, você deve controlar a quantidade deles por sua conta, por exemplo, certificando-se de que todos eles são de fato se conectando e trabalhando ao mesmo tempo. O ASF não foi desenvolvido para essa enorme quantidade de bots, e a regra geral se aplica de que **quanto mais bots você tiver, mais problemas encontrará**. Também note que o limite acima em geral depende de muitos fatores internos, ele é uma aproximação e não um limite exato, você provavelmente será capaz de executar mais/menos bots do que o especificado acima.

A equipe do ASF sugere **possuir** até **10 contas Steam no total**, e portanto, também executar até **10 bots no total**. Qualquer coisa acima não é suportada e é feita por sua própria conta e risco, contra nossa sugestão feita aqui. Essa recomendação é feita tanto com base em diretrizes internas da Valve quanto nossas sugestões. Se você vai cumprir essa regra ou não é sua escolha, o ASF como uma ferramenta não irá contra sua própria vontade, mesmo que isso resulte na suspensão de suas contas do Steam por fazê-lo. Portanto, o ASF exibirá um aviso caso você ultrapassar o que recomendamos, mas ainda permitirá que você execute o que quiser por sua própria conta e risco e sem o nosso suporte.

---

### Então eu posso rodar mais instâncias do ASF?

Você pode executar quantas instâncias do ASF você quiser em um computador, assumindo que cada instância tenha sua própria pasta e suas próprias configurações, e que uma conta usada em uma instância não seja usada em outra. No entanto, pergunte-se por que você quer fazer isso. O ASF é otimizado para lidar com mais de uma centena de contas ao mesmo tempo, e iniciar essas centenas de bots em suas próprias instâncias do ASF diminui o desempenho, toma mais recursos do sistema operacional (como CPU e memória), e causa possíveis problemas de sincronização entre diferentes instâncias do ASF, já que o ASF é forçado a compartilhar seus limitadores com outras instâncias.

Portanto, eu **sugiro fortemente** sempre executar o máximo de uma instância ASF por IP/interface. Se você tiver mais IPs/interfaces, você pode executar tranquilamente mais instâncias do ASF com cada instância usando seu próprio IP/interface ou uma configuração de `WebProxy` individual. Caso contrário, abrir mais instâncias do ASF é totalmente inútil já que você não ganhará nada ao executar mais de 1 instância no mesmo IP/interface. O Steam não vai permitir magicamente que você rode mais bots apenas porque você os iniciou em outra instância do ASF, e pra começar, o ASF não te limita quanto a isso.

Claro, existem casos válidos de uso para várias instâncias do ASF na mesma interface de rede, tal como hospedar o serviço ASF para seus amigos quando cada amigo tiver sua própria instância exclusiva do ASF para garantir o isolamento entre bots e até mesmo entre os processos do ASF em si, no entanto, você não está contornando nenhuma limitação do Steam fazendo isso, esse é um propósito totalmente diferente.

---

### Qual o significado do estado quando se resgata uma key?

O estado indica como determinada tentativa de resgate acabou. Há muitos estados possíveis, os mais comuns incluem:

| Estado                  | Descrição                                                                                                                                                                                               |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| NoDetail                | Estado "OK" que indica sucesso; a key foi resgatada com sucesso.                                                                                                                                        |
| Timeout                 | A Rede Steam não respondeu no tempo limite, não sabemos se a key foi resgatada ou não (provavelmente sim, mas você pode tentar de novo).                                                                |
| BadActivationCode       | A key fornecida é inválida (não reconhecida como uma key válida pela Rede Steam).                                                                                                                       |
| DuplicateActivationCode | A key fornecida já foi resgatada por alguma outra conta, ou revogada pelo desenvolvedor/editora.                                                                                                        |
| AlreadyPurchased        | Sua conta já possui o `packageID` que está conectado a essa key. Note que isso não indica se a key é um caso de `DuplicateActivationCode` ou não - só que ela é válida e não foi usada nesta tentativa. |
| RestrictedCountry       | Esta key tem bloqueio regional e sua conta não é da região que tem permissão para resgatá-la.                                                                                                           |
| DoesNotOwnRequiredApp   | Você não pode resgatar esse código de produto pois está faltando algum outro aplicativo necessário; isso ocorre principalmente quando você tenta resgatar uma DLC sem ter o jogo base.                  |
| RateLimited             | Você fez muitas tentativas de resgate e sua conta foi temporariamente bloqueada. Tente novamente em 1 hora.                                                                                             |

---

### Vocês são afiliados a algum serviço de coleta de cartas?

**Não**. O ASF não é afiliado a nenhum serviço e qualquer afirmação acerca disso é falsa. Sua conta Steam é propriedade sua e você pode usar sua conta da maneira que quiser, mas a Valve claramente declarada no Acordo de **[oficial](https://store.steampowered.com/subscriber_agreement)** que:

> Você é o responsável pela confidencialidade de seu nome de login e senha assim como pela segurança do seu sistema de computador. A Valve não é responsável pelo uso da sua senha e conta nem por todas as comunicações e atividades no Steam que resultem do uso do seu nome de usuário e senha por você, ou por qualquer pessoa a qual você tenha, de forma intencional ou não, divulgado o seu login e/ou senha em violação à disposição de confidencialidade.

O ASF é licenciado pela a licença liberal Apache 2.0, que permite que outros desenvolvedores integrem legalmente o ASF com seus próprios projetos e serviços. No entanto, não é garantido que esses projetos de terceiros utilizando o ASF sejam seguros, revisados, apropriados ou legais de acordo com a **[Acordo de Assinatura do Steam](https://store.steampowered.com/subscriber_agreement)**. Se você quer saber a nossa opinião, **nós incentivamos fortemente você a NÃO compartilhar QUAISQUER detalhes de conta com serviços de terceiros**. Se acontecer de tal serviço ser um **tipo de fraude**, você vai estar sozinho com o problema, provavelmente sem sua conta Steam e o ASF não assume qualquer responsabilidade por serviços de terceiros que aleguem ser seguros, pois a equipe do ASF não autorizou nem revisou qualquer um desses. Em outras palavras, **você os esta usando por sua conta e risco, contra a sugestão feita acima**.

Além disso, o **[Acordo de Assinatura do Steam](https://store.steampowered.com/subscriber_agreement)** afirma claramente que:

> Você não poderá revelar, compartilhar ou de outra forma permitir que outras pessoas usem sua senha ou Conta, exceto se for especificamente autorizado de outra forma pela Valve.

É seu problema e sua escolha. Só não diga que ninguém te avisou. O ASF em si cumpre todas as regras mencionadas acima, já que você não está compartilhando detalhes da sua conta com ninguém, e você está usando o programa para seu uso pessoal, mas qualquer outro "serviço de coleta de cartas" exigirá suas credenciais de conta, portanto, também viola a regra acima (na verdade várias delas). Como com a avaliação **[do Acordo de Assinatura](https://store.steampowered.com/subscriber_agreement)** , não estamos oferecendo nenhum aconselhamento legal e você deve decidir por sua conta se quer utilizar esses serviços ou não - de acordo com nós **viola diretamente o [Acordo de Assinatura do Steam](https://store.steampowered.com/subscriber_agreement)** e pode resultar em suspensão se a Valve descobrir. Conforme salientado acima, ** recomendamos NÃO usar nenhum dos tais serviços**.

---

## Problemas

---

### Um dos meus jogos está há mais de 10 horas coletando, mas eu ainda não recebi nenhuma carta dele!

O motivo pode estar relacionado a um problema conhecido do Steam que ocorre quando você tem duas licenças para o mesmo jogo, uma das quais tem limite de drops de cartas. Isso geralmente acontece quando você ativa o jogo gratuitamente durante uma doação em massa no Steam, e depois ativa uma chave para o mesmo jogo (mas sem limitações), de um pacote pago por exemplo. Se tal situação acontecer, o Steam reporta na página de insígnias que o jogo ainda tem cartas a receber, mas não importa o quanto você jogue o jogo - as cartas nunca aparecerão devido à licença gratuita na sua conta. Uma vez que não é um problema do ASF e sim do Steam, não podemos de forma alguma contorná-lo do lado do ASF, e você mesmo precisa resolvê-lo.

Há duas maneiras de resolver o problema. Primeiro você pode colocar este jogo na lista negra no ASF, ou com `fbadd` **[comando](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)** ou com `Blacklist` **[propriedade de configuração](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)**. Isso impedirá que o ASF tente coletar cartas deste jogo, mas não resolverá o problema real, que impede que você obtenha cartas do jogo em questão. Em segundo lugar, você pode usar a ferramenta de Suporte Steam para remover a licença gratuita da sua conta, deixando apenas a licença completa que inclui os recebimentos de cartas. Para fazer isso, primeiro acesse a sua página de **[licenças e ativações de chave de produto](https://store.steampowered.com/account/licenses)** e localize as licenças gratuita e paga do jogo afetado. Geralmente é bem fácil - ambos têm nome semelhante, mas o gratuito tem "Limited Free Promotional Package" ou outra "promo" no nome da licença, além de "Cortesia" na coluna "Método de aquisição". Às vezes pode ser mais complicado, por exemplo, se o pacote gratuito estivesse em algum outro pacote e com um nome diferente. Se você encontrou duas licenças como descrito - então é de fato o problema descrito aqui, e você pode remover com segurança a licença gratuita sem perder o jogo.

Para remover a licença gratuita da sua conta, visite **[página de suporte Steam](https://help.steampowered.com/wizard/HelpWithGame)** e coloque o nome do jogo afetado no campo de busca, o jogo deve estar disponível na seção "produtos", clique nele. Como alternativa, você pode simplesmente usar o link `https://help.steampowered.com/pt-br/wizard/HelpWithGame?appid=<appID>` e substituir `<appID>` pelo appID do jogo em questão. Depois, clique em "Desejo remover este jogo da minha conta permanentemente" e então selecione a licença gratuita que você encontrou acima, geralmente aquela com "pacote promocional gratuito limitado" no nome (ou semelhante). Após a remoção da licença gratuita o ASF deverá conseguir coletar cartas do jogo afetado sem problemas, você deve reiniciar a operação de coleta após a remoção, apenas para ter certeza de que o Steam retirou a licença certa desta vez.

---

### O ASF não detecta o jogo `X` como disponível para coleta, embora eu saiba que ele inclui cartas colecionáveis Steam!

Existem duas razões principais aqui. A primeira e mais óbvia é o fato de que você está se referindo a **Loja Steam**, onde o jogo é anunciado como contendo Cartas Colecionáveis. Esta é a suposição **errada**, uma vez que ela simplesmente assume que o jogo **tem** cartas inclusas, mas não quer dizer que essa função para esse jogo esteja **habilitada** imediatamente. Leia mais sobre isso em **[anúncio oficial](https://steamcommunity.com/games/593110/announcements/detail/1954971077935370845)**.

Em suma, o ícone coletar cartas na loja Steam não significa nada, verifique suas páginas **[insígnias](https://steamcommunity.com/my/badges)** para confirmar se um jogo tem cartas ou não; é isso também que o ASF faz. Se o seu jogo não aparece na lista como um jogo com possibilidade de conseguir cartas, então **não** é possível coletar desse jogo, independentemente do motivo.

A segunda questão é menos óbvia, e é a situação onde o seu jogo aparece na página de insígnia como disponível para recebimento de cartas e, no entanto, não está sendo executado pelo ASF. A menos que você esteja se deparando com algum bug, tal como o ASF ser incapaz de verificar as páginas de insígnias (descritas abaixo), é simplesmente um efeito de cache e do lado do ASF a Steam ainda está mostrando a página de insígnias desatualizada. Esse problema deve resolver-se mais cedo ou mais tarde, quando o cache for invalidado. Também não dá para consertar isso do nosso lado.

Claro, tudo isso pressupõe que você está executando o ASF com configurações padrão e não modificadas, pois você também poderia adicionar esse jogo à blacklist de coleta, usar preferências específicas de coleta, como `FarmPriorityQueueOnly` ou `SkipRefundableGames`, entre outras opções.

---

### Por que as horas de jogo não aumentam nos jogos executados pelo ASF?

Elas aumentam, mas **não em tempo real**. O Steam registra seu tempo de jogo em intervalos fixos e agenda uma atualização para isso, mas não há garantia de que isso ocorra imediatamente após o fim da sessão de jogo. Só porque o tempo de jogo não é atualizado em tempo real não significa que ele não foi gravado, ele geralmente é atualizado a cada 30 minutos mais ou menos.

---

### Qual é a diferença entre um aviso e um erro no registro (log)?

O ASF grava em seu registro um monte de informações de vários níveis. Nosso objetivo é explicar **precisamente** o que o ASF está fazendo, incluindo quais problemas no Steam que ele tem de lidar, ou outros problemas a superar. Na maioria das vezes nem tudo é relevante, é por isso que temos dois níveis principais usados no ASF em termos de problemas - um nível de aviso e um nível de erro.

A regra geral do ASF é que avisos **não** são erros, portanto eles **não** devem ser relatados. Um aviso é um indicador de que algo potencialmente indesejado aconteceu. Se é falta de resposta do Steam, a API retornando erros ou queda na sua conexão de rede; é um aviso, e significa que esperávamos que acontecesse, então não se incomode os desenvolvedores com isso. Claro, você é livre para perguntar sobre eles ou obter ajuda usando o nosso suporte, mas você não deve assumir que são erros do ASF e que vale a pena serem relatados (a menos que nós confirmemos o contrário).

Erros, por outro lado, indicam uma situação que não deveria acontecer, porém eles devem ser relatados se você se certificou de que não é você quem os está causando. Se é uma situação comum e que esperamos que aconteça, então ele será convertido em um aviso. Caso contrário, possivelmente é um erro que deve ser corrigido e não ignorado em silêncio, supondo que não seja resultado de problema técnico seu. Por exemplo, colocar conteúdo inválido no arquivo `ASF.json` acarretará um erro já que o ASF não vai conseguir processá-lo, mas como foi você quem o editou, você não deve nos reportar esse erro (a menos que você tenha confirmado que o ASF está errado e que a estrutura está absolutamente certa).

Em suma - reporte erros, não reporte avisos. Porém você ainda perguntar sobre os avisos e receber ajuda em nossas seções de suporte.

---

### O ASF não funciona, a janela do programa fecha imediatamente!

Em condições normais, qualquer falha ou fechamento do ASF vai gerar um arquivo `log.txt` na pasta do programa, o qual pode ser usado para encontrar a causa. Além disso, alguns arquivos de logs mais recentes serão arquivados na pasta `logs`, uma vez que o arquivo `log.txt` é reescrito toda vêz que o ASF é executado.

No entanto, se nem mesmo o tempo de execução .NET for capaz de inicializar no seu computador o arquivo `log.txt` não será gerado. Se isso acontecer com você, provavelmente você esqueceu de instalar os pré-requisitos .NET, como consta no guia **[configurando](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Setting-up#os-specific-setup)**. Outros problemas comuns incluem tentar rodar a variante errada do ASF para seu sistema operacional, ou de alguma outra forma a falta de dependências nativas do .NET. Se a janela de console facha rápido demais para você conseguir ler a mensagem, então abra um console independente e rode o executável do ASF por lá. Por exemplo, no Windows, abra a pasta do ASF, segure `Shift`, clique com o botão direito dentro da pasta e escolha "*Abrir janela de comando *(ou *powershell*) *aqui*", digite no console `.\ArchiSteamFarm.exe` e confirme com enter. Desta forma você obterá a mensagem correta do motivo do ASF é não iniciar corretamente.

Se não houver saída, e você estiver no Windows, a razão habitual para isso é não ter todas as atualizações disponíveis do Windows instaladas - certifique-se de estar usando o sistema operacional atualizado, já que não suportamos rodar o ASF no Windows sem atender essa condição de qualquer maneira.

---

### O ASF está encerrando minha sessão no cliente Steam enquanto eu jogo! / *Você já iniciou a sessão em outro computador*

Isto aparece como uma mensagem sobreposta na Steam indicando que a conta está sendo usada em outro lugar enquanto você está jogando. Esse problema pode ter dois motivos diferentes.

Um dos motivos é causado por pacotes "quebrados" (jogos) que não sabem como manter o bloqueio do jogo corretamente, mas esperam que o bloqueio seja controlado pelo cliente. Um exemplo de tal pacote seria o Skyrim SE. Seu cliente Steam executa o jogo normalmente, mas o jogo não se registra como sendo executado. Por conta disso o ASF assume que está livre para resumir o processo, e fazendo isso ele te desliga da rede Steam, uma vez que o Steam detecta de repente que a conta está sendo usada em outro lugar.

Outro motivo pode ser causado se você estiver jogando em seu PC enquanto o ASF espera (especialmente em outro computador) e você perde a conexão com a internet. Nesse caso, a rede Steam te marca como offline e libera o bloqueio de jogo (como no caso acima), o que faz com que o ASF (por exemplo, em outro computador) retome a coleta. Quando seu PC se reconecta o Steam não consegue acionar o bloqueio de jogo novamente (que agora está com o ASF, também semelhante ao caso acima) e mostra a mesma mensagem.

Ambas as causas são muito difíceis de serem contornadas pelo lado do ASF, já que ele simplesmente retoma a coleta uma vez que a rede Steam informe que a conta está livre para ser usada. É isso que acontece normalmente quando você fecha o jogo, mas com pacotes "quebrados" isso pode acontecer imediatamente, mesmo se o seu jogo ainda estiver sendo executado. O ASF não tem como saber se sua conexão caiu, se você parou de jogar, ou se ainda está jogando um jogo que não segurou o bloqueio apropriadamente.

A única solução para este problema é pausar manualmente seu bot com o comando `pause` antes de começar a jogar e o reiniciar com o comando `resume` assim que estiver pronto. Ou você pode ignorar o problema e agir como se tivesse jogado com o cliente Steam off-line.

---

### `Desconectado do Steam!` - não consigo conectar aos servidores Steam.

O ASF pode apenas **tentar** se conectar aos servidores Steam e pode falhar por vários motivos, incluindo a falta de conexão com a internet, Steam off-line, seu firewall bloqueando a conexão, ferramentas de terceiros, rotas configuradas incorretamente ou falhas temporárias. Você pode habilitar o modo `Debug` para verificar um registro mais detalhado que indica a falha exata, embora ela geralmente seja causada por suas próprias ações, por exemplo, usando "CS:GO MM Server Picker" que bloqueia vários IPs do Steam, tornando muito difícil que você realmente alcance a rede Steam.

O ASF fará o seu melhor para se conectar, que inclui não só pedir uma lista atualizada de servidores, mas também tentar outro IP quando o último falhar, então se realmente for um problema temporário com um servidor ou rota específica, o ASF vai se conectar mais cedo ou mais tarde. No entanto, se você está atrás de um firewall ou impossibilitado de alguma forma de alcançar os servidores Steam, então obviamente você precisa consertar o problema por sua conta, com a potencial ajuda do modo modo de depuração - `Debug`.

Também é possível que seu computador não seja capaz de estabelecer conexão com servidores Steam usando o protocolo padrão do ASF. Você pode alterar protocolos que ASF tem permissão de usar modificando o parâmetro `SteamProtocols` na configuração global. Por exemplo, se você está tendo problemas em alcançar os servidores Steam com o protocolo `UDP` (por exemplo, devido a firewalls), talvez você tenha mais sorte com `TCP` ou `WebSocket`.

No caso improvável de você ter armazenado em cache os endereços incorretos dos servidores, por exemplo, por ter movido a pasta `config` do ASF de um computador para outro que esteja localizado em outro país, deletar o arquivo `ASF.db` a fim de atualizar a lista de servidores na próxima execução do programa pode ajudar. Na maioria das vezes isso não é necessário e não precisa ser feito, já que essa lista é atualizada automaticamente quando o programa é executado, assim como quando a conexão é estabelecida; mencionamos isso aqui apenas para mostrar uma forma de se eliminar qualquer coisa relacionada à lista de servidores Steam armazenada pelo ASF.

---

### `Não foi possível iniciar a sessão no Steam: TryAnotherCM/Invalid`, `ServiceUnavailable/Invalid`

Conforme mencionado acima, mas desta vez o servidor com o qual você se conectou está explicitamente indisponível. Geralmente ocorre durante o período de manutenção do Steam, não há nada que você possa fazer sobre isso. O ASF tentará automaticamente com um servidor diferente até que um deles aceite sua solicitação. Não deve durar mais do que uma hora no máximo.

---

### `Desconectado do Steam: LoggedInElsewhere`, `LogonSessionReplaced`

`LoggedInElsewhere`/`LogonSessionReplaced` indica que outra sessão iniciada foi expulsa você. Você pode observar isso por exemplo, ao tentar iniciar um jogo no seu cliente Steam e aceitar o prompt de matar forçadamente a outra sessão Esse erro é então esperado, acontece uma única vez e não lhe causará problemas. No entanto, se preferir ver um loop de reconexão nos seus logs com constante `LoggedInElsewhere`, isso geralmente indica que outra instância do ASF ou outra ferramenta está lutando por essa sessão de jogo - executar a mesma conta em mais de uma instância do ASF não é suportado, e se você estiver usando outras ferramentas que jogam o jogo com o seu nome, você terá que sincronizá-las com o uso do ASF você mesmo.

Uma vez que esta issue está diretamente associada a jogos em execução, É possível evitar isso do lado do ASF garantindo que o ASF nunca tenha que jogar nenhum jogo. Um interessado em fazer isso permitiria **`FarmingPausedByDefault`</a>** junto com **[`CustomGamePlayedWhileIdle`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#customgameplayedwhileidle)** e **[`GamesPlayedWhileIdle`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#gamesplayedwhileidle)**, em seguida, reinicie o módulo, nem `jogue` jogos manualmente. Fazer isso pode ajudar a evitar o problema do lado do ASF, mas não garante nada - parar instância conflitante, ferramenta ou outros jogos de sessão fará isso por você.

Também é digno mencionar que isso pode ser um sinal de **[outro problema](#asf-is-kicking-my-steam-client-session-while-im-playing--this-account-is-logged-on-another-pc)** se o loop de reconexão acontecer exclusivamente com seu cliente Steam e com o ASF.

---

### `Não foi possível obter informações das insígnias, tentaremos novamente mais tarde!`

Normalmente isso significa que você está usando o PIN do modo família para acessar sua conta e esqueceu de colocá-lo na configuração do ASF. Você deve fornecer um PIN válido no parâmetro de configuração do bot `SteamParentalCode`, caso contrário o ASF não conseguirá acessar a maioria do conteúdo web e não conseguirá trabalhar corretamente. Vá para **[configuração](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** para saber mais sobre `SteamParentalCode`.

Outras razões incluem: um problema temporário do Steam, um problema de rede ou coisas assim. Se o problema não se resolver depois de várias horas e você tem certeza de que configurou o ASF corretamente, sinta-se livre para nos informar.

---

### O ASF está falhando com o erro: `Falha na solicitação após 5 tentativas`!

Normalmente isso significa que você está usando o PIN do modo família para acessar sua conta e esqueceu de colocá-lo na configuração do ASF. Você deve fornecer um PIN válido no parâmetro de configuração do bot `SteamParentalCode`, caso contrário o ASF não conseguirá acessar a maioria do conteúdo web e não conseguirá trabalhar corretamente. Vá para **[configuração](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** para saber mais sobre `SteamParentalCode`.

Se PIN do modo família não for o motivo, então este é um erro mais comum e você deve se acostumar com isso, significa simplesmente que o ASF enviou uma solicitação para a Rede Steam e não recebeu uma resposta válida 5 vezes seguidas. Normalmente, isso significa que a Steam caiu, está tendo algumas dificuldades ou está em manutenção; o ASF está ciente de tais problemas e você não deve se preocupar com eles, a menos que aconteçam constantemente e por mais que algumas horas, e que outros usuários não estejam tendo esses problemas.

Como verificar se o Steam caiu? O **[Steam Status](https://steamstat.us)** é uma excelente fonte para verificar se o Steam **deve estar** online, se você notar erros, especialmente relacionados com a Comunidade ou o API Web, então o Steam está tendo problemas. É melhor deixar o ASF sozinho que ele fará se conectará após um período curto de inatividade, ou você pode fechá-lo e esperar.

No entanto esse nem sempre é o caso, pois em algumas situações os problemas com o Steam podem não ser detectados pelo Status do Steam, por exemplo, esse caso aconteceu quando a Valve quebrou o suporte HTTPS da Comunidade Steam em 7 de junho de 2016 - acessar **[SteamCommunity](https://steamcommunity.com)** através de HTTPS estava dando um erro. Portanto, não confie cegamente no Steam Status também, é melhor você mesmo verificar se tudo funciona como deveria.

Além disso, a Rede Steam inclui várias medidas para limitar o envio de requisições que vão banir temporariamente seu IP caso você faça muitas solicitações de uma vez. O ASF está a par disso e oferece vários limitadores diferentes nas configurações, os quais você deve usar. As configurações padrão se baseiam em uma quantidade **sensata** de bots, se você estiver usando tantos bots que até mesmo o Steam está te desconectando você deve ajustá-los até que que ele pare ou fazer o que dissemos. Presumimos que a segunda opção não lhe serve, então vá até o tópico de configuração e preste atenção especialmente em `WebLimiterDelay` que é um limitador geral aplicado a todas as solicitações de rede.

Não há nenhuma "regra de ouro" que funcione para todo mundo, porque os bloqueios são fortemente influenciados por fatores de terceiros, é por isso que você tem que experimentar por conta e encontrar um valor que funcione para você. Você também pode ignorar o que eu disse e usar algo como `10000` e é certo que tudo funcionará, mas depois não reclame que seu ASF leva 10 segundos para reagir a tudo e que a análise da página de insígnias demora 5 minutos. Além disso, é inteiramente possível que nenhum limitador faça qualquer coisa, porque você tem uma quantidade tão grande de bots que você está atingindo **[limite rígido](#how-many-bots-can-i-run-with-asf)** que foi mencionado acima. Sim, é inteiramente possível que você consiga se conectar sem problemas na Rede Steam (cliente), mas o Steam web (site da web) vai se recusar a ouvir se você tiver 100 sessões rodando ao mesmo tempo. O ASF necessita que tanto a Rede Steam quanto o Steam web sejam cooperativos, basta que um caia para que você não consiga mais recuperar de um problema.

Se nada ajudar e você não tiver idéia do que possa estar errado, você pode habilitar o modo `Debug` e ver no registro do ASF porque exatamente as solicitações estão falhando. Por exemplo:

```text
InternalRequest() HEAD https://steamcommunity.com/my/edit/settings
InternalRequest() Forbidden <- HEAD https://steamcommunity.com/my/edit/settings
```

Vê esse código `Forbidden` (`Proibido`)? Isso significa que você foi banido temporariamente por excesso de solicitações, porque você ainda não configurou o `WebLimiterDelay` corretamente (assumindo que você obteve o mesmo código de erro para todas as outras solicitações). Podem haver também outros motivos listados aqui, tais como `InternalServerError` e `ServiceUnavailable` e limites de tempo excedidos que indicam manutenção/problemas no Steam. Você sempre pode tentar visitar o link mencionado pelo ASF e verificar se ele funciona; se não funcionar, então você sabe por que o ASF também não pode acessá-lo. Se funcionar e o mesmo erro não desaparecer depois de um dia ou dois, pode valer a pena investigar e reportar.

Antes de fazer isso você deve **certificar-se de que vale a pena relatar o erro**. Se ele estiver mencionado nesse FAQ, uma questão relacionada a troca por exemplo, então não. Se for problema temporário que aconteceu uma ou duas vezes, principalmente quando sua rede estava instável ou o Steam offline - então, não. No entanto, se você teve esse problema várias vezes seguidas no espaço de 2 dias, reiniciou tanto ASF quanto seu computador e certificou-se que não há nenhuma resposta pra ele no FAQ, então pode valer a pena pedir suporte.

---

### O ASF parece travar e não mostra nada no console até que eu pressione uma tecla!

Você provavelmente está usando o Windows e seu console está com modo de edição rápida ativado. Consulte **[esta pergunta](https://stackoverflow.com/questions/30418886/how-and-why-does-quickedit-mode-in-command-prompt-freeze-applications)** no StackOverflow para obter uma explicação técnica. Você deve desabilitar o modo de edição rápida clicando com o botão direito na sua janela de console do ASF, indo até propriedades e desmarcando a caixa de seleção apropriada.

---

### O ASF não pode aceita ou envia trocas!

O óbvio primeiro: novas contas são limitadas. Até que você desbloqueie a conta colocando pelo menos $5 (dólares) na sua Carteira Steam ou gastando esse valor na loja, o ASF não pode aceitar nem enviar trocas usando essa conta. Neste caso, o ASF indicará que esse inventário parece vazio, porque todas as cartas nele não são trocáveis.

Em seguida, se você não usar **[ASF 2FA](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Two-factor-authentication)**, é possível que o ASF tenha aceitado/enviado a troca, mas você precisa confirmá-la por meio do seu e-mail. Do mesmo jeito, se você usa o 2FA padrão, você precisa confirmar a troca pelo autenticador. As confirmações são **obrigatórias**, então se você não quer aceitá-las manualmente, considere importar seu autenticador para o ASF 2FA.

Observe também que você só pode trocar com seus amigos e pessoas que tenham seu link de troca. Se você está tentando fazer uma troca *Bot -> Master* com o comando `loot`, por exemplo, então você precisa ter o bot na sua lista de amigos ou o seu `SteamTradeToken` declarado na configuração do Bot. Certifique-se de que o token seja válido, caso contrário, você não será capaz de enviar uma troca.

Por último, lembre-se que novos dispositivos tem um bloqueio de trocas de 7 dias, então se você acabou de adicionar sua conta ao ASF, espere pelo menos esses 7 dias - tudo deve funcionar corretamente após esse período. Essa limitação inclui **ambos** aceitar **e** enviar trocas. Nem sempre ele funciona e há pessoas que conseguem enviar e aceitar trocas instantaneamente. No entanto a maioria das pessoas são afetadas e o bloqueio **vai** acontecer, mesmo que você consiga enviar e aceitar trocas através de seu cliente Steam no mesmo computador. Tenha paciencia, não há nada que você possa fazer para acelerar isso. Da mesma forma, você pode ser bloqueado por remover/mudar várias configurações do Steam relacionados à segurança, tal como o 2FA, senha, e-mail e afins. Em geral, verifique se você pode enviar uma troca dessa conta manualmente, caso positivo é provavelmente o bloqueio clássico de 7 dias por conta de um novo dispositivo.

E finalmente, tenha em mente que uma conta pode ter apenas 5 trocas pendentes para outra, então o ASF vai falhar ao enviar trocas se você tem 5 (ou mais) pendentes naquele bot para serem aceitas. Raramente isso é um problema, mas vale mencionar especialmente se você configurou o ASF para enviar trocas automaticamente sem usar o ASF 2FA e esqueceu de confirmá-las.

Se nada aqui te ajudou, você sempre pode habilitar o modo `Debug` e ver porque as solicitações estão falhando. Note que o Steam gera muitas bobagens na maioria das vezes e o motivo pode não fazer nenhum sentido lógico ou pode estar totalmente incorreto - se você decidir interpretar esse motivo você deve ter um conhecimento profundo sobre o Steam e suas falhas. Também é muito comum ver esse problema com nenhuma razão lógica, e a única solução sugerida neste caso é adicionar novamente a conta no ASF (e esperar 7 dias novamente). Às vezes esse problema se corrige *magicamente*, da mesma forma que ele quebra. No entanto, geralmente é só i bloqueio de 7 dias, um problema temporário do Steam ou ambos. É melhor esperar uns dias antes de verificar manualmente o que está errado, a menos que você tem um desejo grande de depurar a causa real (e geralmente você será forçado a esperar mesmo assim, porque a mensagem de erro não vai fazer nenhum sentido, nem te ajudar em nada).

Em todo caso, o ASF pode apenas **tentar** enviar uma solicitação adequada para o Steam para aceitar/enviar trocas. Se o Steam aceita esse pedido ou não, está fora do alcance do ASF, e o ASF não vai fazer funcionar magicamente. Não há nenhum bug relacionado a isso e também não há o que melhorar pois a lógica acontece fora do ASF. Portanto, não peça para consertarmos algo que não está quebrado e também não pergunte por que o ASF não consegue aceitar ou enviar trocas - **Eu não sei, e o ASF também não**. Lide com isso ou conserte você mesmo, se você souber como.

---

### Por que tenho que colocar o código 2FA/SteamGuard em cada login? / *Chave de sessão expirada removida*

O ASF usa chaves de sessão (se você manteve `UseLoginKeys` habilitado) para manter as credenciais válidas, o mesmo mecanismo que o Steam usa - por isso o token 2FA/SteamGuard é necessário apenas uma vez. Porém, devido a comportamentos estranhos e problemas comuns na rede Steam é totalmente possível que essa chave de sessão não seja salva na rede, eu já vi tais problemas não somente no ASF, mas no cliente padrão do Steam também (a necessidade de colocar usuário e senha toda vez, mesmo com a opção "lembre-me nesse computador" marcada).

Você pode remover os arquivos `BotName.db` e `BotName.bin` (caso ele exista) da conta afetada e tentar vincular ASF a sua conta novamente, mas isso provavelmente não vai adiantar. Alguns usuários relataram que **[desautorizar todos os dispositivos](https://store.steampowered.com/twofactor/manage)** do lado do Steam deve ajudar, alterar a senha fará o mesmo. No entanto, estas são apenas soluções que nem sequer têm a garantia de funcionar. a solução real baseada no ASF é importar seu autenticador como **[ASF 2FA](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Two-factor-authentication)** - dessa forma o ASF pode gerar tokens automaticamente quando necessário. e você não precisa colocá-los manualmente. Geralmente esse problema se resolve magicamente sozinho depois de algum tempo, então você pode simplesmente esperar. É claro, você também pode pedir uma solução pra Valve, pois eu não posso forçar a Rede Steam a aceitar nossas chaves de registro.

Além disso você também pode desativar as chaves de sessão definindo o parâmetro `UseLoginKeys` no arquivo de configuração como `false`, mas isso não vai resolver o problema, vai apenas pular a falha inicial acerca das chaves de login. ASF já está ciente do problema explicado aqui e vai tentar o possível para não usar as credenciais de login se ele conseguir garantir ele mesmo as credenciais de login, então não há necessidade de configurar `UseLoginKeys` manualmente se você puder indicar todos os detalhes de login além de usar o ASF 2FA.

---

### Estou recebendo o erro: *Não foi possível iniciar a sessão no Steam: `InvalidPassword` ou `RateLimitExceeded`*

Este erro pode ocorrer por muitos motivos, alguns deles podem ser:

- Combinação de usuário/senha inválidos (obviamente)
- A chave de sessão usada pelo ASF expirou
- Muitas tentativas de conexão em um curto período de tempo (prevenção de força bruta)
- Muitas tentativas falhas de conexão em um curto período de tempo (limite de tentativas)
- Exigência de captcha para se conectar (muito provavelmente causado por um dos dois motivos acima)
- Qualquer outro motivo pelo qual a Rede Steam pode estar te impedindo de se conectar

No caso da força bruta e do limitador de tentativas, o problema vai desaparecer depois de algum tempo, então espere. Se você tem esse problema com frequência, talvez seja aconselhável aumentar o parâmetro `LoginLimiterDelay` na configuração do ASF. Reiniciar excessivamente o programa e outras solicitações de conexão, intencionais ou não, definitivamente não vai ajudar em nada, então tente evitá-las se possível.

No caso de a chave de sessão ter expirado o ASF vai remover a antiga e pedir uma nova na próxima conexão (o que vai exigir seu token 2FA se sua conta estiver protegido por ele. Se sua conta está usando o ASF 2FA, o token será gerado e usado automaticamente). Isso pode naturalmente acontecer ao longo do tempo, mas se você resolver esse problema em cada login, é possível que a Steam por algum motivo decida ignorar nossas tentativas de salvar a chave de login, como mencionado na issue **[acima](#why-do-i-have-to-put-2fasteamguard-code-on-each-login--removed-expired-login-key)**. É claro que você pode desativar `UseLoginKeys`, mas isso só vai tirar a necessidade de remover chaves de sessão espiradas a cada login e não vai resolver o problema. A única solução real para o problema acima é usar o ASF 2FA.

E por último, se você usou o a combinação de usuário + senha errada, obviamente você precisa arrumar ou desabilitar o bot que está tentando se conectar usando essas credenciais. O ASF não consegue adivinhar se `InvalidPassword` significa que as credenciais são inválidas, ou qualquer um dos motivos listados acima, portanto ele continuar tentando até que tenha êxito.

Tenha em mente que o ASF tem seu próprio sistema interno para reagir adequadamente a alguns problemas do Steam, provavelmente ele vai se conectar e retomar o trabalho, portanto não precisa fazer nada se o problema for temporário. Reiniciar o ASF na tentativa de corrigir problemas magicamente só vai piorar as coisas (já que o novo processo do ASF não sabe que o processo anterior não pôde se conectar, e vai tentar se conectar em vez de esperar), então evite fazer isso a não ser que você saiba o que está fazendo.

Finalmente, assim como todas as solicitações Steam, o ASF pode apenas **tentar** se conectar, usando as credenciais fornecidas. Se essa tentativa será bem-sucedida ou não está fora do escopo e da lógica do ASF; não existe nenhum bug, e nada pode ser corrigido ou melhorado com relação a isso.

---

### Não posso inserir detalhes de login que o ASF está pedindo
### `System.InvalidOperationException: Não é possível ler teclas quando o aplicativo não possui um console ou quando a entrada do console foi redirecionada`
### `System.IO.IOException: Input/output error`
### `RequestInput() entrada é inválida!`

Caso esse erro tenha ocorrido durante a entrada no ASF (por exemplo, se você vê `GetUserInput()` na stacktrace), então ele foi causado pelo seu ambiente, que impede o ASF de ler a entrada padrão do seu console. Isso pode ocorrer por muitos motivos, mas o mais comum é você rodar o ASF no ambiente errado (por exemplo, em `systemd`, `nohup` ou `&` segundo plano ao invés de e. . `tela` no Linux). Se o ASF não puder acessar sua entrada padrão, então você verá este erro no registro e a incapacidade do ASF de usar seus dados durante o tempo de execução.

Normalmente, você deve corrigir o problema acima, ou seja, permitir que o ASF acesse a entrada padrão para que você possa fornecer os dados necessários. No entanto, caso você **espere** que isso aconteça e **pretenda** executar o ASF em um ambiente sem entrada, então deve informar explicitamente ao ASF que este é o caso, configurando o modo **[`Headless`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-pt-BR#headless)** de forma apropriada. Isso dirá ao ASF para nunca pedir entradas do usuário sob nenhuma circunstância, permitindo que você execute o ASF em ambientes sem entradas com segurança. Você pode responder a entradas selecionadas por outros meios nesse modo, por exemplo, pela ASF-ui.

---

### `System.Net.Http.WinHttpException: Ocorreu um erro de segurança`

Esse erro acontece quando o ASF não consegue estabelecer conexão segura com o servidor especificado, quase sempre por problemas com certificados SSL.

Em quase todos os casos esse erro é causado por **data/hora errados em seu computador**. Todo certificado SSL tem uma data de emissão e uma de validade. Se a sua data for inválida e estiver fora desses dois limites, o certificado não poderá ser confiável devido a um potencial ataque **[MITM](https://en.wikipedia.org/wiki/Man-in-the-middle_attack)** e o ASF se recusa a estabelecer uma conexão.

A solução arrumar a data no seu computador. É altamente recomendado usar a sincronização automática de data, como a sincronização nativa do Windows ou o `ntpd` no Linux.

Se você tem certeza de que a data no seu computador está certa e mesmo assim o erro persiste, então, assumindo que não é uma questão temporária, os certificados SSL em que seu sistema confia podem estar desatualizados ou inválidos. Neste caso você deve garantir que seu computador pode estabelecer conexões seguras, por exemplo, verificando se você pode acessar `https://github.com` com qualquer navegador de sua escolha, ou uma ferramenta CLI como `curl`. Caso você tenha confirmado que isso funciona corretamente, sinta-se à vontade para nos pedir suporte.

---

### `System.Threading.Tasks.TaskCanceledException: Uma tarefa foi cancelada`

Este aviso significa que o Steam não respondeu à solicitação do ASF no tempo esperado. Isso normalmente é causado por falhas da rede Steam e não afeta em nada o ASF. Em outros casos é o mesmo que pedidos falhando após 5 tentativas. Reportar esses problemas não faz sentido na maioria das vezes, já que não podemos forçar o Steam a responder nossas solicitações.

---

### `O inicializador de tipo de 'System.Security.Cryptography.CngKeyLite' acionou uma exceção`

Esse problema é quase exclusivamente causado por conta do serviço do windows `Isolamento de Chave CNG` estar parado/desabilitado, ele fornece a funcionalidade de criptografia básica para o ASF, sem o qual o programa não consegue rodar. Você pode resolver este problema abrindo `services.msc` e garantindo que o serviço `Isolamento de Chave CNG` não esteja desativado na inicialização e esteja atualmente em execução.

---

### O ASF está sendo detectado como um malware pelo meu AntiVirus! O que está acontecendo?

**Certifique-se de que você baixou o ASF de uma fonte confiável**. A única fonte oficial e confiável é a página de ****[lançamentos do ASF](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)**** no GitHub (que também é a fonte para as atualizações automáticas do ASF). ****Qualquer outra fonte é considerada não confiável por definição e pode conter malware adicionado por terceiros****. Você não deve confiar em nenhum outro local de download; sempre garanta que seu ASF venha de nós.

Se você confirmou que o ASF foi baixado de fonte confiável, então muito provavelmente é simplesmente um falso positivo. Este **aconteceu no passado**, **está acontecendo agora mesmo**e **vai acontecer no futuro**. Se você está preocupado com a segurança ao usar ASF, sugiro verificar o ASF com vários antivírus diferentes para ver a proporção real de detecção, por exemplo através do **[VirusTotal](https://www.virustotal.com)** (ou qualquer outro serviço da web semelhante que preferir).

Se o antivírus que você está usando detectar erroneamente o ASF como um malware, então **é uma boa ideia enviar esta amostra do arquivo para os desenvolvedores do seu antivírus, para que possam analisá-lo e melhorar sua ferramente de detecção**, já que claramente ela não está funcionando tão bem quanto você acha que ele deveria. Isso não é um problema no código do ASF e também não há nada para para nós consertarmos, já que não estamos distribuindo malware algum, portanto não faz qualquer sentido nos relatar esses falsos positivos. Nós recomendamos fortemente enviar uma amostra do ASF para posterior análise como dito acima, mas se você não quiser se preocupar com isso, então você pode adicionar o ASF para algum tipo de lista de exceções do antivírus, desativar seu antivírus ou simplesmente usar outro. Infelizmente, estamos acostumados com antivírus sendo estúpidos, já que de vez em quando alguns antivírus detectam o ASF como um vírus, o que normalmente dura muito pouco tempo até ser arrumado pelos desenvolvedores, mas como nós apontamos acima - **aconteceu**, **acontece** e **acontecerá** o tempo todo. O ASF não inclui qualquer código malicioso, você pode revisar o código do ASF e mesmo compilar da fonte se quiser. Nós não somos hackers para esconder o código do ASF de uma forma que ele não seja detectado pelo antivírus e não retorne falsos positivos, então não espere que nós arrumemos o que não está estragado; não há "vírus" para ser arrumado.