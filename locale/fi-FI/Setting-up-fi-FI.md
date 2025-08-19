# Aloittaminen

Jos olet täällä ensimmäistä kertaa, Tervetuloa! Olemme iloisia nähdessämme taas uuden matkailijan joka on kiinnostunut projektistamme, mutta muista että suurella voimalla on suuri vastuu. ASF voi tehdä monia Steamiin liittyviä asioita, mutta vain jos sinä **jaksat opetella käyttämään niitä.**. Joudut oppimaan paljon, käytä wikiä hyväksesi, siellä kerrotaan kuinka kaikki toimii yksityiskohtaisesti.

Jos olet vielä täällä, se tarkoittaa että olet (toivottavasti) lukenut yllä olevan tekstin, hienoa. Paitsi jos skippasit sen, sitten sinulle tulee olemaan **[pahoja asioita](https://www.youtube.com/watch?v=WJgt6m6njVw)** edessäsi... ASF on joka tapauksessa konsolisovellus, mikä tarkoittaa, että itse ohjelmalla ei ole ystävällistä graafista käyttöliittymää, johon olet yleisesti tottunut ainakin laatikossa. ASF on tarkoitettu palvelimille, jotta se toimisi palveluna (daemon) eikä työpöytä sovelluksena.

Tämä ei silti tarkoita ettei sitä voisi käyttää kotikoneellasi tai että se olisi monimutkaisempaa. ASF on itsenäinen ohjelma ja se ei tarvitse asennusta toimiakseen, mutta tarvitsee configurointia jotta se toimisi. Konfiguraatio kertoo ASF:lle mitä se tekee kun se käynnistetään. Jos käynnistät sen ilman konfiguraatiota, ei ASF tietekään aio tehdä mitään.

---

## Käyttöjärjestelmättäinen käyttöönotto

Yleisesti ottaen tässä on, mitä teemme seuraavien minuuttien aikana:
- Asenna **[.NET Edellytykset](#net-prerequisites)**.
- Lataa **[viimeisin ASF julkaisu](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)** käyttämäsi käyttöjärjestelmän mukaisesti.
- Pura arkisto uuteen sijaintiin.
- **[Konfiguroi ASF](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)**.
- Käynnistä ASF ja näe taikoja.

Kuulostaa helpolta, eikö? Aloitetaampa sitten.

---

### .NET edellytykset

Ensimmäiseksi pitää varmistaa voiko käyttöjärjestelmälläsi edes käynnistää ASF kunnolla. ASF on kirjoitettu C#, perustuu .NET alustan ja voi vaatia natiiveja kirjastoja, jotka eivät ole vielä saatavilla alustallasi. Riippuen siitä, käytät Windows, Linux tai macOS, sinulla on erilaisia vaatimuksia, vaikka kaikki ne on lueteltu **[. ET Edellytykset](https://docs.microsoft.com/dotnet/core/install)** dokumentti, jota sinun pitäisi seurata. Tämä on meidän vertailumateriaali, jota pitäisi käyttää, mutta yksinkertaisuuden vuoksi olemme myös tarkentaneet kaikki tarvittavat paketit, joten sinun ei tarvitse lukea koko dokumenttia.

On täysin normaalia, että järjestelmässäsi on jo olemassa joitakin (tai jopa kaikkia) riippuvuuksia, koska käytät kolmannen osapuolen ohjelmistoja, joita käytät. Kuitenkin, sinun kannattaa varmistaa että sinulla on varmasti kaikki käynnistämiseen tarvittavat ohjelmat käyttöjärjestelmässäsi - ilman niitä ASF ei käynnisty ollenkaan.

Muista, että sinun ei tarvitse tehdä mitään muuta OS-erityisiä rakennuksia, erityisesti asentaminen. ET SDK tai jopa ajoaika, koska OS-erityinen paketti sisältää kaikki tämä jo. Tarvitset vain .NET Edellytykset (riippuvuudet) ajaa .NET ajoaika sisältyy ASF.

#### **[Windows](https://docs.microsoft.com/dotnet/core/install/windows)**:
- **[Microsoft Visual C++ Redistributable Update](https://docs.microsoft.com/cpp/windows/latest-supported-vc-redist?view=msvc-170#visual-studio-2015-2017-2019-and-2022)** (**[x64](https://aka.ms/vs/17/release/vc_redist.x64.exe)** 64-bitille, **[x86](https://aka.ms/vs/17/release/vc_redist.x86.exe)** 32-bittiselle tai **[arm64](https://aka.ms/vs/17/release/vc_redist.arm64.exe)** 64-bit ARM)
- On erittäin suositeltavaa varmistaa, että kaikki Windows-päivitykset on jo asennettu. Jos niitä ei ole käytössä, sitten ainakin tarvitset **[KB2533623](https://support.microsoft.com/en-us/help/2533623/microsoft-security-advisory-insecure-library-loading-could-allow-remot)** ja **[KB2999226](https://support.microsoft.com/en-us/help/2999226/update-for-universal-c-runtime-in-windows)**, mutta lisää päivityksiä saattaa olla tarpeen. Sinun ei tarvitse asentaa niitä, jos Windows on ajan tasalla.

#### **[Linux](https://docs.microsoft.com/dotnet/core/install/linux)**:
Paketin nimet riippuvat käyttämästäsi Linux-jakelusta, olemme lisänneet kaikkein yleisimmät jakelut. Voit hankkia ne kaikki omaperäisen pakettihallinnan kautta käyttöjärjestelmässäsi (kuten `apt` Debianille tai `yum` CentOS:lle).

- `ca-sertifikaatit` (vakio luotettu SSL-sertifikaatti HTTPS-yhteyksien luomiseksi)
- `libc6` (`libc`)
- `libgcc-s1` (`libgcc1`, `libgcc`)
- `libicu` (`icu-libs`, uusin versio jakelustasi, esimerkiksi `libicu72`)
- `libgssapi-krb5-2` (`libkrb5-3`, `krb5-libs`)
- `libssl3` (`libssl`, `openssl-libs`, uusin versio jakelustasi, vähintään `1.1.X`)
- `libstdc++6` (`libstdc++`, versiossa `5.0` tai uudempi)
- `zlib1g` (`zlib`)

Ainakin suurimman osan näistä pitäisi olla jo syntyperäisesti saatavilla järjestelmässäsi. Debian-vakaan pieni asennus vaatii vain `libicu72`.

#### **[macOS](https://docs.microsoft.com/dotnet/core/install/macos)**:
- Ei mitään tähän mennessä, mutta viimeisin versio macOS-laitteesta pitäisi olla asennettu ainakin 12.0+

---

### Lataaminen

Koska meillä on jo kaikki tarvittavat riippuvuudet, seuraava vaihe on ladata **[viimeisin ASF julkaisu](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)**. ASF on saatavilla monissa versioissa, mutta olet kiinnostunut paketista, joka vastaa käyttöjärjestelmää ja arkkitehtuuria. Esimerkiksi, jos käytät `64`-bit `Win`dows, niin haluat `ASF-win-x64` paketin. Jos haluat lisätietoja saatavilla olevista vaihtoehdoista, käy **[yhteensopivuus](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility)** -osiossa. ASF pystyy myös toimimaan käyttöjärjestelmissä että emme rakenna OS-spesifistä pakettia, kuten **32-bittinen Windows**, siirry **[geneerisen asennuksen](#generic-setup)** päälle.

![Laitteet](https://i.imgur.com/Ym2xPE5.png)

Latauksen jälkeen aloita zip-tiedoston purkamisesta omaan kansioon. Jos tarvitset erityistä työkalua, **[7-zip](https://www.7-zip.org)** tekee sen, mutta kaikki tavalliset apuohjelmat, kuten `unzip` Linuxista/macOS:sta, tulisi toimia ongelmitta.

Ole suositeltavaa purkaa ASF **omaan hakemistoonsa** eikä mihinkään olemassa olevaan hakemistoon, jota jo käytät johonkin muuhun - ASF:n automaattiset päivitykset -ominaisuus poistaa kaikki vanhat ja liittymättömät tiedostot päivityksen yhteydessä, mikä voi johtaa siihen, että menetät mitään liittymätöntä asetat ASF hakemistoon. Jos sinulla on ylimääräisiä skriptejä tai tiedostoja, joita haluat käyttää ASF:llä, laita ne yhteen kansioon.

Esimerkki rakenne näyttäisi tältä:

```text
C:\ASF (johon laitat omat asiat)
    - ASF pikakuvake (valinnainen)
    - asetuspikakuvake. nk (vapaaehtoinen)
    - Commands.txt (valinnainen)
    ¶ MyExtraScript.bat (valinnainen)
    ¶ (... (kaikki muut valinnaiset tiedostot, valinnainen)
    ¶ - Ydin (omistettu vain ASF:lle, jossa poimia arkisto)
         ¶ ArchiSteamFarm (. xe)
         - config
         - logit
         - plugins
         - (...)
```

---

### Konfigurointi

Olemme nyt valmiita tekemään viimeisen vaiheen, konfiguraatio. Peukalon yleinen sääntö on, että **jos et tiedä tai ymmärrä joitakin asetuksia, sinun pitäisi jättää se sen oletusarvo muuttamatta mitään**. ASF tarjoaa lukemattomia tapoja konfiguroida, muokata ja nipistää lähes kaikki ominaisuudet, mutta sinun pitäisi välttää sitä alussa, mieluummin on toimiva esimerkki ensin, ja vasta sitten alkaa kaivaa lisävaihtoehtoja, **[konfiguraation](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** avulla wikissä joka selittää **kaiken** , joka liittyy konfiguraatioon.

ASF konfiguraatio voidaan tehdä vähintään kolmella tavalla - web-asetusgeneraattorin, ASF-uin tai manuaalisesti. Tämä selitetään syvyydessä **[kokoonpanossa](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** , joten viittaa, että jos haluat tarkempia tietoja. Käytämme web config generaattori lähtökohta.

Siirry meidän **[web config generator](https://justarchinet.github.io/ASF-WebConfigGenerator)** sivu suosikki selain, sinun täytyy ottaa javascript käyttöön, jos poistat sen manuaalisesti käytöstä. Suosittelemme Chromea tai Firefoxia, mutta sen pitäisi toimia kaikilla suosituimmilla selaimilla.

Sivuston avaamisen jälkeen vaihda "Bot"-välilehteen. Sinun pitäisi nyt nähdä samanlainen sivu kuin alla:

![Bot tab](https://i.imgur.com/aF3k8Rg.png)

Jos sattumalta versio ASF että olet juuri ladattu on vanhempi kuin mitä config generaattori on asetettu oletusarvoisesti, yksinkertaisesti valita ASF versio pudotusvalikosta. Tämä voi tapahtua, koska config generaattori voidaan tuottaa confis uudempia (pre-release) ASF versioita, joita ei merkitty vielä vakaaksi. Olet ladannut viimeisimmän vakaan ASF:n julkaisun, joka on vahvistettu toimiakseen luotettavasti.

Aloita laittamasta nimeä botillesi kenttään, joka on merkitty punaiseksi. Tämä voi olla mikä tahansa nimi, jota haluat käyttää, kuten lempinimesi, tilin nimi, numero tai mikä tahansa muu. On vain yksi sana jota et voi käyttää, `ASF`, koska tämä avainsana on varattu maailmanlaajuiselle asetustiedostolle. Lisäksi botti nimi ei voi alkaa pisteellä (ASF tahallisesti ohittaa noita tiedostoja). Suosittelemme myös, että vältät käyttämästä välilyöntejä, voit tarvittaessa käyttää `_` sananerotina.

Kun olet päättänyt nimestäsi, vaihda `Käytössä` -kytkin on päällä, tämä määrittelee, onko botti pitäisi käynnistää ASF automaattisesti käynnistämisen jälkeen (ohjelman).

Nyt voit päättää kahdesta asiasta:
- Voit laittaa kirjautumisesi `SteamLogin` -kenttään ja salasanasi `SteamPassword` -kenttään
- Tai voit jättää ne tyhjäksi

Ensimmäisen asian tekeminen sallii ASF:n käyttää tilitietojasi automaattisesti käynnistyksen aikana, joten sinun ei tarvitse syöttää niitä manuaalisesti joka kerta kun ASF tarvitsee niitä. Voit kuitenkin päättää jättää heidät, missä tapauksessa heitä ei pelasteta, joten ASF ei pysty automaattisesti käynnistymään ilman apuasi ja sinun täytyy syöttää ne suoritettavan ajan kuluessa.

ASF vaatii kirjautumistietojasi, koska se sisältää Steam-asiakkaan oman toteutuksen ja tarvitsee samat tiedot kirjautuakseen sisään kuin se, jota käytät itse. Kirjautumistunnuksiasi ei tallenneta minne tahansa vaan tietokoneellesi ASF `-asetukset` -hakemistossa, web config generaattori on asiakaspohjainen mikä tarkoittaa, että koodi suoritetaan paikallisesti selaimessasi luoda kelvolliset ASF configs, ilman tietoja olet syöttää koskaan jättää tietokoneen ensin, joten ei tarvitse huolehtia mahdollisista arkaluonteisia tietoja vuotaa. Jos kuitenkin jostain syystä et halua laittaa valtakirjoja sinne, ymmärrämme sen, ja voit laittaa ne manuaalisesti myöhemmin luotuihin tiedostoihin, tai jättää ne kokonaan ja laittaa ne vain ASF komentokehotteeseen. Lisätietoja tietoturva-asioista löytyy **[-kokoonpanosta](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** -osiosta.

Voit myös päättää jättää vain yhden kentän tyhjäksi, kuten `SteamPassword`, ASF voi sitten käyttää kirjautumista automaattisesti, mutta silti pyytää salasanaa (samanlainen kuin Steam-asiakas). Jos käytät Steam vanhempaa avataksesi tilin, sinun täytyy laittaa se `SteamParentalCode` -kenttään.

Kun päätös ja valinnainen yksityiskohtia, Web-sivu näyttää nyt samanlainen kuin alla:

![Bot tab 2](https://i.imgur.com/yf54Ouc.png)

Voit nyt lyödä "download"-painiketta ja meidän web config generaattori luo uuden `json` tiedosto perustuu valitsemallasi nimellä. Tallenna tiedosto `config` -hakemistoon, joka sijaitsee kansiossa, josta olet poistanut zip-tiedoston edellisestä vaiheesta.

`config` -kansiosi näyttää nyt tältä:

![Rakenne 2](https://i.imgur.com/crWdjcp.png)

Onnittelut! Olet juuri suorittanut ASF bot kokoonpanon. Laajennamme tätä pian, sillä nyt tämä on kaikki mitä tarvitset.

---

### ASF:n käynnistys

Olet nyt valmis käynnistämään ohjelman ensimmäistä kertaa. Yksinkertaisesti kaksoiskaksoiskappale `ArchiSteamFarm` binary ASF-hakemistossa. Voit myös aloittaa sen konsolista.

Kun näin on, olettaen, että asensit kaikki tarvittavat riippuvuudet ensimmäisessä vaiheessa, ASF pitäisi käynnistää kunnolla, huomaa ensimmäisen botin (jos et unohtanut laittaa generoitua config `config` hakemistoon), ja yritä kirjautua sisään:

![ASF](https://i.imgur.com/u5hrSFz.png)

Jos toimitit `SteamLogin` ja `SteamPassword` ASF:n käyttöön, Sinulta kysytään vain SteamGuard token (sähköposti, 2FA tai ei mitään, riippuen Steam-asetuksistasi). Jos et tehnyt, sinulta kysytään myös Steam-kirjautumisesi ja salasanasi.

Nyt olisi hyvä aika tarkistaa meidän **[etäviestintä](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Remote-communication)** osio jos olet huolissasi tavaraa ASF on ohjelmoitu tekemään, mukaan lukien toimet, jotka se tekee nimessäsi, kuten liittyminen Steam-ryhmään.

Kun olet läpäissyt alkuperäisen kirjautumisportin, jos tietosi ovat oikeita, kirjaudut sisään onnistuneesti, ja ASF aloittaa maanviljelyn käyttämällä oletusasetuksia, joita et nyt muuttanut:

![ASF 2](https://i.imgur.com/Cb7DBl4.png)

Tämä osoittaa, että ASF on nyt menestyksekkäästi tekemässä työtään tililläsi, joten voit nyt minimoida ohjelman ja tehdä jotain muuta. Riittävän ajan jälkeen (riippuen **[suorituskyky](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance)**), näet Steam-kaupankäynnin kortteja hitaasti pudotetaan. Of course, for that to happen you must have valid games to farm, showing as "you can get X more card drops from playing this game" on your **[badges page](https://steamcommunity.com/my/badges)** - if there are no games to farm, then ASF will state that there is nothing to do, as stated in our **[FAQ](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/FAQ#what-is-asf)**.

Tähän päättyy hyvin perustavanlaatuinen perustavanlaatuinen oppaamme. Voit nyt päättää, haluatko määrittää ASF:n edelleen, tai antaa sen tehdä tehtävänsä oletusasetuksissa. Me peitämme vielä muutamia perustietoja, jätämme sitten koko wikin löytääksemme.

---

### Laajennettu konfiguraatio

#### Maatalous useita tilejä kerralla

ASF tukee useamman kuin yhden tilin viljelyä aikana, joka on sen ensisijainen tehtävä. Voit lisätä lisää tilejä ASF:ään luomalla lisää bottiasetustiedostoja, täsmälleen samalla tavalla kuin olet luonut ensimmäisen vain muutama minuutti sitten. Sinun täytyy varmistaa vain kaksi asiaa:

- Ainutlaatuinen botti nimi, jos sinulla on jo ensimmäinen botti nimeltä "MainAccount", sinulla ei voi olla toista samaa nimeä.
- Voimassa olevat kirjautumistiedot, kuten `SteamLogin`, `SteamPassword` ja `SteamParentalCode` (jos käytät Steam vanhempien asetuksia)

Toisin sanoen, yksinkertaisesti hypätä konfigurointi uudelleen ja tehdä täsmälleen sama, vain toinen tai kolmas tili. Muista käyttää yksilöllisiä nimiä kaikille botteille.

---

#### Asetusten muutto

Muutat olemassa olevia asetuksia täsmälleen samalla tavalla - luomalla uuden asetustiedoston. Jos et sulje Web-config generaattori vielä, napsauta "Ota lisäasetukset" ja katso mitä on siellä voit löytää. Tätä oppituntia varten vaihdamme `CustomGamePlayedWhileFarming` asetuksen, jonka avulla voit asettaa mukautetun nimen näkyviin, kun ASF on viljelemässä, sen sijaan, että näyttäisi todellista peliä.

Joten tehkäät, jos käytät ASF ja aloittaa maanviljelyn, oletusasetuksissa näet, että Steam-tilisi on nyt pelissä:

![Steam](https://i.imgur.com/1VCDrGC.png)

Muutetaan se silloin. Valitse lisäasetukset web-asetusgeneraattorista ja löydä `CustomGamePlayedWhileFarming`. Kun teet sen, laittaa oman mukautetun tekstin sinne, että haluat näyttää, kuten "Idling kortit":

![Bot tab 3](https://i.imgur.com/gHqdEqb.png)

Lataa nyt uusi asetustiedosto täsmälleen samalla tavalla, ja sitten **korvaa** vanhan asetustiedoston uudella tiedostolla. Voit myös poistaa vanhan asetustiedoston ja laittaa uuden sen tilalle tietenkin.

Kun teet sen ja käynnistät ASF uudelleen, huomaat, että ASF näyttää nyt mukautetun tekstin edellisessä paikassa:

![Steam 2](https://i.imgur.com/vZg0G8P.png)

Tämä vahvistaa, että olet onnistuneesti muokannut config. täsmälleen samalla tavalla voit muuttaa globaaleja ASF ominaisuuksia, vaihtamalla bottivälilehdestä "ASF"-välilehteen, lataamalla luodun `ASF. poika` config-tiedosto ja laita se `config-` hakemistoon.

ASF asetusten muokkaaminen voidaan tehdä paljon helpommaksi käyttämällä ASF-ui frontend, joka selitetään tarkemmin alla.

---

#### ASF-uin käyttäminen

ASF on konsolisovellus eikä sisällä graafista käyttöliittymää. Työskentelemme kuitenkin aktiivisesti **[ASF-ui](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/IPC#asf-ui)** -frontenssissä meidän IPC-käyttöliittymällemme, joka voi olla erittäin kunnollinen ja käyttäjäystävällinen tapa käyttää erilaisia ASF ominaisuuksia.

Jotta voit käyttää ASF-uia, sinulla on oltava `IPC` käytössä, joka on oletusasetus. Kun käynnistät ASF, sinun pitäisi pystyä vahvistamaan, että se kunnolla aloitti IPC-käyttöliittymän automaattisesti:

![IPC](https://i.imgur.com/ZmkO8pk.png)

Voit käyttää ASF:n IPC-rajapintaa **[tämän](http://localhost:1242)** -linkin alla, kunhan ASF on käynnissä, samasta koneesta. Voit käyttää ASF-uia erilaisiin tarkoituksiin, esim. paikan päällä olevien asetustiedostojen muokkaamiseen tai **[komentojen](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)** lähettämiseen. Voit vapaasti katsoa ympärillesi, jotta voit selvittää kaikki ASF-ui toiminnot.

![ASF-ui](https://raw.githubusercontent.com/JustArchiNET/ASF-ui/main/.github/previews/bots.png)

---

### Yhteenveto

Olet onnistuneesti perustanut ASF:n käyttämään Steam-tilejäsi ja olet jo muokannut sen mielellesi hieman. Jos olet seurannut koko oppaamme, sitten onnistuit myös nipistämään ASF kautta ASF-ui käyttöliittymä ja huomasi, että ASF todella on GUI jonkinlaista. Nyt on hyvä aika lukea meidän koko **[konfiguraatio](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** -osio, jotta voimme oppia, mitä kaikki nämä eri asetukset olet nähnyt todella tehdä, ja mitä ASF on tarjota. Jos olet kompastunut johonkin ongelmaan tai sinulla on yleisluonteinen kysymys, lue **[FAQ](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/FAQ)** sen sijaan jonka pitäisi kattaa kaikki, tai ainakin valtaosa kysymyksistä, joita sinulla saattaa olla. Jos haluat oppia kaiken ASF ja miten se voi tehdä elämästäsi helpompaa, pää yli muiden **[meidän wiki](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Home)**. Jos sait selville, että meidän ohjelma on hyödyllinen sinulle ja arvostat valtava määrä työtä, joka oli tehty siihen, voit myös harkita **[lahjoitus](https://github.com/JustArchiNET/ArchiSteamFarm?tab=readme-ov-file#archisteamfarm)** meidän syytä. Pidä joka tapauksessa hauskaa!

---

## Yleiset asetukset

Tämä asetus on tarkoitettu edistyneille käyttäjille, jotka haluavat asettaa ASF:n toimimaan **[geneerisessä](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility#generic)** -versiossa. Vaikka käyttö on ongelmallisempaa kuin **[OS-spesifiset variantit](#os-specific-setup)**, niillä on myös lisäetuja.

Haluat käyttää `geneeristä` varianttia pääasiassa näissä tilanteissa (mutta tietenkin voit käyttää sitä riippumatta):
- Kun käytät käyttöjärjestelmää, emme rakenna OS-spesifistä pakettia (kuten 32-bittinen Windows)
- Kun sinulla on jo .NET Runtime/SDK, tai haluat asentaa ja käyttää yhtä
- Kun haluat minimoida ASF rakennekoon ja muistin jalanjäljen käsittelemällä itse ajoaikaa koskevia vaatimuksia
- Kun haluat käyttää mukautettua **[liitännäistä](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Plugins)** joka vaatii `yleisen` ASF:n asetuksia, jotta se toimisi oikein (koska natiivi riippuvuudet puuttuvat)

Pidä kuitenkin mielessä, että olet vastuussa .NET ajoajasta tässä tapauksessa. Tämä tarkoittaa, että jos .NET SDK (runtime) ei ole käytettävissä, vanhentunut tai rikki, ASF ei toimi. Siksi emme suosittele tätä asetusta satunnaisille käyttäjille, koska sinun täytyy nyt varmistaa, että . ET SDK (runtime) vastaa ASF vaatimuksia ja voi ajaa ASF, vastakohtana **us** varmistaa, että . ET ajoaika niputetaan ASF voi tehdä niin.

`geneeriselle` -paketille voit seurata koko OS-spesifistä opasta kaksi pientä muutosta. Sen lisäksi, että asennat .NET Edellytykset, haluat myös asentaa .NET SDK, ja sen sijaan, että OS-specific `ArchiSteamFarm (. xe)` suoritettava tiedosto, sinulla on nyt geneerinen `ArchiSteamFarm.dll` binary vain. Kaikki muu on täsmälleen samaa.

Ylimääräiset vaiheet:
- Asenna **[.NET Edellytykset](#net-prerequisites)**.
- Asenna **[.NET SDK](https://www.microsoft.com/net/download)** (tai vähintään ASP.NET Core ja .NET suoritukset) käyttöjärjestelmäsi sopivaksi. Todennäköisesti haluat käyttää asentajaa. Katso **[ajoaika vaatimukset](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility#runtime-requirements)** jos et ole varma minkä version asentaa.
- Lataa **[viimeisin ASF julkaisu](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)** `geneerinen` versio.
- Pura arkisto uuteen sijaintiin.
- **[Konfiguroi ASF](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)**.
- Käynnistä ASF joko käyttämällä apukomentosarjaa tai suorittamalla `dotnet /path/to/ArchiSteamFarm.dll` manuaalisesti suosikkikuoresta.

Helper skriptit (kuten `ArchiSteamFarm.cmd` Windowsille ja `ArchiSteamFarm. h` Linuxille/macOS:lle) sijaitsevat `ArchiSteamFarmin vieressä. ll` binary - ne sisältyvät vain `geneerinen` variantti. Voit käyttää niitä, jos et halua suorittaa `dotnet` -komentoa manuaalisesti. Ilmeisesti auttaja skriptit eivät toimi, jos et asenna. ET SDK ja sinulla ei ole `dotnet` suoritettavaa `PATH`. Helper skriptit ovat täysin valinnaisia käyttää, voit aina `dotnet /path/to/ArchiSteamFarm.dll` manuaalisesti.