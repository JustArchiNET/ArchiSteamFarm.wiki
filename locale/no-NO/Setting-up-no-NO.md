# Definer

Kom hit for første gang du kom deg vel! We're very happy to see yet another traveler that is interested in our project, although bear in mind that with great power comes great responsibility - ASF is capable of doing a lot of different Steam-related things, but only as long as you **care enough to learn how to use it**. Det er en bratt læringskurve involvert her, og vi forventer fra deg å lese wikien i denne sammenhengen. noe som forklarer i detalj hvordan alt fungerer.

Dersom du fortsatt er her, betyr det at du har skrevet inn teksten vår over, som er fin her. Unless you skipped over it, then you're going to have a **[bad time](https://www.youtube.com/watch?v=WJgt6m6njVw)** soon enough... Uansett, ASF er en konsollapp som betyr at programmet selv ikke har et vennlig GUI som du er generelt i bruk til, minst ut av boksen. ASF skulle hovedsakelig kjøres på servere, så det fungerer som en tjeneste (daemon) og ikke en skrivebordsapp.

Dette betyr imidlertid ikke at du ikke kan bruke den på PCen eller at den bruker den på en måte som er mer komplisert enn vanlig. ingenting som det. ASF er et frittstående program som ikke trenger installasjon, og fungerer ut av boksen med en gang, men krever konfigurasjon før det blir nyttig. Konfigurasjonen forteller ASF hva den faktisk skal gjøre etter at du starter den. Hvis du starter den uten konfigurasjon, så ASF ikke gjør noe, enkelt.

---

## OS-spesifikt oppsett

