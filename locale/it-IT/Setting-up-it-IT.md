# Primi passi

Se sei qui per la prima volta, benvenuto! Siamo felici di vedere un altro viaggiatore interessato nel nostro progetto, ma tieni a mente che da un grande potere derivano grandi responsabilità - ASF è in grado di fare innumerevoli cose con Steam, ma soltanto finché **hai la volontà di imparare ad utilizzarlo**. C'è da considerare una ripida curva d'apprendimento e per questo ci aspettiamo che tu legga a dovere questo wiki, dove viene spiegato nel dettaglio il funzionamento di ogni cosa.

Se sei ancora qui vuol dire che hai già letto l'introduzione, il che è positivo. A meno che non ci sei passato sopra, e in tal caso sappi che presto **[avrai il tuo bel da fare](https://www.youtube.com/watch?v=WJgt6m6njVw)**... In ogni caso, ASF è un'app per console, il che significa che il programma stesso non ha una GUI amichevole a cui sei abituato in generale, almeno fuori dalla scatola. ASF è stato principalmente pensato per essere eseguito su server, quindi si comporta più come un servizio (o daemon) che come un'applicazione classica.

Tuttavia ciò non significa che tu non possa usarlo sul tuo PC o che farlo funzionare sia più complicato del solito, per niente. ASF è un programma standalone che non necessita di installazione, subito pronto per essere utilizzato, ma che necessita d'essere configurato per poter essere di qualche uso. È infatti la sua configurazione che dirà ad ASF quello che deve fare una volta avviato. Se lo avvii senza averlo configurato, ASF semplicemente non farà nulla.

---

## Installazione per ogni OS

Il linea generale, ecco cosa faremo nei prossimi minuti:
- Installa **[.NET prerequisiti](#net-prerequisites)**.
- Scaricare **[l'ultima versione di ASF](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)** specifica per il tuo sistema operativo.
- Estrae l'archivio in una nuova posizione.
- **[Configurare ASF](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)**.
- Avviare ASF e vederlo all'opera.

Suona piuttosto semplice, vero? Allora iniziamo.

---

### .NET prerequisiti

Il primo passo consiste nell'assicurarsi che il proprio OS possa eseguire ASF correttamente. ASF è scritto in C#, basato sulla piattaforma .NET e può richiedere librerie native che non sono ancora disponibili sulla tua piattaforma. A seconda che si utilizza Windows, Linux o macOS, si avrà diversi requisiti, anche se tutti sono elencati in **[. ET prerequisiti](https://docs.microsoft.com/dotnet/core/install)** documento che dovresti seguire. È la guida di riferimento che dovresti usare, ma per rendere le cose più semplici ed evitare di farti leggere troppo, sono anche riassunte in dettaglio qui sotto.

È perfettamente normale che alcuni, o anche tutti i prerequisiti siano già presenti nel tuo sistema, magari perché installati da applicazioni di terze parti che stai usando. Nonostante ciò, devi assicurarti che sia davvero questo il caso eseguendo l'installazione di ogni requisito per il tuo OS - senza di essi, ASF non funzionerà.

Tenete a mente che non è necessario fare altro per le costruzioni specifiche del sistema operativo, in particolare installazione. ET SDK o anche runtime, poiché il pacchetto specifico per il sistema operativo include già tutto questo. Hai bisogno solo di prerequisiti .NET (dipendenze) per eseguire .NET runtime incluso in ASF.

#### **[Windows](https://docs.microsoft.com/dotnet/core/install/windows)**:
- **[Microsoft Visual C++ Redistributable Update](https://docs.microsoft.com/cpp/windows/latest-supported-vc-redist?view=msvc-170#visual-studio-2015-2017-2019-and-2022)** (**[x64](https://aka.ms/vs/17/release/vc_redist.x64.exe)** per 64 bit, **[x86](https://aka.ms/vs/17/release/vc_redist.x86.exe)** per 32 bit o **[arm64](https://aka.ms/vs/17/release/vc_redist.arm64.exe)** per ARM a 64 bit
- È fortemente consigliato assicurarsi gli aggiornamenti di Windows siano tutti installati. Se non li hai abilitati, poi per lo meno hai bisogno di **[KB2533623](https://support.microsoft.com/en-us/help/2533623/microsoft-security-advisory-insecure-library-loading-could-allow-remot)** e **[KB2999226](https://support.microsoft.com/en-us/help/2999226/update-for-universal-c-runtime-in-windows)**, ma potrebbero essere necessari ulteriori aggiornamenti. Non è necessario installarli se il vostro Windows è aggiornato.

#### **[Linux](https://docs.microsoft.com/dotnet/core/install/linux)**:
Il nome del pacchetto varia in base alla distribuzione di Linux che stai usando, ma elencheremo quelli che sono i più comuni. Li puoi ottenere dal tuo gestore di pacchetti nativo in base all'OS che usi (come `apt` per Debian, o `yum` per CentOS).

- `ca-certificates` (certificati SSL affidabili standard per creare connessioni HTTPS)
- `libc6` (`libc`)
- `libgcc-s1` (`libgcc1`, `libgcc`)
- `libicu` (`icu-libs`, ultima versione per la tua distribuzione, ad esempio `libicu72`)
- `libgssapi-krb5-2` (`libkrb5-3`, `krb5-libs`)
- `libssl3` (`libssl`, `openssl-libs`, ultima versione per la tua distribuzione, almeno `1.1.X`)
- `libstdc++6` (`libstdc++`, nella versione `5.0` o superiore)
- `zlib1g` (`zlib`)

Almeno una maggioranza di questi dovrebbe essere già nativamente disponibile sul vostro sistema. The minimal installation of Debian stable required only `libicu72`.

#### **[macOS](https://docs.microsoft.com/dotnet/core/install/macos)**:
- Nessuno per ora, ma si dovrebbe avere l'ultima versione di macOS installato, almeno 12.0+

---

### Download

Ora che abbiamo i requisiti necessari, il prossimo passo sarà scaricare **[l'ultima versione di ASF](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)**. ASF è disponibile in molte varianti, ma tu sei interessato al pacchetto corrispondente al tuo sistema sperativo ed architettura. Ad esempio, se stai usando `Win`dows a `64` bit, allora ti servirà il pacchetto `ASF-win-x64`. Per maggiori informazioni sulle versioni disponibili, consulta la sezione **[compatibilità](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility)**. ASF è anche in grado di funzionare su sistemi operativi per i quali non è disponibile un pacchetto specifico, come **Windows a 32 bit**; se questo è il tuo caso, vai direttamente alla sezione **[setup generico](#generic-setup)**.

![Asset](https://i.imgur.com/Ym2xPE5.png)

Dopo il download, inizia estraendo i file dell'archivio in cartella dedicata. Se hai bisogno di uno strumento specifico per questo, **[7-zip](https://www.7-zip.org)** lo farà, ma tutte le utility standard come `unzip` da Linux/macOS dovrebbero funzionare senza problemi.

Assicurati di estrarre ASF **in una cartella ad esso destinata** e non in una che stai già usando per qualcos'altro - gli aggiornamenti automatici di ASF elimineranno ogni altro file già presente e non necessario al programma, il che significa perdere qualsiasi file non associato ad ASF. Se hai script aggiuntivi o file che vuoi usare con ASF, mettili in una cartella superiore.

Una struttura ideale è simile a questa:

```text
C:\ASF (where you put your own things)
    ├── ASF shortcut.lnk (optional)
    ├── Config shortcut.lnk (optional)
    ├── Commands.txt (optional)
    ├── MyExtraScript.bat (optional)
    ├── (...) (any other files of your choice, optional)
    └── Core (dedicated to ASF only, where you extract the archive)
         ├── ArchiSteamFarm(.exe)
         ├── config
         ├── logs
         ├── plugins
         └── (...)
```

---

### Configurazione

Siamo ora pronti per affrontare l'ultima tappa, la configurazione. La regola generale del pollice è che **se non conosci o non capisci alcune impostazioni, si dovrebbe lasciare con il suo valore predefinito, senza cambiare nulla**. ASF offre innumerevoli modi per configurare, personalizzare e modificare quasi tutte le sue funzionalità, ma si dovrebbe evitare che all'inizio, piuttosto avere un esempio di lavoro prima, e solo allora iniziare a scavare in opzioni aggiuntive, con l'aiuto della pagina **[di configurazione](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** sulla wiki che spiega **tutto ciò che** riguarda la configurazione.

La configurazione di ASF può essere effettuata in almeno tre modi: tramite il nostro generatore di configurazione web, ASF-ui o manualmente. Ciò è spiegato nel dettaglio nella sezione **[configurazione](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)**, quindi fai riferimento ad essa se vuoi informazioni più dettagliate. Useremo il generatore di configurazione web come punto di partenza.

Apri la pagina del nostro **[generatore di configurazioni web](https://justarchinet.github.io/ASF-WebConfigGenerator)** con il browser che preferisci, avrai bisogno di abilitare javascript in caso tu lo abbia disabilitato manualmente. Raccomandiamo Chrome o Firefox, ma dovrebbe funzionare con i browser più usati.

Una volta caricata la pagina, clicca su "Bot". Dovresti avere davanti una pagina simile a questa:

![Bot tab](https://i.imgur.com/aF3k8Rg.png)

Se per qualche motivo la versione di ASF che hai appena scaricato è più vecchia di quella preselezionata dal generatore di configurazioni, seleziona la versione corretta dal menu a discesa. Ciò può accadere dacché il configuratore può essere usato anche per versioni più recenti di ASF, le "pre-release", che però non sono ancora ritenute stabili. Tu hai invece scaricato la più recente versione stabile di ASF, la cui affidabilità è stata comprovata.

Inizia dall'inserire il nome del tuo bot nel campo evidenziato in rosso. Può essere qualsiasi nome che tu desideri utilizzare, come il tuo nickname, nome dell'account, un numero o altro. C'è solo una parola che non puoi utilizzare, ed è `ASF`, poichè è riservata al file di configurazione generale. Inoltre, il nome del tuo bot non può iniziare con un punto (ASF ignora intenzionalmente questi file). Raccomandiamo inoltre di evitare l'uso degli spazi, ma puoi usare `_` come un separatore tra le parole se necessario.

Dopo aver deciso il nome del bot, clicca il bottone con il tick nella sezione `Enabled</0. Questo dichiara ad ASF se il bot deve essere avviato automaticamente dopo il lancio del programma.</p>

<p spaces-before="0">Ora puoi scegliere tra due cose:</p>

<ul>
<li>Puoi inserire i tuoi dati nel campo <code>SteamLogin` e la tua password in `SteamPassword`</li>
- O puoi lasciarli vuoti</ul>

Facendo la prima cosa, autorizzi ASF ad utilizzare automaticamente le credenziali del tuo account durante il lancio del programma, evitando così di inserirle manualmente ogni volta che ASF ne ha bisogno. Puoi tuttavia decidere di ometterle: in questo caso non vengono salvate, perciò ASF non potrà iniziare automaticamente il suo lavoro senza il tuo aiuto e dovrai inserirli mentre il programma è in esecuzione.

ASF richiede le tue credenziali di accesso perchè include la propria implementazione del client di Steam, e per accedere ha bisogno degli stessi dettagli che utilizzi tu. Le tue credenziali di login non sono salvate da nessuna parte, ma solo sul tuo PC nella cartella `config` di ASF. Il nostro generazione di configurazioni web è basato sul client, e ciò significa che il codice viene eseguito solo in locale nel tuo browser per generare configurazioni valide di ASF. Non c'è quindi bisogno di preoccuparsi di eventuali fughe di dati sensibili. Nel caso non volessi inserire le tue credenziali lì, lo capiamo, e puoi inserirle manualmente più tardi in file generati, od ometterle interamente ed inserirle solamente nel prompt dei comandi di ASF. Per saperne di più sulla sicurezza, visita la sezione **[configuration](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)**.

Puoi anche scegliere di lasciare un solo campo vuoto, come la `Password di Steam`, ed ASF utilizzerà automaticamente le tue credenziali, ma chiederà comunque l'inserimento di una password (simile al Client di Steam). Se utilizzi il sistema di controllo parentale di Steam per sbloccare l'account, dovrai inserirlo nel campo `SteamParentalCode`.

Dopo le tue decisioni e i dettagli facoltativi, la pagina web apparirà simile a quella qui sotto:

![Bot tab 2](https://i.imgur.com/yf54Ouc.png)

Ora puoi premere il tasto "download" ed il nostro generatore di configurazioni web genererà un file `json` basato sul nome scelto. Salva quel file nella directory `di configurazione` che si trova nella cartella in cui hai estratto il nostro file zip nel passaggio precedente.

La cartella `config` ora sarà simile a questa:

![Struttura 2](https://i.imgur.com/crWdjcp.png)

Congratulazioni! Hai appena completato la configurazione fondamentale del bot ASF. La estenderemo a breve, ma per ora questo è tutto quello di cui hai bisogno.

---

### Eseguire ASF

Ora sei pronto per avviare il programma per la prima volta. Basta fare doppio clic sul binario `ArchiSteamFarm` nella directory ASF. Puoi anche avviarlo dalla console.

Dopo aver fatto tutto ciò, se hai installato tutte le dipendenze richieste nella prima parte, ASF si avvierà correttamente, noterà il tuo bot (se non hai dimenticato di inserire la configurazione generata nella cartella `config`), e proverà ad accedere:

![ASF](https://i.imgur.com/u5hrSFz.png)

Se hai fornito `SteamLogin` e `SteamPassword` ad ASF, ti sarà solamente chiesto il token per SteamGuard (e-mail, 2FA o nessuno, a seconda delle tue impostazioni di Steam). Se non lo hai fatto, ti sarà chiesto anche di inserire il nome utente e la password di Steam.

Ora sarebbe un buon momento per rivedere la nostra sezione **[comunicazione remota](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Remote-communication)** se sei preoccupato di cose ASF è programmato per fare, incluse le azioni che prenderà nel tuo nome, ad esempio unirsi al nostro gruppo Steam.

Dopo aver passato attraverso il cancello di accesso iniziale, supponendo che i tuoi dati siano corretti, accederai con successo, e ASF inizierà a coltivare usando le impostazioni predefinite che non hai cambiato da adesso:

![ASF 2](https://i.imgur.com/Cb7DBl4.png)

Questo prova che ASF sta facendo un ottimo lavoro sul tuo account, ed ora puoi minimizzare il programma e fare qualcos'altro. Dopo un po'di tempo (a seconda della **[performance](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance)**), vedrai le carte di Steam arrivare lentamente nel tuo inventario. Naturalmente, perché ciò accada è necessario avere giochi validi per la fattoria, mostrando come "puoi ottenere altre X gocce di carte da giocare a questo gioco" sulla tua pagina **[badges](https://steamcommunity.com/my/badges)** - se non ci sono giochi da coltivare, poi ASF affermerà che non c'è nulla da fare, come indicato nella nostra **[FAQ](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/FAQ#what-is-asf)**.

Con questo si conclude la nostra guida fondamentale sull'impostare ASF. Ora puoi decidere se vuoi configurare ancora di più ASF, oppure lasciare che faccia il suo lavoro con le impostazioni predefinite. Ora ci occuperemo di altri dettagli base, per poi lasciarti l'intera wiki per scoprire cose nuove.

---

### Configurazione avanzata

#### Allevare più conti in una volta

ASF supporta l'agricoltura più di un conto alla volta, che è la sua funzione primaria. Puoi aggiungere altri account ad ASF generando più file di configurazione dei bot, esattamente come hai generato il primo qualche minuto fa. Devi solo assicurarti di due cose:

- Nome del bot unico, se hai già il tuo primo bot chiamato "MainAccount", non potrai averne un altro con lo stesso nome.
- Dettagli di accesso validi, come `SteamLogin`, `SteamPassword` e `SteamParentalCode` (se usi le impostazioni di controllo parentale di Steam)

In altre parole, ritorna nuovamente alla configurazione ed esegui esattamente gli stessi passaggi per il tuo secondo o terzo account. Ricorda di usare nomi unici per tutti i tuoi bot.

---

#### Modifica delle impostazioni

Puoi cambiare le impostazioni esistenti creando un nuovo file di configurazione. Se non hai chiuso il nostro generatore di configurazioni web, clicca su "toggle advanced settings" e vedi cosa c'è da scoprire. Per questo tutorial cambieremo l'impostazione `CustomGamePlayedWhileFarming` , che consente di impostare il nome personalizzato visualizzato quando ASF è allevamento, invece di mostrare la partita reale.

Quindi facciamo questo, se esegui ASF e inizi a coltivare, nelle impostazioni predefinite vedrai che il tuo account Steam è in gioco ora:

![Vapore](https://i.imgur.com/1VCDrGC.png)

Cambiamo il nome del gioco. Attiva le impostazioni avanzate nel generatore di configurazioni web, e trova `CustomGamePlayedWhileFarming`. Una volta fatto questo, metti il tuo testo personalizzato che vuoi far mostrare, come "Farmando carte":

![Bot tab 3](https://i.imgur.com/gHqdEqb.png)

Ora scarica il nuovo file di configurazione e **sovrascrivi** quello esistente. Puoi anche eliminare il file vecchio ed inserire quello nuovo, ovviamente.

Una volta fatto questo, fai ripartire ASF e noterai che il programma mostra il tuo testo personalizzato su Steam:

![Vapore 2](https://i.imgur.com/vZg0G8P.png)

Questo conferma che hai modificato con successo la tua configurazione. Nello stesso modo è possibile modificare le proprietà globali di ASF, passando dalla scheda bot alla scheda "ASF", scaricando generato `ASF. son` config file e inserirlo nella tua `configurazione`.

Modificare le configurazioni di ASF può essere fatto molto più facile utilizzando il nostro frontend ASF-ui, che verrà spiegato più avanti.

---

#### Utilizzo di ASF-ui

ASF è un'applicazione via terminale che non include un'interfaccia grafica. Tuttavia, stiamo lavorando attivamente sul frontend **[ASF-ui](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/IPC#asf-ui)** alla nostra interfaccia IPC, che può essere un modo molto decente e facile da usare per accedere a varie funzionalità di ASF.

Per poter utilizzare ASF-ui, è necessario abilitare `IPC` che è l'opzione predefinita. Una volta avviato ASF, dovresti essere in grado di confermare che ha avviato correttamente l'interfaccia IPC automaticamente:

![IPC](https://i.imgur.com/ZmkO8pk.png)

È possibile accedere all'interfaccia IPC di ASF sotto **[questo link](http://localhost:1242)** , finché ASF è in esecuzione, dalla stessa macchina. È possibile utilizzare ASF-ui per vari scopi, ad esempio la modifica dei file di configurazione sul posto o l'invio di comandi **[](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)**. Sentiti libero di dare un'occhiata in giro per scoprire tutte le funzionalità di ASF-ui.

![ASF-ui](https://raw.githubusercontent.com/JustArchiNET/ASF-ui/main/.github/previews/bots.png)

---

### Sommario

Hai impostato con successo ASF per utilizzare i tuoi account Steam e lo hai già personalizzato a tuo piacimento. Se hai seguito la nostra intera guida, poi è anche riuscito a modificare ASF attraverso la nostra interfaccia ASF-ui e ha scoperto che ASF ha effettivamente una GUI di qualche tipo. Ora è un buon momento per leggere la nostra intera sezione di configurazione **[](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** per sapere cosa fanno tutte le diverse impostazioni che hai visto, e ciò che ASF ha da offrire. Se hai inciampato su qualche problema o hai qualche domanda generica, leggi invece la nostra **[FAQ](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/FAQ)** che dovrebbe coprire tutti, o almeno una stragrande maggioranza delle domande che si possono avere. Se volete imparare tutto su ASF e come può rendere la vostra vita più facile, dirigiti verso il resto di **[la nostra wiki](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Home)**. Se avete scoperto il nostro programma per essere utile per voi e apprezzate l'enorme quantità di lavoro che è stato messo in esso, puoi anche considerare una donazione **[](https://github.com/JustArchiNET/ArchiSteamFarm?tab=readme-ov-file#archisteamfarm)** per la nostra causa. In ogni caso, divertiti!

---

## Configurazione generica

Questa configurazione è per gli utenti avanzati che vogliono impostare ASF da eseguire nella variante **[generica](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility#generic)**. Pur essendo più fastidiosi nell'uso di varianti **[specifiche per il sistema operativo](#os-specific-setup)**, sono anche dotati di vantaggi aggiuntivi.

Si desidera utilizzare la variante `generica` principalmente in quelle situazioni (ma ovviamente è possibile utilizzarla senza riserva):
- Quando stai usando il sistema operativo per il quale non costruiamo un pacchetto specifico per il sistema operativo (come Windows a 32-bit)
- Quando si dispone già di .NET Runtime/SDK, o si desidera installare e utilizzare uno
- Quando si desidera ridurre al minimo le dimensioni della struttura ASF e l'impronta di memoria gestendo da soli i requisiti di runtime
- Quando si desidera utilizzare un plugin **[personalizzato](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Plugins)** che richiede una configurazione `generica` di ASF per funzionare correttamente (a causa di dipendenze native mancanti)

Tuttavia, tieni presente che sei responsabile di .NET runtime in questo caso. Ciò significa che se il tuo SDK .NET (runtime) non è disponibile, obsoleto o rotto, ASF non funzionerà. Questo è il motivo per cui non consigliamo questa configurazione per gli utenti casuali, dal momento che ora è necessario assicurarsi che il vostro . ET SDK (runtime) corrisponde ai requisiti di ASF e può eseguire ASF, invece di **noi** assicurando che il nostro . ET runtime in bundle con ASF può farlo.

Per il pacchetto `generico` è possibile seguire l'intera guida specifica del sistema operativo sopra, con due piccole modifiche. Oltre all'installazione dei prerequisiti .NET, si desidera anche installare .NET SDK, e invece di avere OS-specific `ArchiSteamFarm(. xe)` file eseguibile, ora hai un generico `ArchiSteamFarm.dll` solo binario. Tutto il resto è esattamente lo stesso.

Con passaggi aggiuntivi:
- Installa **[.NET prerequisiti](#net-prerequisites)**.
- Installa **[.NET SDK](https://www.microsoft.com/net/download)** (o almeno ASP.NET Core e .NET runtimes) adatti al tuo sistema operativo. È molto probabile che si desidera utilizzare un installer. Fare riferimento ai requisiti di esecuzione **[](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility#runtime-requirements)** se non sei sicuro di quale versione installare.
- Scarica l'ultima versione **[di ASF](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)** nella variante `generica`.
- Estrae l'archivio in una nuova posizione.
- **[Configurare ASF](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)**.
- Launch ASF by either using a helper script or executing `dotnet /path/to/ArchiSteamFarm.dll` manually from your favourite shell.

Script di aiuto (come `ArchiSteamFarm.cmd` per Windows e `ArchiSteamFarm. h` per Linux/macOS) si trovano accanto ad `ArchiSteamFarm. ll` binario - questi sono inclusi solo nella variante `generica`. Puoi usarli se non vuoi eseguire manualmente il comando `dotnet`. Ovviamente gli script helper non funzioneranno se non hai installato. ET SDK e non hai un eseguibile `dotnet` disponibile nel tuo `PATH`. Gli script Helper sono completamente opzionali da usare, puoi sempre manualmente `dotnet /path/to/ArchiSteamFarm.dll`.