Generelt sett er det dette vi skal gjøre i løpet av de neste minuttene:
- Installer **[.NET forutsetninger](#net-prerequisites)**.
- Last ned **[siste ASF-utgave](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)** på egnet OS-spesifikk variant.
- Pakk ut arkivet til ny plassering.
- **[Konfigurer ASF](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)**.
- Start ASF for å se magien.

Lyder enkelt nok, høyre? Så la oss komme gjennom.

---

### .NET forutsetninger

Første steg er å påse at ditt OS kan til og med starte ASF riktig. ASF er skrevet i C#, basert på .NET-plattform og kan kreve innebygde biblioteker som ikke er tilgjengelige på plattformen din ennå. Avhengig av om du bruker Windows, Linux eller macOS vil du ha forskjellige krav, selv om alle er oppført i **[. ET forutsetter](https://docs.microsoft.com/dotnet/core/install)** -dokumentet du bør følge. Dette er vårt referansemateriale som bør brukes, men for enkelhets skyld har vi også detaljerte alle nødvendige pakker nedenfor, så du ikke trenger å lese hele dokumentet.

Det er helt normalt at noen (eller til og med alle) avhengigheter allerede eksisterer på grunn av at du er installert av tredjeparts programvare som du bruker. Likevel bør du forsikre deg om at det er virkelig tilfellet ved å kjøre passende installasjonsprogram for ditt OS - uten disse avhengighetene ASF vil ikke starte i det hele tatt.

Husk at du ikke trenger å gjøre noe annet for OS-spesifikke bygg, og da spesielt installere . ET SDK eller til og med kjøretid, siden OS-spesifikk pakke inneholder alt dette allerede. Du trenger bare .NET-forutsetninger (avhengigheter) for å kjøre .NET kjøretid som er inkludert i ASF.

#### **[Windows](https://docs.microsoft.com/dotnet/core/install/windows)**:
- **[Microsoft Visual C++ Redistributerbar oppdatering](https://docs.microsoft.com/cpp/windows/latest-supported-vc-redist?view=msvc-170#visual-studio-2015-2017-2019-and-2022)** (**[x64](https://aka.ms/vs/17/release/vc_redist.x64.exe)** for 64-bit, **[x86](https://aka.ms/vs/17/release/vc_redist.x86.exe)** for 32-bit eller **[arm64](https://aka.ms/vs/17/release/vc_redist.arm64.exe)** for 64-bit ARM)
- Det er sterkt anbefalt å sikre at alle Windows-oppdateringer er allerede installert. Hvis du ikke har dem aktivert, deretter den minste du trenger **[KB2533623](https://support.microsoft.com/en-us/help/2533623/microsoft-security-advisory-insecure-library-loading-could-allow-remot)** og **[KB2999226](https://support.microsoft.com/en-us/help/2999226/update-for-universal-c-runtime-in-windows)**, Det kan være behov for flere oppdateringer. Du trenger ikke installere dem hvis Windows er oppdatert.

#### **[Linux](https://docs.microsoft.com/dotnet/core/install/linux)**:
Pakkenavnene avhenger av Linux distribusjonen du bruker, vi har listet de vanligste. Du kan få alle med innebygd pakkebehandler for ditt OS (for eksempel `kjapt` for Debian eller `yum` for senter).

- `ca-certificates` (standard klarerte SSL-sertifikater for å gjøre HTTPS-tilkoblinger)
- `libc6` (`libc`)
- `libgcc-s1` (`libgcc1`, `libgcc`)
- `libicu` (`icu-libs`, siste versjon for din distribusjon, for eksempel `libicu72`)
- `libgssapi-krb5-2` (`libkrb5-3`, `krb5-libs`)
- `libssl3` (`libsl`, `openssl-libs`, nyeste versjon for distribusjon, minst `1.1.X`)
- `libstdc+6` (`libstdc++`, i versjon `5.0` eller høyere)
- `zlib1g` (`zlib`)

Minst et flertall av disse skal allerede være naturlig tilgjengelig på systemet ditt. minimal installasjon av Debian stabil krever bare `libicu72`.

#### **[macOS](https://docs.microsoft.com/dotnet/core/install/macos)**:
- Ingen i nå, men du bør ha den siste versjonen av macOS installert, minst 12.0+

---

### Laster ned

Siden vi allerede har nødvendige avhengigheter lastes neste steg ned **[siste utgave av ASF](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)**. ASF finnes i mange varianter, men du er interessert i en pakke som passer til operativsystemet og arkitekturen. For eksempel, hvis du bruker `64`- bit `Vinn`dows, så ønsker du at `ASF-win-x64` pakken. For mer informasjon om tilgjengelige varianter, besøk **[kompatibilitet](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility)** avsnitt. ASF kan også kjøre på OSes som vi ikke bygger OS-spesifikk pakke, for eksempel **32-bit Windows**, gå over til **[generisk oppsett](#generic-setup)** for det.

![Eiendeler](https://i.imgur.com/Ym2xPE5.png)

Etter nedlasting, start fra å pakke ut zip-filen til sin egen mappe. Hvis du trenger et spesifikt verktøy for det, **[7-zip](https://www.7-zip.org)** vil gjøre det, men alle standardverktøy som `unzip` fra Linux/macOS bør også fungere uten problemer.

anbefales å pakke ut ASF til **dets egen katalog** og ikke til en eksisterende mappe du allerede bruker for noe annet - ASFs auto-oppdateringer-funksjon vil slette alle gamle og ikke-relaterte filer når de oppgraderes, som kan føre til at du mister noe uperelatert som du setter i ASF-mappen. Hvis du har ekstra skript eller filer som du ønsker å bruke sammen med ASF, legg dem i en mappe ovenfor.

Et eksempel på en struktur vil se slik ut:

```text
C:\ASF (hvor du putter dine egne ting)
    Glen-ASF shortcut.lnk (valgfritt)
    ó Config shortcut. nk (valgfri)
    Conoco″Commmands.txt (valgfritt)
    ÷ MyExtraScript.bat (valgal)
    ₀″(... (alle andre filer av ditt valg, valgfri)
    ARS Core (dedikert kun til ASF, der du trakk ut arkivet
         ε″″ArchiSteamFarm(. xe)
         :snow∙config
         edrelog
         φ plugins
         Conocominecraftminecraftθ (...)
```

---

### Konfigurasjon

Nå er vi klare til å gjøre det siste trinnet, konfigurasjonen. Hovedregelen for tommelen er at **hvis du ikke vet eller ikke forstår noen innstilling, du bør la den ligge med sin standardverdi uten å endre noe**. ASF tilbyr utallige måter å konfigurere, tilpasse og tilpasse nesten alle funksjonene, men du bør unngå det i begynnelsen, heller ha et arbeidseksempel først, og bare start å grave i flere alternativer, ved hjelp av **[konfigurasjonen](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** side på wiki som forklarer **alt** som er knyttet til konfigurasjon.

ASF-konfigurasjoner kan gjøres på minst tre måter - gjennom vår konfigurasjonsgenerator, ASF-ui eller manuelt. Dette er forklart inngående i **[konfigurasjonen](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** avsnitt, så referer til det hvis du vil ha mer detaljert informasjon. Vi bruker webconfig generator som et utgangspunkt.

Gå til vår **[konfigurasjonsgenerator](https://justarchinet.github.io/ASF-WebConfigGenerator)** side med din favoritt nettleser, Du må ha javascript aktivert i tilfelle du manuelt deaktivert det. Vi anbefaler Chrome eller Firefox, men det skal fungere i alle de mest populære nettleserne.

Etter at siden er åpnet, bytt til "Bot"-fanen. Nå skal du få se en side tilsvarende den som er nedenfor:

![Bot tab](https://i.imgur.com/aF3k8Rg.png)

Hvis denne versjonen av ASF som du nettopp har lastet ned er eldre enn hva konfigurasjonsgeneratoren er satt til å bruke som standard, Velg kun din ASF versjon fra nedtrekksmenyen. Dette kan skje siden konfigurasjonsgeneratoren kan brukes til å generere konfigurasjoner til nyere (forhånds-versjon) ASF-versjoner som ikke var merket som stabile ennå. Du har lastet ned siste stabile utgivelse av ASF som er bekreftet for å fungere pålitelig.

Begynn med å sette navn til boten din i feltet som uthevet rødt. Dette kan være hvilket som helst navn du vil bruke, slik som ditt kallenavn, kontonavn, et nummer eller noe annet. Det er bare ett ord du ikke kan bruke, `ASF`, siden nøkkelordet er reservert for den globale konfigurasjonsfilen. I tillegg til at botten ikke kan starte med et punktum (ASF med vilje ignorerer disse filene). Vi anbefaler også at du unngår å bruke lokaler, du kan bruke `_` som et ordskille hvis det trengs.

Etter at du bestemte deg for ditt navn, endre `Aktivert` skift, dette definerer om boten din skal startes med ASF automatisk etter oppstart (av programmet).

Nå kan du bestemme to ting:
- Du kan angi din innlogging i feltet `SteamLogin` og ditt passord i feltet `SteamPassword`
- Eller du kan la dem være tomme

Å gjøre det første vil tillate ASF å automatisk bruke brukeropplysninger under oppstart, så du vil ikke trenge å legge dem inn manuelt hver gang ASF trenger dem. Du kan imidlertid bestemme seg for å utelate dem, i så fall de ikke blir reddet, så ASF vil ikke kunne starte automatisk uten din hjelp, og du må legge dem på under kjøring.

ASF krever påloggingsinformasjon fordi den inkluderer en egen implementasjon av Steam-klient og trenger samme detaljer for å logge inn som den du bruker selv. Innloggingsopplysningene dine er ikke lagret hvor som helst, men på PC'en din i ASF `config` mappe, kun vår konfigurasjonsgenerator er klientbasert som betyr at koden kjøres lokalt i nettleseren din for å generere gyldige ASF-konfigurasjoner, uten detaljer om hvordan du forlater PCen din på første sted, så det er ikke nødvendig å bekymre deg for eventuell sensitiv datalekkasje. Men hvis du av hvilken som helst grunn ikke vil sette legitimasjon der, forstår vi det, og du kan legge dem manuelt senere i genererte filer, eller utelate dem helt og sette dem bare i ASF kommandoen ledetekst. Mer om sikkerhetssaken finnes i **[konfigurasjon](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** avsnitt.

Du kan også velge å la bare ett felt stå tomt, slik som `SteamPassword`, ASF vil da kunne bruke din innlogging automatisk, men vil fortsatt be om passord (tilsvarende Steam Client). Hvis du bruker Steam-foreldres til å låse opp kontoen, må du putte den inn i `SteamParentalCode` -feltet.

Etter beslutningen og valgfrie opplysninger, vil siden din nå se liknende ut som den du finner under:

![Bot tab 2](https://i.imgur.com/yf54Ouc.png)

Du kan nå trykke "download" knappen og vår konfigurasjonsgenerator vil generere ny `json` fil basert på ditt valgte navn. Lagre filen i `config` mappen som ligger i mappen der du har pakket ut vår zip-fil i forrige trinn.

Din `config` mappe vil nå se slik ut:

![Struktur 2](https://i.imgur.com/crWdjcp.png)

Gratulerer! Du har nettopp fullført en grunnleggende ASF-bot konfigurasjon. Vi utvider dette snart, for nå er dette alt du trenger.

---

### Kjører ASF

Du er nå klar til å starte programmet for første gang. Dobbeltklikk `ArchiSteamFarm` binært i ASF-mappen. Du kan også starte det fra konsollen.

Når du har gjort det, må du forutsette alle nødvendige avhengigheter i det første trinnet, ASF bør starte ordentlig, legge merke til din første bot (hvis du ikke glemmer å sette generert konfigurasjon i `config` -mappen, og prøver å logge på

![ASF](https://i.imgur.com/u5hrSFz.png)

Hvis du leverte `SteamLogin` og `SteamPassword` for ASF å bruke, Du vil bli spurt om din SteamGuard token (e-post, 2FA eller ingen, avhengig av Steam-innstillingene). Hvis du ikke hadde det, vil du også bli bedt om å oppgi Steam brukernavn og passord.

Nå ville det være god tid å gjennomgå vår **[fjernkommunikasjon](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Remote-communication)** -del hvis du er opptatt av ting ASF er programmert til å fungere, inkludert handlinger den vil ta inn navnet ditt, slik som å bli med i vår Steam-gruppe.

Etter at du har passert den første innloggingen, forutsetter at dine detaljer er riktige, vil du logge inn med suksess og ASF vil begynne å drive oppdrett ved hjelp av standardinnstillinger som du ikke endret som nå:

![ASF 2](https://i.imgur.com/Cb7DBl4.png)

Dette beviser at ASF nå lykkes med å gjøre jobben på kontoen din, slik at du nå kan minimere programmet og gjøre noe annet. Etter nok tid (avhengig av **[ytelse](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance)**), vil du se Steam bytting langsomt bli slettet. Selvfølgelig må du ha gyldige spill å drive med på, viser at "du kan få tak i X flere kortstokker når du spiller dette spillet" på din **[merkes side](https://steamcommunity.com/my/badges)** - hvis det ikke er noen spill å spille på så ASF vil si at det ikke er noe å gjøre, som nevnt i vår **[FAQ](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/FAQ#what-is-asf)**.

Dette avslutter vår meget grunnleggende brukerveiledning. Nå kan du bestemme om du vil konfigurere ASF ytterligere, eller la det gjøre jobben sin i standardinnstillingene. Vi vil dekke noen mer grunnleggende detaljer, og la deg være helt wiki for å oppdage.

---

### Utvidet konfigurasjon

#### Jordbruk flere kontoer engang

ASF støtter jordbruket mer enn én konto av gangen, noe som er dens primære funksjon. Du kan legge til flere kontoer i ASF ved å generere flere bot konfigurasjonsfiler, på akkurat samme måte som du har generert den første for noen minutter siden. Du trenger bare å sikre to ting:

- Unik bot navn, hvis du allerede har din første bot kalt "MainAccount", kan du ikke ha ett annet med samme navn.
- Gyldige innloggingsdetaljer, som `SteamLogin`, `SteamPassword` og `SteamParentalCode` (hvis du bruker Steam foreldreinnstillinger)

Med andre ord, bare hoppe til konfigurasjon igjen og gjør nøyaktig det samme, bare for din andre eller tredje konto. Husk å bruke unike navn for alle botene dine.

---

#### Endre innstillinger

Du endrer eksisterende innstillinger på nøyaktig samme måte - ved å generere en ny konfigurasjonsfil. Hvis du ikke lukker konfigurasjonsgeneratoren vår, klikk på "slå av og på avanserte innstillinger" og se hva som er der for deg å oppdage. For denne veiledningen vil vi endre `CustomGamePlayedWhileFarming` -innstilling, som lar deg angi egendefinert navn vises når ASF er deling, i stedet for å vise faktisk spill.

Så la oss gjøre det, hvis du kjører ASF for å starte å følge med, i standardinnstillingene vil du se at Steam-kontoen din er i spillet nå:

![Damp](https://i.imgur.com/1VCDrGC.png)

La oss forandre det da. Slå på/av avanserte innstillinger i config generator og finn `CustomGamePlayedWhileFarming`. Når du gjør det, legg din egen egendefinert tekst der du ønsker å vise, slik som "Idling kort":

![Bot tab 3](https://i.imgur.com/gHqdEqb.png)

Last ned den nye konfigurasjonsfilen på eksakt samme måte, og **overskriv** din gamle konfigurasjonsfil med den nye. Du kan også slette den gamle konfigurasjonsfilen og sette den nye i stedet.

Når du gjør det og starter ASF igjen, vil du merke at ASF nå viser egendefinert tekst tidligere plasser:

![Damp 2](https://i.imgur.com/vZg0G8P.png)

Dette bekrefter at du har redigert din konfigurasjon. På nøyaktig samme måte kan du endre globale ASF-egenskaper, ved å bytte fra bot tab til "ASF" tab, laste ned generert `ASF. sønn` konfigurasjonsfil og sette den i `config` mappen.

Redigering av ASF-konfigurasjonene kan gjøres mye enklere ved å bruke vår ASF-ui-frontend, som vil bli beskrevet nærmere nedenfor.

---

#### Bruk ASF-ui

ASF er en konsoll app som ikke tar med grafisk brukergrensesnitt. Imidlertid jobber vi aktivt med **[ASF-ui](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/IPC#asf-ui)** frontend til vårt IPC grensesnitt, som kan være en svært anstendig og brukervennlig måte å få tilgang til ulike ASF-funksjoner.

For å bruke ASF-ui må du ha `IPC` aktivert, som er standardalternativet. Når du starter ASF, skal du kunne bekrefte at det ordentlig startet IPC-grensesnittet automatisk:

![IPC](https://i.imgur.com/ZmkO8pk.png)

Du kan få tilgang til ASFs IPC-grensesnitt under **[denne](http://localhost:1242)** link, så lenge ASF kjører, fra samme maskin. Du kan bruke ASF-ui for ulike formål, for eksempel redigering av konfigurasjonsfiler på plass eller sending av **[kommandoer](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)**. Du er velkommen til å ta en titt rundt for å finne alle ASF-ui-funksjoner.

![ASF-ui](https://raw.githubusercontent.com/JustArchiNET/ASF-ui/main/.github/previews/bots.png)

---

### Summary

Du har nå satt opp ASF for å bruke Steam-kontoene, og du har allerede tilpasset den slik at du liker det. Hvis du fulgte hele veiledningen, så klarte du også å tilpasse ASF gjennom vårt ASF-ui-grensesnitt og finne ut at ASF faktisk har et GUI på en eller annen sort. Now is a good time to read our entire **[configuration](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** section in order to learn what all those different settings you've seen actually do, and what ASF has to offer. Hvis du har snublet på noe problem eller har du noen generiske spørsmål, les **[FAQ](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/FAQ)** i stedet for å dekke alle til eller minst en stor del av spørsmålene du kan ha. Vil du lære alt om ASF og hvordan det kan gjøre livet ditt enklere, gå over til resten av **[vår wiki](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Home)**. Hvis du finner ut at programmet vårt er nyttig for deg og du setter pris på den enorme mengden arbeid som ble lagt inn i det, du kan også tenke deg en **[donasjon](https://github.com/JustArchiNET/ArchiSteamFarm?tab=readme-ov-file#archisteamfarm)** for vår sak. Har du det gøy!

---

## Generisk oppsett

Dette oppsettet er for avanserte brukere som vil sette opp ASF i **[generisk](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility#generic)** variant. Mens det er mer problematisk i bruk enn **[OS-spesifikke varianter](#os-specific-setup)**, kommer de også med ekstra gevinster.

Du vil bruke `generisk` variant, hovedsakelig i disse situasjonene (men du kan selvfølgelig bruke den uanså:
- Når du bruker OS som vi ikke bygger OS-spesifikk pakke for (som 32-bit Windows)
- Når du allerede har .NET Runtime/SDK, eller ønsker å installere en
- Når du ønsker å minimere ASF-strukturstørrelsen og minnefotavtrykk ved å håndtere kjøretidskravene selv
- When you want to use a custom **[plugin](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Plugins)** which requires a `generic` setup of ASF to run properly (due to missing native dependencies)

Husk likevel at du er ansvarlig for en NET runtime i dette tilfellet. Det betyr at hvis din .NET SDK (runtime) er utilgjengelig, utdatert eller ødelagt, vil ASF ikke fungere. Dette er grunnen til at vi ikke anbefaler dette oppsettet for uforpliktende brukere, siden du nå må være sikker på at du har gjort det. ET SDK (runtime) samsvarer med ASF-krav og kan kjøre ASF, i motsetning til **** som sikrer at vi . ET runtime som er bundet med ASF kan gjøre det.

For `generic` package, you can follow entire OS-specific guide above, with two small changes. I tillegg til å installere .NET forutsetninger vil du også installere .NET SDK, og i stedet for å ha OS-spesifikk `ArchiSteamFarm(. xe)` kjørbar fil, du har nå bare en generisk `ArchiSteamFarm.dll` binær. Alt annet er nøyaktig det samme.

Med ekstra trinn:
- Installer **[.NET forutsetninger](#net-prerequisites)**.
- Installer **[.NET SDK](https://www.microsoft.com/net/download)** (eller minst ASP.NET Core og .NET runtimes) som passer for ditt OS. Du vil sannsynligvis bruke en installatør. Se **[kjøretidskrav](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility#runtime-requirements)** hvis du ikke er sikker på hvilken versjon du vil installere.
- Last ned **[siste ASF-utgave](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)** på `generisk` variant.
- Pakk ut arkivet til ny plassering.
- **[Konfigurer ASF](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)**.
- Start ASF ved å bruke en hjelper skript eller utføre `dotnet /path/to/ArchiSteamFarm.dll` manuelt fra ditt favorittskall.

Hjelper skript (for eksempel `ArchiSteamFarm.cmd` for Windows og `ArchiSteamFarm. h` for Linux/macOS) ligger ved siden av `ArchiSteamFarm. ll` binær – de er kun inkludert i `generiske` -varianter. Du kan bruke dem hvis du ikke ønsker å kjøre `dotnet` kommando manuelt. Ofte vil ikke hjelperskripter fungere hvis du ikke installerte . ET SDK og du har ikke `dotnet` kjørbar i `PATH`. Hjelper skript er helt valgfritt å bruke, du kan alltid `dotnet /path/to/ArchiSteamFarm.dll` manuelt.