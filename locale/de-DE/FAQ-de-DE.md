# FAQ

Unser FAQ umfasst Standardfragen und Antworten, die Sie vielleicht haben. Für weniger häufig gestellte Fragen besuchen Sie bitte stattdessen unser **[erweitertes FAQ](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Extended-FAQ-de-DE)**.

# Inhaltsverzeichnis

* [Allgemein](#allgemein)
* [Vergleich mit ähnlichen Programmen](#vergleich-mit-%C3%A4hnlichen-programmen)
* [Sicherheit / Datenschutz / VAC / Sperren / Nutzungsbedingungen](#sicherheit--datenschutz--vac--sperren--nutzungsbedingungen)
* [Sonstiges](#sonstiges)
* [Probleme](#probleme)

---

## Allgemein

### Was ist ASF?
### Warum behauptet das Programm, dass es auf meinem Konto nichts zum Sammeln gibt?
### Warum erkennt ASF nicht alle meine Spiele?
### Warum ist mein Konto begrenzt?

Bevor Sie versuchen herauszufinden, was ASF ist, sollten Sie sicherstellen, dass Sie verstehen, was Steam Sammelkarten sind und wie man sie erhält, was in der offiziellen FAQ **[hier](https://steamcommunity.com/tradingcards/faq)** gut erläutert ist.

Kurz gesagt, Steam-Sammelkarten sind sammelbare Gegenstände, welche Sie erhalten können, wenn Sie ein bestimmtes Spiel besitzen, und können für die Herstellung von Abzeichen, den Verkauf auf dem Steam-Markt oder für jeden anderen Zweck Ihrer Wahl verwendet werden.

Hier werden noch einmal die Kernpunkte genannt, weil Leute im Allgemeinen nicht mit ihnen einverstanden sind und bevorzugt so tun, als würden diese nicht existieren:

- **Sie müssen das Spiel auf dem Steam-Account besitzen, um für die dazugehörigen Kartenfunde berechtigt zu sein. Familienbeteiligung ist nicht Eigentum und zählt nicht.**
- **Dein Spiel kann nicht als [ privat ](https://help.steampowered.com/faqs/view/1150-C06F-4D62-4966) eingestellt sein, ASF überspringt automatisch solche Spiele während des Sammelns.**
- **Sie können nicht unendlich lange sammeln; jedes Spiel hat eine feste Anzahl an Kartenfunde. Sobald Sie alle Karten gesammelt haben (ungefähr die Hälfte eines vollständigen Satzes), ist das Spiel kein Sammelkandidat mehr. Es ist unwichtig, ob Sie die Karten verkauft, gehandelt, Abzeichen hergestellt oder lediglich vergessen haben, was damit geschehen ist; sobald die maximale Anzahl erreicht wurde, wird für dieses Spiel nicht weiter gesammelt.**
- **Sie können keine Karten von F2P-Spielen erhalten, ohne dabei Geld auszugeben. Dies beinhaltet dauerhafte F2P Spiele (z. B. Team Fortress 2 oder Dota 2). Der Besitz von F2P-Spielen allein garantiert Ihnen keinen Kartenfund.**
- **Du kannst keine Karten auf [limitierten Konten](https://help.steampowered.com/faqs/view/71D3-35C2-AD96-AA3A)ablegen, unabhängig von den eigenen Spielen und deren Aktivierungsmethode.**
- **Bezahlte Spiele, die Sie während einer Promotion kostenlos erhalten haben, können nicht für Kartenfunde eingetauscht werden, unabhängig davon, was auf der Shop-Seite angezeigt wird.**

Steam-Sammelkarten sind folglich eine Belohnung dafür, dass Sie gekaufte Spiele spielen oder Geld in F2P-Spiele investieren. Sobald Sie ein Spiel lange genug spielen, werden alle Karten für dieses Spiel irgendwann im Inventar freigeschaltet. Damit können Sie beispielsweise ein Abzeichen vervollständigen (nach dem Erhalt der restlichen erforderlichen Karten) oder handeln.

Nun, da wir die Grundlagen von Steam erklärt haben, können wir ASF aufklären. Das Programm selbst ist sehr komplex und dementsprechend relativ schwer zu verstehen. Anstatt hier alle technischen Details anzugeben, geben wir weiter unten lieber einen Überblick mit einfachen Erklärungen.

ASF meldet sich über unseren integrierten Mini-Steam-Client mit den von Ihnen angegebenen Anmeldeinformationen beim Steam-Konto an. Nach dem erfolgreichen Login durchsucht es Ihre **[Abzeichen](https://steamcommunity.com/my/badges)**, um herauszufinden welche Spiele noch gesammelt werden können (`X` Kartenfunde verbleibend). Nachdem alle Seiten analysiert und eine endgültige Liste der verfügbaren Spiele erstellt wurde, wählt ASF den effizientesten Sammel-Algorithmus aus und startet den Prozess. Der Prozess hängt von dem gewählten **[Karten-Sammel-Algorithmus](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance-de-DE#Leistung)** ab, aber normalerweise besteht er aus dem Spielen des geeigneten Spiels und der periodischen (plus bei jedem Kartenfund) Überprüfung, ob das Spiel bereits vollständig gesammelt wurde – wenn ja, kann ASF mit dem nächsten Spiel fortfahren, mit dem gleichen Verfahren, bis alle Spiele vollständig gesammelt wurden.

Beachten Sie, dass die obige Erklärung vereinfacht ist und kein Dutzend zusätzlicher Features und Funktionen beschreibt, die ASF bietet. Mehr Informationen und Details erhalten Sie in **[unserem Wiki](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Home-de-DE)**. Ich habe versucht es einfach zu halten, damit es für alle verständlich ist, ohne technische Details einzubringen – fortgeschrittene Benutzer werden ermutigt, tiefer zu graben.

Als Programm bietet ASF einige Vorteile. Erstens, ASF muss keine Spieldateien herunterladen; es kann sofort Ihre Spiele sammeln. Zweitens ist es völlig unabhängig von Ihrem normalen Steam-Client. Sie müssen Steam-Client nicht ausführen, geschweige denn installiert haben. Drittens ist es eine automatisierte Lösung – das bedeutet, dass ASF automatisch alles hinter dem Rücken macht, ohne das Sie sagen müssen, was zu tun ist – das spart Ihnen Zeit und Mühe. Letztlich muss es das Steam-Netzwerk nicht durch Prozessemulation (die z. B. Idle Master verwendet) austricksen, da es direkt mit ihm kommunizieren kann. Es ist auch superschnell und platzsparend; eine erstaunliche Lösung für alle, die Karten ohne großen Aufwand bekommen möchten – es ist besonders nützlich, wenn man es im Hintergrund laufen lässt, während man etwas anderes macht oder sogar im Offline-Modus spielt.

All das oben Gesagte ist ganz nett, aber ASF hat auch einige technische Einschränkungen, die von Steam erzwungen werden. Es können weder Karten über das Kartenlimit hinaus gesammelt werden; geschweige denn für Spiele, die Sie nicht besitzen. Das Sammeln ist auch eingeschränkt, während Sie selbst ein Spiel spielen. All das sollte „logisch“ sein, wenn man bedenkt wie ASF funktioniert. Aber man sollte beachten, dass ASF keine Superkräfte hat und nichts tun wird, was physisch unmöglich ist. Denken Sie auch daran, dass dies im Grunde genommen dasselbe ist, als ob Sie jemandem gesagt hätten, dass er sich von einem anderen PC aus in Ihr Konto einloggen und diese Spiele für Sie sammeln soll.

Zusammenfassend lässt sich sagen: ASF ist ein Programm, das Ihnen hilft, die Karten, für die Sie berechtigt sind, ohne großen Aufwand sammeln zu lassen. Es bietet auch einige andere Funktionen, aber wir bleiben vorerst bei dieser.

---

### Muss ich meine Zugangsdaten angeben?

**Ja**. ASF benötigt die Konto-Anmeldeinformationen auf die gleiche Weise wie der offizielle Steam-Client, da er die gleiche Methode für die Steam-Netzwerkinteraktion verwendet. Dies bedeutet jedoch nicht, dass Sie Ihre Zugangsdaten in die ASF-Einstellungen eintragen müssen, du kannst ASF mit leeren `SteamLogin` und/oder `SteamPassword`verwenden, und geben Sie diese Daten bei jedem ASF-Lauf ein, falls erforderlich (ebenso wie mehrere andere Anmeldedaten siehe Konfiguration). Auf diese Weise werden die Daten nirgendwo gespeichert, aber natürlich kann ASF ohne Ihre Hilfe nicht automatisch starten. ASF bietet auch viele andere Möglichkeiten die **[Sicherheit](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Security-de-DE#Sicherheit)** zu erhöhen. Wenn Sie ein fortgeschrittener Benutzer sind, sollten Sie diesen Teil des Wikis lesen. Falls dem jedoch nicht so ist, und Sie die Konto-Anmeldeinformationen nicht in die ASF-Konfigurationen einfügen möchten, dann belassen Sie es einfach dabei und geben Sie diese stattdessen erst bei Bedarf ein, z. B. wenn ASF danach fragt.

Bedenken Sie, dass ASF für den persönlichen Gebrauch bestimmt ist und die Zugangsdaten werden Ihren Computer niemals verlassen werden. Sie teilen diese auch mit niemandem. Dies erfüllt die **[Steam-Nutzungsbedingungen (AGB)](https://store.steampowered.com/subscriber_agreement/german)** – eine sehr wichtige Sache, die viele Leute vergessen. Sie schicken Ihre Daten nicht an unsere Server oder einen Dritten, sondern nur direkt an Steam-Server, die von Valve betrieben werden. Wir kennen Ihre Zugangsdaten nicht und können sie auch nicht für Sie wiederherstellen, unabhängig davon, ob Sie diese in Ihren Konfigurationen eingefügt haben oder nicht.

---

### Wie lange muss ich warten bis ich Karten erhalte?

**So lange wie es eben dauert** – ernsthaft. Jedes Spiel hat unterschiedliche Sammel-Anforderungen, die vom Entwickler/Herausgeber festgelegt werden, und es liegt ganz an ihnen, wie schnell die Karten gesammelt werden. Die Mehrheit der Spiele folgt 1 Karte pro 30 Minuten Spielzeit, aber es gibt auch Spiele, welche sogar mehrere Stunden an Spielzeit verlangen, bevor Sie eine Karte bekommen. Darüber hinaus kann es sein, dass das Konto daran gehindert wird, Karten von Spielen zu erhalten, die Sie bislang nicht lange genug gespielt haben, wie im Abschnitt **[Leistung](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance-de-DE)** erläutert. Versuchen Sie nicht zu erraten, wie lange ASF den gegebenen Titel sammeln soll – es liegt weder an Ihnen, noch an ASF dies zu entscheiden. Es gibt nichts was Sie tun können, um es zu beschleunigen und es gibt keinen „Bug“, der damit zusammenhängt, dass Karten nicht pünktlich gesammelt werden. Sie kontrollieren den Karten-Sammel-Prozess nicht, ebenso wenig wie ASF. Im besten Fall erhalten Sie durchschnittlich 1 Karte pro 30 Minuten. Im schlimmsten Fall erhalten Sie innerhalb der ersten 4 Stunden nach dem Start von ASF keine einzige Karte. Beide dieser Situationen sind normal und werden in unserem Abschnitt **[Leistung](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance-de-DE#Leistung)** erläutert.

---

### Das Sammeln dauert so lange... Kann ich es irgendwie beschleunigen?

Das Einzige, was die Geschwindigkeit des Sammelns stark beeinflusst, ist der gewählte **[Sammel-Algorithmus](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance-de-DE)** für die jeweilige Bot-Instanz. Alles andere hat einen unwesentlichen Effekt und beschleunigt das Sammeln nicht; während manche Dinge, wie zum Beispiel das mehrfache Starten von ASF es sogar **schlechter** machen. Wenn Sie wirklich den Drang haben, jede einzelne Sekunde des Sammel-Prozesses zu verwenden, dann erlaubt ASF Ihnen einige grundlegende Sammelvariablen – wie `FarmingDelay` zu optimieren – alle von Ihnen sind in der **[Konfiguration](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-de-DE#Konfiguration)** erklärt. Nichtsdestotrotz ist dieser Effekt unwesentlich und den entsprechenden Sammel-Algorithmus für das jeweilige Konto zu wählen ist die einzige ausschlaggebende Wahl, die die Geschwindigkeit schwer beeinflussen kann, während alles andere rein kosmetisch ist. Anstatt sich um Sammelgeschwindigkeit zu kümmern, sollten Sie einfach ASF starten und es seinen Job machen lassen – Ich kann versichern, dass es das auf die effektivste Art macht, die wir uns vorstellen konnten. Je weniger Sie sich sorgen, desto zufriedener werden Sie sein.

---

### Aber ASF sagte, dass das Sammeln ungefähr X Zeit in Anspruch nehmen wird!

ASF gibt Ihnen eine grobe Schätzung basierend auf der Anzahl der Karten, die Sie sammeln müssen, und dem gewählten Algorithmus – dies ist bei weitem nicht annähernd die tatsächliche Zeit, die für das Sammeln benötigt wird, die in der Regel länger ist als diese, da ASF nur den besten Fall annimmt, und ignoriert alle Steam-Netzwerk-Eigenarten, Internetunterbrechungen, Überlastung der Steam-Server und ähnliches. Es ist nur als allgemeiner Indikator zu verstehen, wie lange man mit dem Sammeln von ASF rechnen kann, im besten Fall sehr oft, da die tatsächliche Zeit variiert, in einigen Fällen sogar deutlich. Wie oben erwähnt, versuchen Sie nicht zu erraten wie lange das Spiel gesammelt wird. Es liegt weder an Ihnen, noch an ASF dies zu entscheiden.

---

### Kann ASF auf meinem Android/Smartphone funktionieren?

ASF ist ein C#-Programm, das eine funktionierende Implementierung von .NET Core erfordert. Android wurde mit .NET 6.0 eine potenzielle Plattform, aber es gibt derzeit ein großes Hindernis bei der Umsetzung von ASF auf Android, da **[keine ASP.NET Runtime dafür verfügbar ist](https://github.com/dotnet/aspnetcore/issues/35077)**. Derzeit gibt es keinen nativen. NET Core Build für Android selbst, aber es gibt ordentliche und funktionierende Builds für Linux auf ARM-Architektur, sodass es durchaus möglich ist, so etwas wie **[Linux Deploy](https://play.google.com/store/apps/details?id=ru.meefik.linuxdeploy)** für die Installation von Linux zu verwenden, dann ASF in einem solchen Linux chroot wie gewohnt zu verwenden.

Sobald alle ASF-Anforderungen erfüllt sind, werden wir in Erwägung ziehen, eine offizielle Version für Android freizugeben.

---

### Kann ASF Gegenstände aus Steam-Spielen wie CS:GO oder Unturned sammeln?

**Nein**, dies verstößt gegen die **[Steam-Nutzungsbedingungen](https://store.steampowered.com/subscriber_agreement/german)** (AGB) und Valve stellte sich mit der letzten Welle von Community-Sperren entschieden gegen das Sammeln von TF2-Gegenständen. ASF ist ein Steam-Karten-Sammelprogramm – kein Spiele-Gegenstände-Sammelprogramm – es hat keine Möglichkeit Spielegegenstände zu sammeln und es ist nicht geplant ein solches Feature in der Zukunft hinzuzufügen; hauptsächlich, weil es die Steam-Nutzungsbedingungen verletzt. Bitte stellen Sie keine Fragen dazu. Sie bekommen höchstens Ärger, durch die Beschwerde eines genervten Benutzers. Das Gleiche gilt für alle anderen Arten des Sammelns, z. B. Funde von CS:GO-Übertragungen. ASF konzentriert sich ausschließlich auf Steam-Handelskarten.

---

### Kann ich mir aussuchen, welche Spiele gesammelt werden sollen?

**Ja**, auf unterschiedliche Weise. Wenn Sie die Standardreihenfolge der Sammel-Warteschlange ändern möchten, dann können Sie die **[Bot Konfigurationsvariable](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-de-De#bot-konfiguration)** `FarmingOrders` dafür verwenden. Wenn Sie bestimmte Spiele manuell auf die schwarze Liste setzen möchten, damit sie nicht automatisch gesammelt werden, können Sie die schwarze Liste verwenden, die mit dem `ib` **[Befehl](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands-de-De)** verfügbar ist. Wenn Sie alles sammeln möchten, aber einigen Spielen Vorrang vor allem anderen geben möchten, dann können Sie dies mit der Sammel-Prioritäts-Warteschlange, die mit dem **[Befehl](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands-de-De)** `iq` verfügbar ist, erreichen. Schließlich können Sie bestimmte Spiele Ihrer Wahl in der `FarmPriorityQueueOnly` in den Bot-**[`FarmingPreferences `](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#farmingpreferences)** angeben, um dies zu erreichen.

Zusätzlich zur Verwaltung des oben erläuterten Moduls für das automatische Karten-Sammeln können Sie ASF auch mit dem `play` **[-Befehl](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands-de-DE#Befehl)** in den manuellen Sammel-Modus umschalten oder einige andere externe Einstellungen wie die `GamesPlayedWhileIdle` **[Bot Konfigurationseigenschaft](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-de-DE#bot-konfiguration)** verwenden.

---

### Ich bin nicht an Kartenfunde interessiert. Kann ich stattdessen Spielzeit Sammeln?

Ja, ASF erlaubt es Ihnen, dies auf mehrere Arten zu tun.

Der beste Weg, um dies zu erreichen, ist die Nutzung der **[`GamesPlayedWhileIdle`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-de-DE#gamesplayedwhileidle)** -Konfigurationseigenschaft, welche ASF dazu veranlasst, (zuvor von Ihnen definierte) appIDs zu „spielen“, sobald keine Karten mehr sammelbar sind (Leerlauf). Wenn du deine Spiele die ganze Zeit spielen möchtest, auch wenn du Karten von anderen Spielen hast dann können Sie es mit **[`FarmPriorityQueueOnly`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#farmingpreferences)**kombinieren so dass ASF nur die Spiele für Kartendrops bewirtschaftet, die Sie explizit gesetzt haben, oder alternativ **[`FarmingPausedByDefault`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#farmingpreferences)**, , was dazu führt, dass das Modul der Karten-Landwirtschaft pausiert wird, bis man es selbst wieder aufnimmt.

Sie können auch den **[`Befehl`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands#commands-1)** verwenden, was dazu führt, dass ASF Ihre ausgewählten Spiele abspielt. Beachten Sie jedoch, dass `play` nur für Spiele verwendet werden sollte, die Sie vorübergehend sammeln möchten, da es kein persistenter Status ist, weshalb ASF in den Standardzustand (beispielsweise bei der Trennung vom Steam-Netzwerk) wechselt. Daher empfehlen wir Ihnen, `GamesPlayedWhileIdle`zu verwenden, es sei denn, Sie möchten Ihre ausgewählten Spiele tatsächlich nur für einen kurzen Zeitraum starten und dann zum allgemeinen Vorgehen zurückkehren.

---

### Ich verwende Linux / mac-OS. Kann ASF Spiele sammeln, die für mein Betriebssystem nicht verfügbar sind? Wird ASF 64-Bit-Spiele sammeln, wenn ich es auf einem 32-Bit-Betriebssystem ausführe?

Ja, ASF kümmert sich nicht einmal um das Herunterladen aktueller Spieldateien, sodass es mit allen Lizenzen funktioniert, die an Ihr Steam-Konto gebunden sind, unabhängig von Plattform oder technischen Anforderungen. Obwohl wir das nicht garantieren (es hat bei unserem letzten Versuch funktioniert), sollte es auch für regional gebundene (in bestimmten Regionen gesperrte) Spiele funktionieren, auch wenn Sie nicht in der passenden Region sind.

---

## Vergleich mit ähnlichen Programmen

---

### Ist ASF ähnlich zu Idle Master?

Die einzige Ähnlichkeit ist der allgemeine Zweck beider Programme, nämlich das Spielen von Steam-Spielen, um Karten zu erhalten. Alles andere (einschließlich der eigentlichen Sammel-Methode, Programmstruktur, Funktionalität, die Kompatibilität, und die verwendeten Algorithmen, insbesondere der Quellcode selbst) ist völlig unterschiedlich und diese beiden Programme haben nichts gemeinsam, auch nicht die Kerngrundlage (IM läuft auf .NET Framework, ASF auf .NET Core). ASF wurde geschaffen, um IM-Probleme zu lösen, die mit einer einfachen Programmcode-Editierung nicht zu lösen waren – deshalb wurde ASF von Grund auf neu geschrieben, ohne eine einzige Programmzeile oder gar eine allgemeine Idee des IM zu verwenden, weil dieser Code und diese Ideen von Anfang an völlig fehlerhaft waren. IM und ASF sind wie Windows und Linux – beide sind Betriebssysteme und beide können auf Ihrem PC installiert werden, aber sie haben fast nichts miteinander zu tun, abgesehen davon, dass sie einem ähnlichen Zweck dienen.

Aus diesem Grund sollten Sie ASF nicht mit IM vergleichen, basierend auf den Erwartungen an IM. Sie sollten ASF und IM als völlig unabhängige Programme mit eigenen exklusiven Funktionalitäten betrachten. Einige von Ihnen überschneiden sich tatsächlich und man kann in beiden ein bestimmtes Feature finden, aber sehr selten, da ASF seinen Zweck mit einem völlig anderen Ansatz als IM erfüllt.

---

### Lohnt es sich ASF zu verwenden, wenn ich gerade Idle Master verwende und es für mich zuverlässig funktioniert?

**Ja**. ASF ist viel zuverlässiger und beinhaltet viele eingebaute Funktionen, die **entscheidend** sind, unabhängig davon, wie Sie sammeln, die IM einfach nicht anbietet.

ASF hat die richtige Logik für **unveröffentlichte Spiele** – IM wird versuchen, Spiele zu sammeln, dessen Karten bereits hinzugefügt sind, auch wenn sie bislang nicht veröffentlicht wurden. Natürlich ist es nicht möglich, diese Spiele vorm Veröffentlichungsdatum zu sammeln, sodass Ihr Sammel-Prozess sich aufhängt. Dazu müssten Sie es entweder zur Sperrliste hinzufügen, auf die Freigabe warten oder manuell überspringen. Keine dieser Lösungen ist gut, und alle erfordern Ihre Aufmerksamkeit – ASF überspringt automatisch das Sammeln unveröffentlichter Spiele (vorübergehend) und kehrt später zu ihnen zurück, sobald diese es sind, um das Problem vollständig zu vermeiden und effizient damit umzugehen.

ASF hat auch die richtige Logik für **Serien**/Videos. Es gibt viele Videos auf Steam, die Karten enthalten, aber mit falscher `appID` auf der Abzeichen-Seite angegeben sind, wie z.B. **[Double Fine Adventure](https://store.steampowered.com/app/402590)** – IM wird die falsche `appID` sammeln, was keine Karten ergibt und der Prozess deshalb stecken bleibt. Wieder einmal müssen Sie es entweder auf die schwarze Liste setzen oder manuell überspringen, wobei beide Ihre Aufmerksamkeit erfordern. ASF entdeckt automatisch die richtige `appID` für das Sammeln von Karten.

Darüber hinaus ist ASF **viel stabiler und zuverlässiger**, wenn es um Netzwerkprobleme und Steam-Macken geht – es funktioniert meistens und erfordert Ihre Aufmerksamkeit überhaupt nicht, wenn es einmal konfiguriert ist, während IM oft für viele Leute abbricht, zusätzliche Korrekturen erfordert oder trotzdem einfach nicht funktioniert. Es ist auch völlig abhängig vom Steam-Client, was bedeutet, dass es nicht funktionieren kann, wenn Ihr Steam-Client ernste Probleme hat. ASF funktioniert ordnungsgemäß, solange es mit dem Steam-Netzwerk verbunden werden kann, und erfordert nicht, dass der Steam-Client ausgeführt, geschweige denn installiert wird.

Dies sind drei **sehr wichtige** Punkte, warum Sie ASF verwenden sollten, da sie jeden der Steam-Karten sammelt direkt betreffen und es keine Möglichkeit gibt zu sagen „das betrifft mich nicht“, da Steam-Wartungen/-Fehler jedem passieren. Es gibt Dutzende von zusätzlichen (unwichtigeren und wichtigeren) Gründen, die Sie im Rest der FAQs nachlesen können. Zusammengefasst – **ja**, Sie sollten ASF verwenden, auch wenn Sie keine zusätzliche ASF-Funktion brauchen, die im Vergleich zu IM verfügbar ist.

Darüber hinaus wird IM offiziell nicht weiterentwickelt und könnte in Zukunft komplett kaputtgehen, ohne dass sich jemand die Mühe macht, es zu reparieren, wenn man bedenkt, dass es viel leistungsfähigere Lösungen gibt (abgesehen von ASF). IM funktioniert bereits für viele Leute nicht mehr, und diese Zahl nimmt stetig zu, nicht ab. Sie sollten es vermeiden, veraltete Software zu verwenden. Dies gilt nicht nur für IM im Speziellen, sondern auch alle anderen veralteten Programme. Kein aktiver Verwalter bedeutet, dass sich niemand um die Instandhaltung sorgt und **niemand ist für dessen Funktionalität verantwortlich**. Diese wäre jedoch für Sicherheitsbelange zwingend erforderlich. Es reicht aus, dass ein kritischer Fehler auftritt, der tatsächlich Probleme mit der Steam-Infrastruktur verursacht – ohne dass jemand diesen behebt. Steam kann eine weitere Sperrwelle auslösen, in der Sie getroffen werden, ohne dass Ihnen bewusst ist, dass dies ein Problem ist, wie es bereits anderen Nutzern (mit veralteten ASF-Versionen) vor Ihnen erging.

---

### Welche interessanten Funktionen hat ASF, die Idle Master nicht bietet?

Es hängt davon ab, was für Sie „interessant“ ist. Wenn Sie vorhaben, mehr als ein Konto zu verwenden, dann ist die Antwort bereits offensichtlich; da ASF es Ihnen erlaubt, auf allen zu Sammeln mit einer übergeordneten Gesamtlösung, für das (er-) sparen von Ressourcen, Ärger und Kompatibilitätsproblemen. Wenn Sie allerdings diese Frage stellen, dann haben Sie höchstwahrscheinlich nicht diesen speziellen Bedarf, also lassen Sie uns andere Vorteile bewerten, die für ein einzelnes Konto gelten, das in ASF verwendet wird.

In erster Linie haben Sie einige eingebaute Funktionen, wie **[hier](#lohnt-es-sich-asf-zu-verwenden-wenn-ich-gerade-idle-master-verwende-und-es-für-mich-gut-funktioniert)** erwähnt, die den Kern des Sammelns bilden, unabhängig vom Endziel, und häufig reicht das allein schon aus, um ASF zu verwenden. Aber das wissen Sie bereits, also lassen Sie uns zu einigen weiteren interessanten Features kommen:

- **Sie können offline sammeln** (`OnlineStatus` der Einstellung `Offline`). Das Offline-Sammeln ermöglicht es Ihnen, den Steam-In-Game-Status komplett zu überspringen, was es erlaubt, mit ASF zu sammeln, während Sie gleichzeitig „Online“ auf Steam sind, ohne dass Ihre Freunde überhaupt merken, dass ASF in Ihrem Namen ein Spiel spielt. Dies ist eine überlegene Funktion, da es Ihnen erlaubt, online im Steam-Client zu bleiben, ohne Ihre Freunde mit ständigen Spieländerungen zu belästigen oder sie in die Irre zu führen, dass Sie ein Spiel spielen, während Sie es in Wirklichkeit nicht sind. Allein dieser Punkt macht es sinnvoll, ASF zu verwenden, wenn man seine eigenen Freunde respektiert, aber es ist nur der Anfang. Es ist auch gut zu wissen, dass diese Funktion nichts mit den Privatsphäre-Einstellungen von Steam zu tun hat – wenn Sie das Spiel selbst starten, dann werden Sie den Freunden richtig als In-Game angezeigt, sodass nur der ASF-Teil unsichtbar wird und das Konto überhaupt nicht beeinträchtigt wird.

- **Sie können rückerstattungsfähige Spiele überspringen** (Die Funktion `SkipRefundableGames` in den Bot-`FarmingPreferences`). ASF hat eine eingebaute Logik für rückerstattungsfähige Spiele und Sie können ASF so konfigurieren, dass es keine rückerstattungsfähige Spiele automatisch sammelt. Auf diese Weise können Sie selbst beurteilen, ob ein neu gekauftes Spiel aus dem Steam-Shop Ihr Geld wert war, ohne dass ASF versucht, so schnellstmöglich Karten zu sammeln. Wenn Sie es für 2+ Stunden spielen, oder 2 Wochen seit Ihrem Kauf vergangen sind, dann wird ASF mit diesem Spiel fortfahren, da es nicht mehr rückerstattungsfähig ist. Bis dahin haben Sie die volle Kontrolle, ob Sie es mögen oder nicht, und können es bei Bedarf leicht zurückerstatten, ohne dass Sie dieses Spiel manuell auf die schwarze Liste setzen oder ASF für die gesamte Dauer nicht verwenden müssen.

- **Sie können ungespielte Spiele überspringen** (Die Funktion `SkipUnplayedGames` in den `FarmingPreferences` des Bots). ASF hat eine eingebaute Logik für die Spielzeit und Sie können ASF so konfigurieren, dass es keine ungespielten Spiele automatisch sammelt. Dies erlaubt Ihnen die Kontrolle, um Spiele eigenhändig zu spielen und zu sammeln, ohne jedes einzelne zu sperren oder auf ASF komplett verzichten zu müssen.

- **Sie können neue Gegenstände automatisch als erhalten markieren** (`BotBehaviour` der Funktion `DismissInventoryNotifications`). Das Sammeln mit ASF führt dazu, dass Ihr Konto neue Karten erhält. Sie wissen bereits, dass dies geschehen wird, also lassen ASF diese unnötige Benachrichtigung für Sie lesen und sicherstellen, dass nur wichtige Dinge Ihre Aufmerksamkeit gewinnen. Natürlich nur, wenn Sie dies wünschen.

- **Sie können die bevorzugte Sammel-Reihenfolge mit mehr verfügbaren Optionen anpassen** (Funktion `FarmingOrders`). Möglicherweise möchten Sie zuerst Ihre neu gekauften Spiele sammeln? Oder die ältesten? Nach der Anzahl der Karten? Abzeichen-Level, die Sie bereits hergestellt haben? Gespielte Stunden? Alphabetisch? Nach den AppIDs? Oder komplett zufällig? Das liegt ganz bei Ihnen.

- **ASF kann Ihnen helfen, Ihre Sets zu vervollständigen** (`TradingPreferences` mit der Einstellung `SteamTradeMatcher`). Mit etwas fortgeschrittenerem Tüfteln können Sie Ihrer ASF in einen vollwertigen Benutzer-Bot umwandeln, der automatisch **[STM](https://www.steamtradematcher.com)** Handelsangebote akzeptiert und Ihnen jeden Tag hilft, Ihre Sets ohne jegliche Benutzerinteraktion zu ergänzen. ASF enthält sogar ein eigenes ASF-2FA-Modul, mit dem Sie einen mobilen Steam-Authentifikator importieren und den gesamten Prozess vollständig automatisieren können, auch bei der Annahme von Bestätigungen. Oder möchten Sie vielleicht manuell akzeptieren und ASF nur diese Handelsangebote für Sie vorbereiten lassen? Auch das liegt wieder einmal ganz bei Ihnen.

- **ASF kann Produktschlüssel im Hintergrund für Sie einlösen** (Funktion **[Hintergrundproduktschlüsselaktivierer](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Background-games-redeemer-de-DE)**). Vielleicht haben Sie hundert Produktschlüssel aus verschiedenen Bundles, bei denen Sie zu faul sind alle manuell einzulösen, da Sie bei jedem durch ein paar Fenster gehen und den Steam-Bedingungen immer wieder zustimmen müssen. Warum nicht einfach die Liste der Produktschlüssel zu ASF kopieren und es seine Arbeit machen lassen? ASF löst automatisch alle diese Produktschlüssel im Hintergrund ein und stellt Ihnen entsprechende Ausgaben zur Verfügung, damit Sie wissen, wie sich jeder Einlösungsversuch ausgewirkt hat. Außerdem, wenn Sie hunderte von Produktschlüssel haben, werden Sie garantiert früher oder später von Steam rate-limited. ASF weiß auch davon; wird geduldig warten, bis dieses Anfragelimit verschwindet, und dort weitermachen, wo es aufgehört hat.

Wir könnten nun mit dem gesamten **[ASF-Wiki](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Home-de-DE)** fortfahren und auf jedes einzelne Feature des Programms hinweisen, aber wir müssen irgendwo eine Grenze ziehen. Das ist es, dies ist eine Liste von Features, die Sie als ASF-Benutzer genießen können, wo nur eine davon leicht als ein Hauptgrund angesehen werden könnte, um nie zurückzuschauen, und wir haben tatsächlich **eine Menge** von Ihnen aufgelistet, mit noch mehr, über die Sie auf dem Rest unseres Wikis mehr erfahren können. Wir sind nicht einmal ins Detail gegangen, mit Dingen wie der ASF’s API, die es Ihnen etwa ermöglicht, eigene Befehle zu skripten, oder die ausgezeichnete Bot-Verwaltung, da wir es einfach halten wollten.

---

### Ist ASF schneller als Idle Master?

**Ja**, obwohl die Erklärung ziemlich kompliziert ist.

Bei jedem neuen Prozess, der in Ihrem System gestartet und beendet wird, sendet der Steam-Client automatisch eine Anfrage mit allen Spielen, die Sie gerade spielen – so kann das Steam-Netzwerk Stunden berechnen und Karten ausgeben. Das Steam-Netzwerk zählt jedoch die Spielzeit in Intervallen von 1 Sekunde, und das Senden einer neuen Anfrage setzt den aktuellen Status zurück. Mit anderen Worten: wenn Sie alle 0,5 Sekunden einen neuen Prozess starten/abbrechen würden, würden Sie nie eine Karte sammeln, weil jeder 0,5-Sekunden-Steam-Client eine neue Anfrage senden würde und das Steam-Netzwerk somit nie auch nur 1 Sekunde Spielzeit zählt. Außerdem ist es aufgrund der Funktionsweise des Betriebssystems durchaus üblich, neue Prozesse zu erkennen, die ohne Ihr zutun (also selbst wenn Sie nichts auf einem PC unternehmen) gestartet/gestoppt werden. Es gibt viele Prozesse, die immer noch im Hintergrund arbeiten und andere Prozesse die ganze Zeit über auslösen/beenden. Idle Master basiert auf dem Steam Client, sodass dieser Mechanismus Sie beeinflusst, wenn Sie ihn verwenden.

ASF basiert nicht auf dem Steam-Client, sondern hat eine eigene Steam-Client-Implementierung. Dank dessen ist das, was ASF tut, nicht das Auslösen eines Prozesses, sondern das Senden einer echten Anfrage an das Steam-Netzwerk, dass wir mit dem Spielen eines Spiels begonnen haben. Dies ist die gleiche Anfrage, die vom Steam-Client gesendet wird, aber da wir die tatsächliche Kontrolle über den ASF-Steam-Client haben, brauchen wir keine neuen Prozesse zu starten, und wir imitieren den Steam-Client nicht bezüglich der Sendeanforderung bei jeder Prozessänderung, sodass der oben erläuterte Mechanismus uns nicht betrifft. Dank dessen unterbrechen wir nie das 1-Sekunden-Intervall auf Steam, was unsere Sammel-Geschwindigkeit erhöht.

---

### Aber ist der Unterschied wirklich spürbar?

Nein. Die Unterbrechungen, die mit einem normalen Steam-Client und dem Idle Master auftreten, haben nur einen geringen Einfluss auf die Kartenfunde, sodass es kein spürbarer Unterschied ist, der ASF überlegen machen würde.

Jedoch **gibt es** einen Unterschied, und Sie können deutlich feststellen, dass, je nachdem, wie beschäftigt Ihr Betriebssystem ist, Karten **werden** schneller gesammelt werden, von ein paar Sekunden auf sogar ein paar Minuten, wenn Sie extrem unglücklich sind. Obwohl ich nicht in Betracht ziehen würde, ASF nur zu verwenden, weil es Karten schneller sammelt, da sowohl ASF als auch Idle Master von der Funktionsweise des Steam-Netzes beeinflusst werden, interagiert ASF einfach effektiver mit dem Steam-Netzwerk, während Idle Master nicht kontrollieren kann, was der Steam-Client tatsächlich tut (also ist es nicht die Schuld von Idle Master, sondern die des Steam-Clients selbst).

---

### Kann ASF mehrere Spiele auf einmal sammeln?

**Ja**, obwohl ASF besser weiß, wann diese Funktion zu verwenden ist, basierend auf dem ausgewählten **[Karten-Sammel-Algorithmus](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance-de-DE)**. Die Kartendrop-Rate beim Sammeln mehrerer Spiele ist nahe null, deshalb verwendet ASF mehrere Spiele, die ausschließlich über Stunden sammeln, um `HoursUntilCardDrops` schneller zu überwinden, für bis zu `32` Spiele auf einmal. Deshalb sollten Sie sich auch auf den Teil der Konfiguration von ASF konzentrieren und den Algorithmus entscheiden lassen, was der optimale Weg ist, um das Ziel zu erreichen – was Sie für richtig halten, ist in Wirklichkeit nicht unbedingt richtig, denn das Sammeln mehrerer Spiele auf einmal wird Ihnen keine Kartenfunde bescheren.

---

### Kann ASF schnell durch die Spiele springen?

**Nein**, ASF unterstützt und fördert nicht die Verwendung von **[Steam-Fehlern](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance-de-DE#steam-fehler)**.

---

### Kann ASF jedes Spiel automatisch für X Stunden spielen, bevor Karten gesammelt werden?

**Nein**, der Sinn der Systemumstellung von Steam-Karten war es, mit falschen Statistiken und Geisterspielern zu kämpfen. ASF wird nicht mehr als nötig dazu beitragen, denn das Hinzufügen eines solchen Features ist nicht geplant und wird nicht geschehen. Wenn Ihr Spiel auf übliche Weise Kartefunde erhält, wird ASF diese so schnell wie möglich sammeln.

---

### Kann ich ein Spiel spielen während ASF sammelt?

**Nein**. Im Gegensatz zu einigen anderen Tools, die sich mit deinem Steam Client integrieren, hat ASF seine unabhängige Implementierung dieses Clients eingeschlossen, und Steam Netzwerk erlaubt nur **einen Steam Client zur gleichen Zeit** um ein Spiel zu spielen. Sie können die ASF-Verbindung jedoch jederzeit trennen, indem Sie ein Spiel starten (und auf „OK“ klicken, wenn Sie gefragt werden, ob das Steam-Netzwerk einen anderen Client trennen soll) – ASF wird dann geduldig warten, bis Sie fertig sind, um den Prozess anschließend fortsetzen. Alternativ können Sie immer noch jederzeit im Offline-Modus spielen, wenn Ihnen das ausreicht.

Beachten Sie, dass die Kartenfallrate beim Spielen mehrerer Spiele ohnehin nahe bei Null liegt Daher hat es keinen direkten Vorteil, dies mit einigen anderen Werkzeugen tun zu können. während es starke Vorteile gibt, wenn nicht in andere Spiele mit ASF gestartet, was entscheidend ist e. . VAC-weise .

---

## Sicherheit / Datenschutz / VAC / Sperren / Nutzungsbedingungen

---

### Kann ich eine VAC-Sperre bekommen, wenn ich ASF nutze?

Nein, es ist nicht möglich, weil ASF (im Gegensatz zu einigen anderen Tools, wie Idle Master, SGI oder SAM) stört weder den Dampfclient noch seine Prozesse. Es ist physisch unmöglich, eine VAC-Sperre für die Verwendung von ASF zu erhalten, selbst wenn man auf gesicherten Servern spielt, während ASF läuft – das liegt daran, dass **ASF nicht einmal verlangt, dass der Steam-Client überhaupt installiert ist**, um ordnungsgemäß zu funktionieren. ASF ist eines der wenigen landwirtschaftlichen Programme, die derzeit eine VAC-freie Landwirtschaft garantieren können.

---

### Kann die Verwendung von ASF verhindern, dass ich auf geschützten VAC-Servern spielen kann, wie **[hier](https://help.steampowered.com/de/faqs/view/22C0-03D0-AE4B-04E8)** angegeben?

ASF benötigt keinen Steam-Client, der ausgeführt, geschweige den installiert wird. Nach diesem Konzept sollte es **keine** VAC-bezogenen Probleme verursachen, da ASF garantiert, dass der Steam-Client und alle seine Prozesse nicht gestört werden – das ist der wichtigste Punkt, wenn es um die VAC-freie Garantie geht, die ASF bietet.

Nach Angaben von Benutzern und nach bestem Wissen und Gewissen ist dies im Moment der Fall, da niemand irgendwelche Probleme wie im obigen Link während der Verwendung von ASF gemeldet hat. Wir konnten das obige Problem nicht mit ASF reproduzieren, während wir es mit Idle Master klar reproduzieren konnten.

Bedenken Sie jedoch, dass Valve irgendwann immer noch ASF zur schwarzen Liste hinzufügen könnte, aber es ist ein kompletter Unsinn, denn selbst wenn sie das tun, könnten Sie dennoch VAC-gesicherte Spiele von Ihrem PC aus spielen und ASF gleichzeitig verwenden, z. B. auf einem Server; also bin ich ziemlich sicher, dass sie sehr gut wissen, dass ASF kein verdächtiger VAC-technischer Verdächtiger sein sollte, und sie werden uns das Leben nicht schwerer machen, indem ASF grundlos auf die schwarze Liste gesetzt wird. Im schlimmsten Fall werden Sie jedoch nicht spielen können, wie oben erwähnt, weil die VAC-freie Garantie von ASF immer noch da ist, unabhängig davon, ob Steam die ASF-Binärdatei auf die schwarze Liste setzt oder nicht (und Sie können ASF immer noch auf jeder anderen Maschine starten, ohne dass ein Steam-Client überhaupt installiert ist). Im Moment gibt es keinen Grund, irgendetwas davon zu tun, und wir hoffen, dass es so bleibt.

---

### Ist es sicher?

Wenn Sie fragen, ob ASF als Software sicher ist, was bedeutet, dass es Ihrem Computer keinen Schaden zufügt, Ihre privaten Daten nicht stiehlt, Viren oder ähnliches installiert – ist es sicher. ASF ist frei von Malware, Datendiebstahl, Kryptowährungsminern und jedem (und allen) anderen zweifelhaften Verhalten, das vom Benutzer als bösartig oder unerwünscht angesehen werden kann. Darüber hinaus haben wir einen speziellen Abschnitt **[Telekommunikation](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Remote-communication-de-DE)**, der unsere Datenschutzerklärung und das ASF-Verhalten behandelt, das über das hinausgeht, was Sie mit dem Programm selbst konfiguriert haben.

Unser Quelltext ist Open-Source, und verteilte Binärdateien werden immer aus **[öffentlich verfügbaren Quellen](https://de.wikipedia.org/wiki/Open-source_software)** von **[automatisierten und vertrauenswürdigen kontinuierlichen Integrationssystemen](https://de.wikipedia.org/wiki/Build_automation)** und nicht einmal von Entwicklern selbst erstellt. Jedes Build ist reproduzierbar, indem es unserem Build-Skript folgt, und wird genau dasselbe ergeben, **[deterministisch](https://de.wikipedia.org/wiki/Deterministic_system)** IL (binärer) Code. Wenn Sie aus irgendeinem Grund unseren Builds nicht vertrauen, können Sie ASF jederzeit aus dem Quelltext kompilieren und verwenden, einschließlich aller Bibliotheken, die ASF verwendet (wie SteamKit2), die ebenfalls Open-Source sind.

Am Ende ist es jedoch immer eine Frage des Vertrauens zu den Entwicklern einer Anwendung, also sollten Sie selbst entscheiden, ob Sie ASF für sicher halten oder nicht und Ihre Entscheidung möglicherweise mit den oben genannten technischen Argumenten unterstützen. Glauben Sie nicht blindlings etwas, nur weil wir das gesagt haben - überprüfen Sie sich selbst, denn das ist der einzige Weg, um sicher zu gehen.

---

### Kann ich dafür gesperrt werden?

Um diese Frage zu beantworten, sollten wir einen genaueren Blick auf die **[Steam-Nutzungsbedingungen](https://store.steampowered.com/subscriber_agreement)** werfen. Auf der anderen Seite gibt es vor allem ein starkes Argument gegen ASF:

> Sie dürfen keine Form von Skripten, Bots, Makros verwenden oder andere nicht von Menschen kontrollierte Systeme („Automatisierung“) zur Interaktion mit Content and Services auf Steam auf jede Art und Weise.

Besonders weil:

> Valve kann Ihr Konto oder ein bestimmtes Abonnement(n) jederzeit einschränken oder kündigen, wenn (a) Valve die Bereitstellung von ähnlichen Abonnements an ähnlich aufgestellte Abonnenten im Allgemeinen einstellt oder (b) Sie verletzen alle Bedingungen dieser Vereinbarung (einschließlich aller Abonnementbedingungen oder Nutzungsregeln).

Daher ist ASF, wie bei jeder Steam-Software, nicht von Valve autorisiert und wir können nicht garantieren, dass Sie nicht gesperrt werden, wenn Valve plötzlich entscheidet, dass sie Konten mit ASF jetzt sperren. Dies ist angesichts der Tatsache, dass ASF für mehr als ein paar Millionen Steam Accounts verwendet wird, äußerst unwahrscheinlich. seit seiner ersten Veröffentlichung vor über 11 Jahren - aber immer noch eine Möglichkeit, unabhängig von der tatsächlichen Wahrscheinlichkeit.

> Hinsichtlich jeglicher Abonnements sowie vertragsgegenständlichen Inhalte und Leistungen, die nicht der Urheberschaft von Valve entstammen, nimmt Valve keine Überwachung derartiger Inhalte von Drittanbietern, die auf der Steam-Plattform oder über sonstige Quellen verfügbar sind, vor. Valve übernimmt keine Verantwortung oder Haftung für solche fremden Inhalte, es sei denn, dass dies gesetzlich vorgeschrieben ist. Bestimmte Anwendungssoftware von Drittanbietern kann von Unternehmen für geschäftliche Zwecke verwendet werden – Sie dürfen derartige Software über die Steam-Plattform jedoch ausschließlich für Ihren privaten Gebrauch erwerben.

Allerdings erkennt Valve klar an, dass es „Steam-Sammler“ gibt, wie **[hier](https://help.steampowered.com/faqs/view/22C0-03D0-AE4B-04E8)** angegeben; also wenn Sie mich fragen, bin ich mir ziemlich sicher, dass sie, wenn sie nicht damit einverstanden wären, bereits etwas tun würden, anstatt darauf hinzuweisen, dass sie VAC-technisch Probleme verursachen könnten. Das Schlüsselwort hier ist **Steam**-Sammler, zum Beispiel ASF, und nicht **Spiel** Sammler.

Bitte beachten Sie, dass das oben genannte lediglich unsere Interpretation der **[Steam-AGB](https://store.steampowered.com/subscriber_agreement/german)**, sowie diverser anderer Punkte ist. ASF ist durch die Apache 2.0 Lizenz geschützt, welche eindeutig vorschreibt:

```
Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an „AS IS“ BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
```

Sie verwenden diese Software auf eigene Gefahr. Es ist sehr unwahrscheinlich, dass du dafür gebannt werden kannst, aber wenn du dies tust, kannst du nur dir selbst dafür die Schuld geben.

---

### Hat jemand dafür gebannt?

**Ja**, wir hatten bereits ein paar Vorfälle, die gewissermaßen zu einer Steam-Sperre führten. Ob ASF selbst die Ursache war oder nicht, ist eine ganz andere Geschichte, die wir wahrscheinlich nie erfahren werden.

Der erste Fall war von jemandem mit über 1000+ Bots, der vom Handel ausgeschlossen wurde (zusammen mit allen Bots); höchstwahrscheinlich aufgrund der übermäßigen Verwendung von `loot ASF`, das auf allen Bots gleichzeitig ausgeführt wurde, oder einer anderen verdächtigen einseitigen Menge von Handelsangeboten in sehr kurzer Zeit.

> Hallo XXX, Vielen Dank, dass Sie den Steam-Support kontaktiert haben. Es scheint, als ob dieses Konto verwendet wurde, um ein Netzwerk von Bot-Accounts zu verwalten. Botting ist eine Verletzung der Steam-Abonnentenvereinbarung.

Verwenden Sie bitte etwas gesunden Menschenverstand und gehen Sie nicht davon aus, dass solche verrückten Dinge nur tun können, weil ASF Ihnen dies erlaubt. Das Ausführen von `loot ASF` auf über 1k Bots kann leicht als **[DDoS](https://de.wikipedia.org/wiki/DDoS)** Angriff angesehen werden, und ich persönlich bin nicht schockiert, dass jemand für solch eine Sache gesperrt wurde. Seien Sie fair bei der Verwendung in Bezug auf den Steam Service, und ** höchstwahrscheinlich** wird es Ihnen gut gehen.

Der zweite Fall handelt von jemandem mit 170+ Bots, der während des Steam Winter Sales gesperrt wurde.

> Ihr Account wurde wegen Verletzung der Steam-Abonnementvereinbarung gesperrt. Nach den Handelsanfragen und anderen Faktoren zu urteilen, wurde dieser Benutzeraccount verwendet, um auf illegale Weise Steam-Sammelkarten zu horten und weitere damit verbundene nicht nur kommerzielle Aktivitäten durchzuführen. Der Account wurde dauerhaft gesperrt und der Steam-Support kann keinen zusätzlichen Support diesbezüglich anbieten.

Dieser Fall ist wieder einmal sehr schwer zu analysieren, da diese vage Reaktion des Steam-Supports kaum Details bietet. Basierend auf meinen persönlichen Ansichten hat dieser Benutzer wahrscheinlich Steam-Karten gegen irgendeine Art von Geld eingetauscht (Level-up-Bot?) oder auf andere Weise versucht, bei Steam Geld auszuzahlen. Im Falle, dass Sie sich dessen nicht bewusst sind – es ist ebenfalls in den **[Steam-Nutzungsbedingungen](https://store.steampowered.com/subscriber_agreement/german)** untersagt. Wir sind nicht in der Lage, Ihnen zu sagen, was Sie mit den über ASF erhaltenen Handelskarten tun können - aber der betreffende Benutzer hat definitiv nicht nur Abzeichen mit ihnen gemacht.

Im dritten Fall, bei dem ein Benutzer mit 120+ Bots wegen Verletzung von **[Steam-Online-Verhalten](https://store.steampowered.com/online_conduct?l=english)** gesperrt wurde.

> Hallo XXX, Vielen Dank, dass Sie den Steam-Support kontaktiert haben. Dieser und andere Accounts wurden für das Fluten unserer Netzwerk-Infrastruktur verwendet, was gegen den Steam Verhaltenskodex verstößt. Der Benutzeraccount wurde permanent gesperrt und der Steam-Support kann keine zusätzliche Hilfe zu diesem Fall anbieten.

Dieser Fall ist Aufgrund der zusätzlichen Angaben des Benutzers etwas einfacher zu analysieren. Anscheinend verwendete der Benutzer **eine sehr veraltete ASF-Version**, die einen Fehler enthielt, der dazu führte, dass ASF eine übermäßige Anzahl von Anfragen an Steam-Server sendete. Der Fehler selbst existierte zunächst nicht, wurde aber wegen einer Änderung von Steam ausgelöst, die in einer späteren Version behoben wurde. **ASF wird nur in [der neuesten stabilen Version](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest) auf GitHub** unterstützt.

Sie können nicht davon ausgehen, dass eine veraltete ASF-Version wie bisher für immer funktioniert vor allem weil Steam ständig wechselt, egal ob es dir gefällt oder nicht. Wenn so etwas global geschieht, wird es schnell gepatcht und als Bugfix an alle Benutzer weitergegeben. Aus offensichtlichen Gründen wird Ventil nicht plötzlich mehr als eine Million ASF-Nutzer wegen unseres oder ihres Fehlers bannen. Wenn Sie jedoch absichtlich auf die Verwendung einer aktuellen Version von ASF verzichten, dann sind Sie per Definition in einer sehr kleinen Minderheit von Benutzern, die **Vorfällen wie diesen** aufgrund von **keiner technischen Unterstützung** ausgesetzt sind, da niemand auf Ihre veraltete Version von ASF aufpasst, niemand sie repariert und niemand sicherstellt, dass Sie nicht einfach durch den Start von ASF völlig gesperrt werden. **Bitte verwenden Sie die aktuellste Version**, nicht nur ASF, sondern auch bei alle anderen Anwendungen.

Der jüngste Fall ereignete sich etwa Juni 2021, laut dem Benutzer:

> Mit Ihrem Programm habe ich seit 3 Jahren Booster-Pakete mit 28 Accounts und 128 Accounts in den vergangenen 6 Monaten erstellt. Ich war mit maximal 15 Konten gleichzeitig online, um Booster-Packs herzustellen und sie an das Hauptkonto zu schicken. Letzten Monat habe ich die Anzahl der gleichzeitigen Online-Konten auf 20 erhöht, und eine Woche danach wurden meine sämtlichen Konten gesperrt. Diese E-Mail soll Ihnen nicht die Schuld geben – im Gegenteil! Ich war mir immer der Folgen bewusst. Ich wollte, dass Sie wissen, welche Verhaltensweisen zu einem dauerhaften Verbot führen.

Es ist schwer zu sagen, ob die Erhöhung der gleichzeitigen Konten der direkte Grund für die Sperre war; darauf würde ich nicht zählen, sondern ich glaube, dass allein die Anzahl der Konten der Hauptschuldige war; die gleichzeitige Nutzung von Online-Konten hat wahrscheinlich gerad die Aufmerksamkeit auf den betreffenden Nutzer gelenkt, da er deutlich mehr Bots als unsere Empfehlung hatte.

---

Alle oben genannten Vorfälle haben eines gemeinsam – ASF ist nur ein Programm und es ist **Ihre** Entscheidung, wie Sie es verwenden möchten. Sie bekommen keine Sperre für die Verwendung von ASF allein, aber es kommt darauf an **wie** Sie ASF verwenden. Es kann ein Hilfsprogramm sein, das nur ein einziges Konto sammelt, oder ein riesiges Sammel-Netzwerk aus Tausenden von Bots. Ich biete in keinem Fall eine rechtliche Beratung an, und Sie sollten sich zunächst erst selbst über Ihre ASF-Nutzung entscheiden. Ich verstecke keine Informationen, die Ihnen helfen könnten, z. die Tatsache, dass ASF einige Leute verboten hat (und in welchem Kontext), da ich keinen Grund habe - es ist Ihre Wahl, was Sie mit diesen Informationen tun wollen.

Wenn Sie mich fragen – verwenden Sie Ihren gesunden Menschenverstand und vermeiden Sie es, ein massives Sammel-Netzwerk von Bots zu betreiben oder gar hunderte Handelsangebote gleichzeitig zu senden und verwenden Sie immer die aktuellste ASF-Version und alles _sollte_ gut sein. Jeder einzelne Vorfall dieser Art aus **Grund ist** immer Leuten passiert die unsere Empfehlungen missachtet haben. Best Practices und Vorschläge, in dem Glauben, dass sie besser wissen als wir e. . wie viele Bots sie laufen können. Ob es nur ein Zufall oder ein tatsächlicher Faktor ist, das liegt bei dir zu entscheiden. Wir bieten keine Rechtsberatung an, geben Ihnen nur unsere Gedanken, die Sie nützlich finden, oder sie gänzlich außer Acht lassen und nur nach oben genannten Tatsachen operieren.

---

### Welche Datenschutzinformationen gibt ASF weiter?

Ausführliche Erklärung finden Sie im **[Fernkommunikation](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Remote-communication)** Abschnitt. Du solltest es lesen, wenn du dich um deine Privatsphäre sorgst, z.B. wenn du dich fragst, warum Konten, die in ASF verwendet werden, unserer Steam-Gruppe beitreten. ASF sammelt keine sensiblen Informationen und gibt sie nicht an Dritte weiter.

---

## Sonstiges

---

### Ich verwende ein nicht unterstütztes Betriebssystem z. B. 32-Bit-Windows, kann ich trotzdem die neueste ASF-Version verwenden?

Ja, und diese Version wird auch unterstützt, nur nicht offiziell erstellt. Schauen Sie sich **[Kompatibilität](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Compatibility)** Abschnitt für generische Variante an. ASF hat keine ausgeprägte Abhängigkeit vom Betriebssystem und es kann überall dort funktionieren, wo Sie eine funktionierende .NET Runtime finden, welches Windows 32-Bit mit einbezieht, auch wenn es kein OS-spezifisches Paket für `win-x86` von uns gibt.

---

### ASF ist großartig! Kann ich spenden?

Ja, und wir freuen uns sehr zu hören, dass dir unser Projekt gefällt! Sie finden verschiedene Spendenmöglichkeiten unter **[Release](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)** und **[auf der Hauptseite](https://github.com/JustArchiNET/ArchiSteamFarm)**. Es ist gut zu wissen, dass wir neben allgemeinen Geldspenden auch Steam-Gegenstände akzeptieren, sodass Sie nichts davon abhält, Skins, Keys oder einen kleinen Teil der Karten, die mit ASF gesammelt wurden, zu spenden. Natürlich nur, wenn Sie möchten. Vielen Dank im Voraus für deine Großzügigkeit!

---

### Ich verwende den „Steam Parental PIN“ (Familienansicht), um mein Konto zu schützen. Muss ich diesen irgendwo eingeben?

Ja, Sie müssen ihn in der `SteamParentalCode` Bot-Konfigurationseigenschaft setzen. Dies liegt hauptsächlich daran, dass ASF auf viele geschützte Teile Ihres Steam-Kontos zugreift und es für ASF unmöglich ist, ohne diesen zu arbeiten.

---

### Ich möchte nicht, dass ASF standardmäßig irgendwelche Spiele sammelt, aber ich möchte zusätzliche ASF-Funktionen verwenden. Ist das möglich?

Ja, wenn Sie nur ASF mit pausiertem Kartenzuchtmodul starten wollen, Sie können `FarmingPausedByDefault` in `FarmingPreferences` Bot config Eigenschaft setzen, um dies zu erreichen. Dies ermöglicht Ihnen die Fortsetzung (`resume`) während der Ausführung.

Wenn Sie das Karten-Sammelmodul vollständig deaktivieren und sicherstellen möchten, dass es nie ohne Ihre explizite Erlaubnis ausgeführt wird, dann empfehlen wir, `FarmPriorityQueueOnly` in den Bot-`FarmingPreferences` auf `true`, welche dieses komplett anhält, anstatt diesen nur zu pausieren, bis Sie die Spiele selbst in die priorisierte Warteschlange aufnehmen.

Wenn das Karten-Sammel-Modul angehalten/deaktiviert ist, können Sie zusätzliche ASF-Funktionen verwenden, z. B. `GamesPlayedWhileIdle`.

---

### Kann ich ASF in die Taskleiste minimieren?

ASF ist eine Konsolenanwendung, es gibt kein zu minimierendes Fenster, da das Fenster von deinem Betriebssystem für dich erstellt wird. Sie können jedoch alle Werkzeuge von Drittanbietern verwenden, die dazu in der Lage sind, wie **[RBTray](https://github.com/benbuck/rbtray)** für Windows, oder **[Bildschirm](https://linux.die.net/man/1/screen)** für Linux/macOS. Dies sind nur Beispiele. Es gibt viele andere Apps mit ähnlicher Funktionalität.

---

### Stellt die Verwendung von ASF die Berechtigung zum Erhalt von Booster Packs sicher?

**Ja**. ASF verwendet die gleiche Methode wie der offizielle Client, um sich im Steam-Netzwerk anzumelden, daher enthält es auch die Möglichkeit, Booster Packs für die verwendeten Konten zu erhalten. Mehr noch: Um diese Fähigkeit zu bewahren, muss man sich nicht einmal in die Steam-Community einloggen. Damit können Sie, falls Sie es wünschen, den `OnlineStatus` `Offline` sicher verwenden.

---

### Gibt es eine Möglichkeit mit ASF zu kommunizieren?

Ja, auf unterschiedlicher Weise. Siehe **[Befehle](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)** Abschnitt für weitere Informationen.

---

### Ich möchte bei der Übersetzung von ASF helfen, was muss ich tun?

Vielen Dank für dein Intresse! Alle Details finden Sie in unserem **[Lokalisierung](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Localization)** Abschnitt.

---

### Ich habe nur ein (Haupt-)Konto zu ASF hinzugefügt, kann ich trotzdem Befehle per Steam-Chat senden?

**Ja**, erklärt in **[Befehle](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands#notes)** Abschnitt. Du kannst dies über den Steam-Gruppenchat tun, obwohl die Verwendung von **[ASF-ui](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/IPC#asf-ui)** für dich einfacher sein könnte.

---

### ASF scheint zu funktionieren, aber ich erhalte keine Karten!

Die Karten-landwirtschaftliche Rate ist von Spiel zu Spiel unterschiedlich, wie Sie in **[Leistung](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Performance)** lesen können. Es dauert eine Weile, normalerweise **mehrere Stunden pro Spiel** und Sie sollten nicht erwarten, dass Karten in ein paar Minuten nach dem Start eines Programmes gesammelt werden. Wenn Sie sehen können, dass ASF den Kartenstatus aktiv überprüft und das Spiel wechselt, nachdem das aktuelle vollständig gesammelt wurde, dann funktioniert alles einwandfrei. Es ist möglich, dass Sie eine Option wie `DismissInventoryNotifications` von `BotBehaviour` aktiviert haben, die Inventarbenachrichtigungen automatisch ausblendet. Siehe **[Konfiguration](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** für Details.

---

### Wie kann ich den ASF-Prozess für mein Konto vollständig stoppen?

Beende einfach den ASF-Prozess, z.B. durch Anklicken von [X] unter Windows. Wenn Sie stattdessen einen bestimmten Bot Ihrer Wahl stoppen möchten, aber andere am Laufen halten, dann werfen Sie einen Blick auf `Aktiviert` **[Bot config Eigenschaft](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#bot-config)**, oder `Stop` **[Befehl](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)**. Wenn Sie stattdessen die automatische Landwirtschaft stoppen möchten, aber ASF weiterhin für Ihr Konto nutzen wollen dann ist das was `FarmingPausedByDefault` Option `FarmingPreferences` in **[Bot config Eigenschaft](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#bot-config)** und `Pause` **[Befehl](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)** ist für

---

### Wie viele Bots kann ich mit ASF verwenden?

ASF als Programm hat keine unmittelbare Obergrenze für Bot-Instanzen, sodass Sie so viele Bot-Instanzen ausführen können, wie Sie Speicher auf Ihrem Computer haben, aber Sie sind immer noch durch das Steam-Netzwerk und andere Steam-Dienste limitiert. Derzeit können Sie bis zu 100-200 Bots mit einer einzigen IP und einer einzelnen ASF-Instanz ausführen. Es ist möglich, mehr Bots mit mehr IPs und mehr ASF-Instanzen auszuführen, indem man die IP-Beschränkungen umgeht. Beachten Sie, dass, wenn Sie diese große Anzahl von Bots verwenden, deren Anzahl Sie selbst kontrollieren sollten (z. B. sicherstellen, dass sich alle tatsächlich anmelden und zur gleichen Zeit arbeiten). ASF wurde nicht für diese große Anzahl an Bots optimiert und die allgemeine Regel gilt, dass **je mehr Bots Sie haben, desto mehr Probleme werden Sie bekommen**. Außerdem ist zu beachten, dass das obige Limit im Allgemeinen von vielen internen Faktoren abhängt – es ist eher eine Annäherung als ein strenges Limit – Sie werden höchstwahrscheinlich in der Lage sein, mehr/weniger Bots als oben erläutert auszuführen.

ASF Team schlägt vor, **** bis **10 Steam Konten insgesamt**zu besitzen und läuft damit auch bis zu **10 Bots insgesamt**. Alles, was oben gesagt wird, wird nicht unterstützt und auf eigene Gefahr, gegen unsere Anregung hier gemacht. Diese Empfehlung basiert auf den internen Valve-Richtlinien, sowie unseren eigenen Empfehlungen. Ob Sie diese Regel einhalten oder nicht, ist Ihre Entscheidung, ASF als Werkzeug wird nicht gegen Ihren eigenen Willen handeln, auch wenn es dazu führen sollte, dass Ihre Steam-Konten dafür gesperrt werden. Daher wird ASF Ihnen eine Warnung anzeigen, wenn Sie über das hinausgehen, was wir empfehlen. Trotzdem erfolgt alles, auf Ihr eigenes Risiko und ohne unseren Support.

---

### Kann ich dann mehr ASF-Instanzen ausführen?

Du kannst so viele ASF-Instanzen auf einem Computer ausführen, wie du willst, vorausgesetzt, jede Instanz hat ihr eigenes Verzeichnis und ihre eigenen Konfigurationen, und das in einer Instanz verwendete Konto wird in einer anderen nicht verwendet. Allerdings solltest du dich fragen, warum du das tun willst. ASF ist dazu optimiert, mehrere hundert Accounts gleichzeitig zu verwalten. Das Starten vieler Bots in ihren eigenen ASF-Instazen senkt die (Gesamt-)Leistung, verbraucht mehr Betriebssystem-Ressourcen (beispielsweise CPU, Arbeitsspeicher), und verursacht potenziell Probleme beim synchronisieren zwischen den einzelnen ASF-Instanzen, da ASF gezwungen ist, seine Limitierung (Limiters) mit den anderen Instanzen zu teilen.

Deshalb ist es mein **Ratschlag**, immer maximal eine ASF-Instanz pro IP/Schnittstelle auszuführen. Wenn Sie mehr IPs/Schnittstelle haben, können Sie mit allen Mitteln mehr ASF-Instanzen ausführen, mit jeder Instanz über eine eigene IP/Schnittstelle oder eine eindeutige `WebProxy`-Einstellung. Wenn Sie dies nicht berücksichtigen, ist es völlig sinnlos, mehr ASF-Instanzen zu starten, da Sie sonst jede einzelne IP/Schnittstelle auf 1 Instanz begrenzt ist. Steam wird es Ihnen nicht auf magische Weise erlauben, mehr Bots auszuführen, nur weil Sie sie in einer anderen ASF-Instanz gestartet wurden, und ASF beschränkt Sie von Anfang an nicht.

Natürlich gibt es immer noch sinnvolle Anwendungsfälle für mehrere ASF-Instanzen auf derselben Netzwerkschnittstelle, z. B. das Hosten von ASF für Ihre Freunde, bei denen jeder Freund eine eigene ASF Instanz besitzt, um die Isolation zwischen Bots und sogar den ASF-Prozessen selbst zu gewährleisten. Dies hat aber nicht den Zweck, geschweige denn die Möglichkeit, um Steambeschränkungen zu umgehen.

---

### Was bedeutet Status beim Einlösen eines Produktschlüssels?

Der Status zeigt an, wie sich der gegebene Einlösungsversuch ausgewirkt hat. Es gibt viele verschiedene Stati, darunter die gängigsten:

| Status                  | Beschreibung                                                                                                                                                                                                                                                         |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| NoDetail                | Der Status „OK“ zeigt Erfolg an – der Produktschlüssel wurde erfolgreich eingelöst.                                                                                                                                                                                  |
| Timeout                 | Das Steam-Netzwerk hat nicht in einer bestimmten Zeit reagiert, wir wissen nicht, ob der Produktschlüssel eingelöst wurde oder nicht (höchstwahrscheinlich wurde er das, aber Sie könen es noch einmal versuchen).                                                   |
| BadActivationCode       | Der angegebene Produktschlüssel ist ungültig (nicht als gültiger Produktschlüssel im Steam-Netzwerk erkannt).                                                                                                                                                        |
| DuplicateActivationCode | Der angegebene Produktschlüssel wurde bereits von einem anderen Konto eingelöst oder vom Entwickler/Herrausgeber widerrufen.                                                                                                                                         |
| AlreadyPurchased        | Ihr Konto besitzt bereits `packageID`, das mit diesem Produktschlüssel verbunden ist. Bedenken Sie, dass dies nicht anzeigt, ob der Produktschlüssel `DuplicateActivationCode` ist oder nicht – nur dass er gültig ist und bei diesem Versuch nicht verwendet wurde. |
| RestrictedCountry       | Dies ist ein Produktschlüssel mit Regionssperre und das Konto befindet sich in einer ungültigen Region, in der Sie ihn nicht einlösen dürfen.                                                                                                                        |
| DoesNotOwnRequiredApp   | Sie können diesen Produktschlüssel nicht einlösen, da Ihnen ein anderes Spiel fehlt – hauptsächlich das Basisspiel, wenn Sie versuchen, das DLC-Paket einzulösen.                                                                                                    |
| RateLimited             | Sie haben zu viele Einlösungsversuche durchgeführt und das Konto wurde vorübergehend gesperrt. Versuchen Sie es in einer Stunde erneut.                                                                                                                              |

---

### Gehören Sie zu einem Karten-Sammel-Dienst?

**Nein**. ASF ist mit keinem Dienst verknüpft und alle diese Behauptungen sind falsch. Dein Steam-Account ist dein Eigentum und du kannst dein Konto beliebig nutzen, aber Ventil klar angegeben in **[offiziellen ToS](https://store.steampowered.com/subscriber_agreement)** dass:

> Sie sind für die Vertraulichkeit Ihrer Anmeldedaten und Ihres Passworts sowie die Sicherheit Ihres Computersystems verantwortlich. Valve ist nicht verantwortlich für die Nutzung Ihres Passworts und Kontos oder für die gesamte Kommunikation und Aktivität auf Steam, die aus der Verwendung Ihres Anmeldenamens und Ihres Passworts durch Sie oder durch andere Personen resultiert, denen gegenüber Sie möglicherweise unter Verletzung dieser Geheimhaltungsklausel vorsätzlich oder fahrlässig Ihre Anmeldedaten und/oder Ihr Passwort offengelegt haben.

ASF ist unter der freien Apache 2.0 Lizenz lizenziert, die es anderen Entwicklern ermöglicht, ASF weiter in ihre eigenen Projekte und Dienste zu integrieren. Solche Projekte von Dritten, die ASF nutzen, sind jedoch nicht sicher, überprüft, angemessen oder rechtmäßig gemäß **[Steam ToS](https://store.steampowered.com/subscriber_agreement)** garantiert. Wenn Sie unsere Meinung hören möchten, **wir empfehlen Ihnen dringend, KEINE Ihrer Kontoinformationen mit Drittanbietern zu teilen**. Wenn sich ein solcher Dienst als **typischer Betrug** herausstellt, werden Sie mit dem Problem allein gelassen, höchstwahrscheinlich ohne Ihr Steam-Konto; und ASF übernimmt keine Verantwortung für Dienstleistungen von Drittanbietern, die behaupten, sicher und geschützt zu sein, weil das ASF-Team weder genehmigt noch eine davon überprüft hat. Mit anderen Worten: **Sie verwenden sie auf eigene Gefahr, entgegen unseres oben genannten Vorschlags**.

Zusätzlich erklärt offizielle **[Steam ToS](https://store.steampowered.com/subscriber_agreement)** dies eindeutig:

> Es ist Ihnen untersagt, Ihr Kennwort oder Benutzerkonto Dritten offenzulegen bzw. zugänglich zu machen oder Dritte sonst Ihr Kennwort oder Benutzerkonto verwenden zu lassen, es sei denn, Valve hat dem ausdrücklich zugestimmt.

Es ist dein Konto und deine Entscheidung. Sag nur nicht, dass dich niemand gewarnt hat. ASF als Programm erfüllt alle oben genannten Bedingungen, da du deine Kontodaten an niemanden weitergibst und du das Programm für deinen eigenen persönlichen Gebrauch verwendest, aber jeder andere "Karten-Sammel-Dienst" verlangt von dir deine Zugangsdaten, so dass es auch gegen die oben genannte Regel verstößt (eigentlich mehrere von ihnen). Wie bei **[Steam ToS](https://store.steampowered.com/subscriber_agreement)** Auswertung wir bieten keine Rechtsberatung an, und Sie sollten sich selbst entscheiden, ob Sie diese Dienste nutzen möchten oder nicht - nach uns **verstößt es direkt gegen [Steam ToS](https://store.steampowered.com/subscriber_agreement)** und kann zu einer Aussetzung führen, wenn Valve dies herausfindet. Wie bereits erwähnt, **empfehlen wir dringend, KEINEN dieser Dienste zu verwenden**.

---

## Probleme

---

### Eines meiner Spiele wird nun seit mehr als 10 Stunden gespielt, aber ich habe noch keine Karten erhalten!

Der Grund dafür könnte mit den bekannten Steam Problem zusammenhängen, das auftritt, wenn Sie zwei Lizenzen für ein und dasselbe Spiel haben, von denen eine Lizenz eine limitierte Kartenrate besitzt. Dies passiert üblicherweise, wenn Sie das Spiel kostenlos während eines Massengiveaway auf Steam aktiviert haben und anschließend einen Schlüssel für das gleiche Spiel (aber ohne Limitierungen) aktivieren. Wenn solch eine Situation eintritt, meldet Steam auf der Abzeichenseite, dass das Spiel noch Karten zu sammeln hat, aber egal, wie viel Sie spielen - die Karten werden aufgrund der kostenlosen Lizenz in Ihrem Konto nie gutgeschrieben. Da dies kein Fehler seitens ASF, sondern von Steam ist, können wir diesen auf ASF-Seite nicht umgehen und Sie müssen das Problem selbst lösen.

Es gibt zwei Möglichkeiten, das Problem zu lösen. Erstens können Sie dieses Spiel in ASF Blacklist entweder mit `fbadd` **[Befehl](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands)** oder mit `Blacklist` **[Konfigurationseigenschaft](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)**. Dies verhindert zwar, dass ASF versucht Karten von dem Spiel zu sammeln, löst aber nicht das eigentliche Problem, welches verhindert, dass Sie Karten von dem betroffenen Spiel erhalten. Zum Anderen können Sie das Steam Support Self-Service-Tool verwenden, um die kostenlose Lizenz von Ihrem Konto zu entfernen, sodass nur noch die volle Lizenz, welche Karten beinhaltet, übrig bleibt. Um dies zu tun Besuche zuerst deine **[Lizenzen und Produktschlüssel](https://store.steampowered.com/account/licenses)** Seite und finde eine kostenlose und bezahlte Lizenz für das betroffene Spiel. Normalerweise ist es ziemlich einfach. Beide haben einen ähnlichen Namen, aber die kostenlose Lizenz enthält „Limited free promotional package “ oder andere „promo“ im Lizenztitel, sowie „complimentary“ im Bereich „Kaufmethode“. Manchmal könnte es schwieriger sein, zum Beispiel, wenn das freie Paket in einem Bundle war und einen anderen Namen hat. Falls Sie einige dieser Lizenzen gesehen haben – dann ist es tatsächlich das Problem, das hier erläutert wurde und Sie können die kostenlose Lizenz sicher entfernen, ohne das Spiel zu verlieren.

Um die kostenlose Lizenz von Ihrem Konto zu entfernen besuchen Sie **[Steam Support Seite](https://help.steampowered.com/wizard/HelpWithGame)** und setzen Sie den betroffenen Spielnamen ins Suchfeld. das Spiel sollte im Bereich "Produkte" verfügbar sein, klicken Sie darauf. Alternativ können Sie einfach den Link `https://help.steampowered.com/wizard/HelpWithGame?appid=<AppID>` verwenden und `<AppID>` durch AppID des Spiels ersetzen, das Probleme verursacht. Danach klicken Sie auf „Ich möchte dieses Spiel dauerhaft von meinem Konto entfernen“ und wählen die fehlerhafte kostenlose Lizenz, die Sie oben gefunden haben- in der Regel die mit „limited free promotional package “ im Namen (oder ähnlichem). Nach dem Entfernen der freien Lizenz sollte ASF in der Lage sein, Karten aus dem betroffenen Spiel ohne Probleme zu sammeln. Sie sollten den Sammelprozess nach der Entfernung neu starten, nur um sicherzustellen, dass Steam diesmal die richtige Lizenz auswählt.

---

### ASF erkennt Spiel `X` nicht als zum Sammeln verfügbar, aber ich weiß, dass es Steam-Karten enthält!

Hierfür gibt es zwei Hauptgründe. Der erste und offensichtlichste Grund ist die Tatsache, dass Sie sich auf den **Steam-Shop** beziehst, wo ein gegebenes Spiel mit Karten angekündigt wird. Diese Annahme ist **falsch**, da es lediglich besagt, dass das Spiel Karten **enthält**, aber nicht unbedingt ob diese Funktion für dieses Spiel auch sofort **aktiviert** ist. Mehr dazu erfahren Sie in **[offizielle Ankündigung](https://steamcommunity.com/games/593110/announcements/detail/1954971077935370845)**.

Kurz gesagt, Kartendrops im Steam-Shop bedeuten nichts Überprüfen Sie Ihre **[Abzeichenseiten](https://steamcommunity.com/my/badges)** um zu bestätigen, ob in einem Spiel Kartendrops aktiviert sind oder nicht - das ist auch das, was ASF tut. Wenn ein Spiel nicht auf der Liste als ein Spiel mit Karten erscheint, dann ist es **nicht** möglich dieses Spiel zu sammeln, unabhängig vom Grund.

Das zweite Problem ist weniger offensichtlich. Nämlich sobald Sie sehen, dass ein Spiel tatsächlich auf der Abzeichen-Seite Karten verfügbar sind, aber es dennoch nicht sofort von ASF gesammelt wird. Es sei denn, du triffst einen anderen Fehler, wie z.B. ASF, das nicht in der Lage ist, Abzeichen-Seiten zu überprüfen (siehe unten), es ist einfach ein Cache-Effekt und auf der ASF-Seite berichtet Steam immer noch über veraltete Abzeichen-Seiten. Dieses Problem sollte sich früher oder später lösen, wenn der Cache entwertet wird. Es gibt auch keine Möglichkeit, dies auf unserer Seite zu beheben.

Selbstverständlich setzt das alles voraus, dass Sie ASF mit standardmäßig unberührten Einstellungen verwenden, da Sie dieses Spiel auch zur Sperrliste des Sammelmoduls hinzufügen könnten; indem Sie `FarmingPreferences` wie `FarmPriorityQueueOnly`, `SkipRefundableGames`, etc. verwenden.

---

### Warum erhöht sich die Spielzeit von Spielen, die über ASF gespielt werden, nicht?

Das tut es, aber **nicht in Echtzeit**. Steam zeichnet deine Spielzeit in festen Intervallen auf und aktualisiert die Zeitpläne dafür, aber es ist nicht garantiert, dass sie sofort nach Beendigung der Sitzung aktualisiert wird, geschweige denn während dieser Zeit. Nur weil die Spielzeit nicht in Echtzeit aktualisiert wird, bedeutet das nicht, dass sie nicht aufgezeichnet wird. In der Regel wird diese alle 30 Minuten aktualisiert.

---

### Worin besteht der Unterschied zwischen einer Warnung und einem Fehler im Protokoll?

ASF schreibt eine Reihe von Informationen über verschiedene Logging-Ebenen in sein Protokoll. Unser Ziel ist es, **präzise** zu erklären, was ASF tut, einschließlich welcher Steam-Probleme es zu bewältigen hat, oder anderer zu überwindenden Probleme. Meistens ist nicht alles relevant, deshalb haben wir in ASF zwei große Stufen, die in Bezug auf Probleme verwendet werden - eine Warnstufe und eine Fehlerstufe.

Die allgemeine ASF-Regel ist, dass Warnungen **keine** Fehler sind, daher sollten sie **nicht** gemeldet werden. Eine Warnung ist ein Indikator für dich, dass etwas möglicherweise Unerwünschtes passiert. Egal ob es Steam war das nicht reagierte, die API Fehler geworfen hat oder deine Netzwerkverbindung Probleme hatte - es ist eine Warnung und das bedeutet, dass wir erwarten das dies passiert, also belästige die ASF-Entwicklung nicht damit. Natürlich steht es dir frei, nach ihnen zu fragen oder Hilfe zu erhalten, indem du unsere technische Unterstützung in Anspruch nimmst, aber du solltest nicht davon ausgehen, dass es sich um meldenswerte ASF-Fehler handelt (sofern wir nichts anderes bestätigen).

Fehler hingegen deuten auf eine Situation hin, die nicht eintreten sollte, daher sind sie es wert, gemeldet zu werden, solange man sich vergewissert hat, dass man es nicht selbst ist, der sie verursacht. Wenn es sich um eine allgemeine Situation handelt, die wir erwarten, dann wird sie stattdessen in eine Warnung umgewandelt. Andernfalls handelt es sich möglicherweise um einen Fehler, der korrigiert werden sollte, nicht stillschweigend ignoriert werden sollte, vorausgesetzt, er ist nicht das Ergebnis deines eigenen technischen Problems. Wenn du zum Beispiel ungültigen Inhalt in die Datei `ASF.json` einträgst, wird ein Fehler auftreten, da ASF ihn nicht analysieren kann, aber du warst es, der ihn dort platziert hat, also solltest du diesen Fehler nicht an uns melden (es sei denn, du hast bestätigt, dass ASF falsch ist und deine Struktur tatsächlich absolut korrekt ist).

In einem Satz: Fehler melden und Warnungen nicht melden. Du kannst nach wie vor zu Warnungen Fragen stellen und in unseren Unterstützungsbereichen Hilfe erhalten.

---

### ASF startet nicht; das Programmfenster schließt sich sofort!

Unter normalen Bedingungen erzeugt jeder ASF-Absturz oder -Beendigung eine `log.txt` im Verzeichnis des Programms, die Sie sich ansehen können, um die Ursache dafür zu finden. Zusätzlich werden einige kürzliche Logdateien auch im `Logs`-Verzeichnis archiviert, da die Haupt-`log.txt`-Datei wird mit jedem ASF-Lauf überschrieben.

Wenn jedoch selbst die .NET Runtime nicht in der Lage ist, auf Ihrem Gerät zu booten, dann wird `log.txt` nicht erstellt. Wenn das mit Ihnen geschieht, dann haben Sie höchstwahrscheinlich vergessen, .NET Voraussetzungen zu installieren, wie in **[angegeben,](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Setting-up#os-specific-setup)** Anleitung einzurichten. Andere häufige Probleme können der Versuch sein, eine falsche ASF-Variante für Ihr Betriebssystem zu starten, oder auf andere Weise fehlende native .NET Laufzeitabhängigkeiten. Wenn sich das Konsolenfenster zu früh schließt, als dass du die Nachricht lesen könntest, dann öffne die unabhängige Konsole und starte von dort aus die ASF-Binärdatei. Öffnen Sie beispielsweise unter Windows das ASF-Verzeichnis, halten Sie `Shift` gedrückt, klicken Sie mit der rechten Maustaste in den Ordner und wählen Sie *„Befehlsfenster hier öffnen“* (oder *Powershell*), geben Sie dann in die Konsole `.\ArchiSteamFarm.exe` ein und bestätigen Sie mit Enter. Auf diese Weise erhältst du eine genaue Meldung, warum ASF nicht richtig startet.

Wenn es keine Ausgabe gibt und Sie unter Windows sind, der übliche Grund dafür ist, dass nicht alle verfügbaren Windows-Updates installiert sind - stellen Sie sicher, dass Sie das aktuelle Betriebssystem verwenden, da wir die Ausführung von ASF unter Windows nicht unterstützen, ohne diese Bedingung zu erfüllen.

---

### ASF wirft mich aus meiner Steam-Client-Sitzung während ich spiele! / *Dieser Account wird an einem anderen PC verwendet*

Dies wird als Meldung im Steam-Overlay angezeigt, dass das Konto während des Spiels woanders verwendet wird. Dieses Problem kann zwei verschiedene Gründe haben.

Ein Grund dafür sind defekte Pakete (Spiele), die speziell eine Spielsperre nicht richtig halten, aber erwarten, dass diese vom Client besessen wird. Ein Beispiel für ein solches Paket wäre Skyrim SE. Dein Steam-Client startet das Spiel richtig, aber dieses Spiel registriert sich selbst nicht als in Benutzung. Aus diesem Grund sieht ASF, dass es frei ist den Prozess fortzusetzen, was es tut, und das wirft dich aus dem Steam-Netzwerk, da Steam plötzlich erkennt, dass das Konto an einem anderen Ort verwendet wird.

Ein zweiter Grund kann auftreten, wenn Sie auf Ihrem PC spielen, während ASF wartet (besonders auf einem anderen Computer) und Sie Ihre Netzwerkverbindung verlieren. In diesem Fall markiert dich das Steam-Netzwerk als offline und gibt die Spielsperre (wie oben) frei, was ASF (z.B. auf einer anderen Maschine) dazu veranlasst, das Sammeln wieder aufzunehmen. Wenn dein PC wieder online ist, kann Steam keine Spielsperre mehr erfassen (die jetzt von ASF gehalten wird, ebenfalls ähnlich wie oben) und zeigt die gleiche Meldung an.

Die beiden Ursachen auf der ASF-Seite sind eigentlich sehr schwer zu beheben, da ASF das Sammeln einfach wieder aufnimmt, sobald das Steam-Netzwerk es darüber informiert, dass das Konto wieder frei ist verwendet werden kann. Das ist es, was normalerweise passiert, wenn du das Spiel schließt, aber bei defekten Paketen kann dies sofort passieren, auch wenn dein Spiel noch läuft. ASF hat keine Möglichkeit zu wissen, ob du die Verbindung getrennt hast, aufgehört hast ein Spiel zu spielen oder ob du immer noch ein Spiel spielst, das die Sperre nicht ordnungsgemäß hält.

Die einzig richtige Lösung für dieses Problem ist, deinen Bot mit `pause` manuell zu pausieren und ihn mit `resume` wieder zu starten, sobald du fertig bist. Alternativ kannst du das Problem einfach ignorieren und dich genauso verhalten, als ob du mit dem Offline-Steam-Client spielen würdest.

---

### `Von Steam getrennt!` – Ich kann keine Verbindung zu den Steam-Servern herstellen.

ASF kann nur **versuchen** eine Verbindung mit den Steam-Servern herzustellen, und es kann aus vielen Gründen fehlschlagen; einschließlich fehlender Internetverbindung, Steam ist ausgefallen, Ihre Firewall blockiert die Verbindung, Programme von Drittanbietern, falsch konfigurierte Routen oder temporäre Ausfälle. Du kannst den `Debug`-Modus aktivieren, um ein ausführlicheres Protokoll mit genauen Fehlerursachen zu erhalten, obwohl es normalerweise einfach durch deine eigenen Aktionen verursacht wird, wie z.B. die Verwendung von "CS:GO MM Server Picker", das viele Steam-IPs auf eine schwarze Liste setzt, was es für dich sehr schwierig macht, tatsächlich das Steam-Netzwerk zu erreichen.

ASF wird sein Bestes tun, um eine Verbindung herzustellen, was nicht nur die Abfrage nach der aktualisierten Liste der Server beinhaltet, sondern auch den Versuch einer anderen IP, wenn die letzte fehlschlägt. Wenn es also wirklich ein temporäres Problem mit einem bestimmten Server oder einer bestimmten Route ist, wird ASF früher oder später eine Verbindung herstellen. Wenn du dich jedoch hinter der Firewall befindest oder auf andere Weise nicht in der Lage bist, die Steam-Server zu erreichen, dann musst du es natürlich selbst reparieren, mit Hilfe des `Debug`-Modus.

Es ist auch möglich, dass deine Maschine nicht in der Lage ist, eine Verbindung mit den Steam-Servern über das Standardprotokoll in ASF herzustellen. Du kannst Protokolle, die ASF verwenden darf, ändern, indem du `SteamProtocols` globale Konfigurationseigenschaft änderst. Wenn Sie zum Beispiel Probleme haben, Steam mit dem `UDP` Protokoll zu erreichen (z. B. Aufgrund Firewalls), dann können Sie `TCP` oder `WebSocket` versuchen.

In einer sehr unwahrscheinlichen Situation, in der falsche Server zwischengespeichert werden, z. B. weil ASF `config` Ordner von einem Gerät auf eine andere Maschine in einem völlig anderen Land verschoben wurde, könnte das Löschen von `ASF.db` helfen, um die Steam-Server beim nächsten Start zu aktualisieren. Sehr oft ist es nicht notwendig und muss auch nicht getan werden, da diese Liste beim ersten Start und beim Verbindungsaufbau automatisch aktualisiert wird – wir erwähnen sie nur als eine Möglichkeit, um alles zu bereinigen, was mit der Liste der Steam-Server zusammenhängt, die von ASF im Zwischenspeicher gehalten werden.

---

### `Anmeldung bei Steam nicht möglich: TryAnotherCM/Ungültige`, `ServiceNicht verfügbar/Ungültige`

Wie oben, aber diesmal ist der Server, mit dem Sie verbunden sind, explizit nicht verfügbar. Normalerweise geschieht dies während des Steam-Wartungsfensters, es gibt nichts, was du tun kannst ASF versucht mit einem anderen Server automatisch, bis er seine Anfrage annimmt. Sie sollte nicht länger als eine Stunde dauern.

---

### `Abgemeldet von Steam: Abgemeldet InElsewhere`, `LogonSessionErsetzung`

`LoggedInElsewhere`/`LogonSessionErsetzte` zeigt an, dass Sie von einer anderen angemeldeten Sitzung abgeworfen wurden. Sie können dies natürlich beobachten, z.B. wenn du versuchst, ein Spiel in deinem Steam-Client zu starten und den Prompt über das gewaltsame Töten der anderen Spielsitzung zu akzeptieren, ein solcher Fehler wird dann erwartet, passiert ein einziges Mal und wird keine Probleme verursachen. Wenn Sie jedoch lieber eine Reconnect Schleife in Ihren Protokollen mit konstanter `LoggedInElsewhere`sehen, , dies zeigt in der Regel an, dass entweder eine andere ASF-Instanz oder ein anderes Werkzeug für diese Sitzung kämpft. Das Ausführen des gleichen Kontos in mehr als einer ASF-Instanz wird nicht unterstützt, und wenn Sie andere Tools verwenden, die das Spiel in Ihrem Namen spielen, müssen Sie sie selbst mit ASF-Nutzung synchronisieren.

Da dieses Problem direkt mit laufenden Spielen verknüpft ist Es ist möglich, es auf der ASF-Seite zu vermeiden, indem sichergestellt wird, dass ASF nie irgendwelche Spiele spielen muss. Wer daran interessiert ist, würde **[`FarmingPausedByDefault`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#farmingpreferences)** zusammen mit leeren **[`CustomGamePlayedWhileIdle`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#customgameplayedwhileidle)** und **[`GamesPlayedWhileIdle`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration#gamesplayedwhileidle)</a>**, dann niemals das Modul fortsetzen, noch `spielen` die Spiele manuell. Dies könnte dazu beitragen, das Problem auf ASF-Seite zu vermeiden aber garantiert nichts - das Stoppen von widersprüchlichen Instanzen, Tools oder anderen Session-Spielen wird das für Sie tun.

Erwähnenswert ist auch, dass dies ein Zeichen für **[ein weiteres Problem](#asf-is-kicking-my-steam-client-session-while-im-playing--this-account-is-logged-on-another-pc)** sein kann, wenn die Verbindungsschleife ausschließlich mit deinem Steam Client und ASF stattfindet.

---

### `Konnte Abzeicheninformation nicht abfragen, wir versuchen es später erneut!`

Normalerweise bedeutet dies, dass Sie die Steam-Familienansicht (PIN) verwenden, um auf das Konto zuzugreifen, aber Sie haben trotzdem vergessen, es in der ASF-Konfiguration anzugeben. Sie müssen eine gültige PIN in die Bot-Konfigurationsvariable `SteamParentalCode` eingeben, sonst kann ASF nicht auf die meisten Webinhalte zugreifen und somit nicht richtig funktionieren. Gehen Sie zu **[Konfiguration](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** um mehr über `SteamParentalCode` zu erfahren.

Andere Gründe können temporäre Steam-Probleme, Netzwerkprobleme oder ähnliches sein. Wenn sich das Problem nach mehreren Stunden nicht beheben lässt und Sie sicher sind, dass Sie ASF richtig konfiguriert haben, können Sie uns gerne darüber informieren.

---

### ASF schlägt mit dem Fehler `Request failed after 5 tries` fehl!

Normalerweise bedeutet dies, dass Sie die Steam-Familienansicht (PIN) verwenden, um auf das Konto zuzugreifen, aber Sie haben trotzdem vergessen, es in der ASF-Konfiguration anzugeben. Sie müssen eine gültige PIN in die Bot-Konfigurationsvariable `SteamParentalCode` eingeben, sonst kann ASF nicht auf die meisten Webinhalte zugreifen und somit nicht richtig funktionieren. Gehen Sie zu **[Konfiguration](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration)** um mehr über `SteamParentalCode` zu erfahren.

Wenn die Eltern-PIN nicht der Grund dafür ist, dann ist dies ein häufiger Fehler, und Sie sollten dich daran gewöhnen, bedeutet das einfach, dass ASF eine Anfrage an das Steam-Netzwerk gesendet hat und keine gültige Antwort erhalten hat, 5 mal in Folge. Normalerweise bedeutet es, dass Steam entweder außer Betrieb ist oder einige Schwierigkeiten oder Wartungsarbeiten hat - ASF ist sich solcher Probleme bewusst und Sie sollten dir keine Sorgen um sie machen, es sei denn, sie passieren ständig für mehr als mehrere Stunden, und andere Benutzer haben keine derartigen Probleme.

Wie kann man überprüfen, ob Steam außer Betrieb ist? **[Steam Status](https://steamstat.us)** ist eine ausgezeichnete Quelle, um zu überprüfen, **ob** Steam in Betrieb sein sollte. Wenn Sie Fehler (insbesondere im Zusammenhang mit der Community oder der Web-API) bemerken, dann hat Steam Schwierigkeiten. Sie können entweder ASF in Ruhe lassen, sodass es die Aufgaben nach einer kurzen Auszeit erledigt, oder Sie beenden ASF und warten einfach selbst.

Das ist jedoch nicht immer der Fall, da Steam-Probleme in manchen Situationen möglicherweise nicht vom Steam-Status erkannt werden zum Beispiel passierte ein solcher Fall, als Valve HTTPS-Unterstützung für Steam Community 7. Juni 2016 - Zugriff auf **[SteamCommunity](https://steamcommunity.com)** durch HTTPS einen Fehler warf. Verlasse dich daher auch nicht blind auf den Steam Status, am besten überprüfe selbst, ob alles so funktioniert, wie es sollte.

Darüber hinaus beinhaltet Steam verschiedene Maßnahmen zur Ratenbegrenzung, die Ihre IP vorübergehend sperren, wenn Sie übermäßig viele Anfragen auf einmal stellst. ASF ist sich dessen bewusst und bietet dir in der Konfiguration mehrere verschiedene Beschränkungen an, die Sie nutzen sollten. Die Standardeinstellungen wurden auf Basis von **einer gesunden** Anzahl der Bots angepasst. Wenn Sie so viele verwendest, dass sogar Steam dir sagt, Sie sollst weggehen, dann optimierst Sie sie entweder, bis sie es dir nicht mehr sagen, oder Sie tust, was man dir sagt. Ich nehme an, dass der zweite Weg keine Option für Sie ist, also lese Sie bitte mehr zu diesem Thema und achten Sie besonders auf `WebLimiterDelay`, der eine allgemeine Beschränkung ist, der für alle Web-Anfragen gilt.

Es gibt keine „goldene Regel“, die für jeden funktioniert, denn Sperren werden stark von Faktoren Dritter beeinflusst, deshalb muss man selbst experimentieren und einen Wert finden, der für einen funktioniert. Sie können das auch ignorieren und einen Wert wie `10000` verwenden, was garantiert korrekt funktioniert, aber dann beschwere dich nicht, dass Ihr ASF auf alles innerhalb von 10 Sekunden reagiert und wie das Parsen von Abzeichen 5 Minuten dauert. Darüber hinaus Es ist durchaus möglich, dass kein Begrenzer irgendetwas tun wird, weil Sie so viele Bots haben, dass Sie **[Hard Limit](#how-many-bots-can-i-run-with-asf)** die oben erwähnt wurde. Es ist sogar möglich, dass Sie sich ohne Probleme im Steam-Netzwerk (Client) anmelden können, aber Steam Web (Webseite) sich schlicht weigert Ihnen zuzuhören, sollten Sie mehr als 100 Sitzungen gleichzeitig etabliert haben. ASF verlangt, dass sowohl das Steam-Netzwerk als auch das Steam-Web kooperativ sind. Wenn nur eines von beiden nicht funktioniert kann es zu Problemen kommen von denen Sie sich nicht erholen wirst.

Wenn nichts hilft und Sie keine Ahnung haben was kaputt ist, können Sie immer den `Debug`-Modus aktivieren und dir im ASF-Log selbst ansehen warum genau die Anfragen fehlschlagen. Zum Beispiel:

```text
InternalRequest() HEAD https://steamcommunity.com/my/edit/settings
InternalRequest() Forbidden <- HEAD https://steamcommunity.com/my/edit/settings
```

Siehst Sie das `Forbidden`? Das bedeutet, dass Sie vorübergehend für übermäßig viele Anfragen gesperrt wurdest, weil Sie `WebLimiterDelay` noch nicht richtig angepasst haben (vorausgesetzt, Sie bekommst den gleichen Fehlercode auch für alle anderen Anfragen). Es kann noch weitere Gründe geben, z. B. `InternalServerError`, `ServiceUnavailable` und Timeouts, die auf Steam Wartungsarbeiten und Probleme hinweisen. Sie können immer versuchen, den von ASF erwähnten Link selbst zu besuchen und zu überprüfen, ob er funktioniert - wenn nicht, dann weißt du, warum ASF auch nicht darauf zugreifen kann. Wenn dies der Fall ist und der gleiche Fehler nach ein oder zwei Tagen nicht verschwindet, könnte es sich lohnen, ihn zu untersuchen und zu melden.

Bevor Sie das tust, **sollten Sie sich vergewissern, dass der Fehler überhaupt einen Bericht wert ist**. Wenn es in diesem FAQ erwähnt wird, wie z.B. handelsbedingte Probleme, dann ist das nicht der Fall. Wenn es sich um ein temporäres Problem handelt, das ein- oder zweimal auftrat, insbesondere wenn Ihr Netzwerk instabil war oder Steam ausgefallen ist - dann ist das nicht der Fall. Wenn Sie jedoch in der Lage warst, Ihr Problem mehrmals hintereinander, über 2 Tage, zu reproduzieren, ASF sowie Ihre Maschine im Prozess neu zu starten und sicherzustellen, dass es hier keinen FAQ-Eintrag gibt, der dir hilft, es zu lösen, dann könnte es sich lohnen, nach ihm zu fragen.

---

### ASF scheint einzufrieren und gibt nichts auf der Konsole aus, bis ich eine Taste drücke!

Sie benutzen höchstwahrscheinlich Windows und Ihre Konsole hat den QuickEdit-Modus aktiviert. Lesen Sie **[diese](https://stackoverflow.com/questions/30418886/how-and-why-does-quickedit-mode-in-command-prompt-freeze-applications)</a>** Frage zum StackOverflow für technische Erklärung. Sie sollten den QuickEdit-Modus deaktivieren, indem Sie mit der rechten Maustaste auf das ASF-Konsolenfenster klickst, die Eigenschaften öffnest und das entsprechende Kontrollkästchen deaktivierst.

---

### ASF kann keine Handelsangebote akzeptieren oder versenden!

Offensichtliche Sache zuerst - neue Konten beginnen als begrenzt. Bis Sie das Konto freischaltest, indem Sie sein Guthaben lädst oder 5€ im Shop ausgibst, kann ASF weder Handelsangebote akzeptieren noch über dieses Konto versenden. In diesem Fall gibt ASF an, dass das Inventar leer ist, da jede Karte, die sich darin befindet, nicht handelbar ist.

Als nächstes verwenden Sie **[ASF 2FA](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Two-factor-authentication)**, Es ist möglich, dass ASF in der Tat akzeptiert/versandt Handel, aber Sie müssen ihn über Ihre E-Mail zu bestätigen. Ebenso musst du, wenn Sie die klassische 2FA verwendest, das Handelsangebot über Ihren Authentifikator bestätigen. Bestätigungen sind jetzt **obligatorisch**, also wenn Sie sie nicht selbst akzeptieren wollen, erwäge Ihren Authentifikator in ASF-2FA zu importieren.

Beachte auch, dass Sie nur mit Ihren Freunden und Personen mit bekanntem Handelslink handeln können. Sollten Sie versuchen, ein Handelsangebot *Bot ->Master* zu veranlassen (z. B. mit `loot`); dann müssen Sie entweder den Bot auf Ihrer Freundesliste haben oder Ihr `SteamTradeToken` in der Bot-Konfiguration angegeben. Stellen Sie sicher, dass der Code gültig ist – sonst ist das Senden von Handelsangebote nicht möglich. Vergewissern Sie sich, dass das Token gültig ist – andernfalls können Sie keinen Handel versenden.

Abschließend sollten Sie daran denken, dass neue Geräte eine 7-Tage-Handelssperre haben. Wenn Sie also gerade Ihr Konto zu ASF hinzugefügt haben, warte mindestens 7 Tage - alles sollte nach diesem Zeitraum funktionieren. Diese Einschränkung beinhaltet **sowohl** die Annahme von Handelsangeboten, als **auch** das Versenden von Handelsangeboten. Es wird nicht immer ausgelöst, und es gibt Leute, die sofort Handelsangebote senden und annehmen können. Die Mehrheit der Personen sind jedoch betroffen, und die Verriegelung **wird** passieren, auch wenn Sie Handelsangebote über Ihren Steam-Client auf der gleichen Maschine senden und annehmen können. Warte einfach geduldig, es gibt nichts, was Sie tun können, um es zu beschleunigen. Ebenso kann es sein, dass Sie eine ähnliche Sperre für das Entfernen/Ändern verschiedener sicherheitsrelevanter Einstellungen von Steam erhältst, wie z. B. 2FA, SteamGuard, Passwort, E-Mail und ähnliches. Im Allgemeinen sollten Sie überprüfen, ob Sie ein Handelsangebot von diesem Konto aus selbst versenden können. Wenn ja, dann ist es sehr wahrscheinlich, dass es sich um eine klassische 7-Tage-Sperre von einem neuen Gerät handelt.

Und schließlich, bedenke, dass ein Konto nur 5 ausstehende Handelsangebote zu einem anderen haben kann, sodass ASF keine Handelsangebote senden kann, wenn Sie bereits 5 (oder mehr) ausstehende Handelsangebote von diesem einen Bot haben. Dies ist selten ein Problem, aber es ist auch erwähnenswert, besonders wenn Sie ASF auf automatisches Senden von Handelsangeboten einstellst, aber Sie benutzen ASF-2FA nicht und haben vergessen, sie tatsächlich zu bestätigen.

Wenn nichts geholfen hat, können Sie jederzeit den `Debug` Modus aktivieren und selbst überprüfen, warum Anfragen fehlschlagen. Bitte bedenke, dass Steam die meiste Zeit Unsinn redet, und vorausgesetzt, dass der Grund keinen logischen Sinn ergibt oder sogar völlig falsch ist - wenn Sie sich entscheidest, diesen Grund zu interpretieren, stelle sicher, dass Sie ein angemessenes Wissen über Steam und seine Besonderheiten haben. Es ist auch durchaus üblich, dieses Problem ohne logischen Grund zu sehen, und die einzige vorgeschlagene Lösung in diesem Fall ist, das Konto erneut zu ASF hinzuzufügen (und wieder 7 Tage zu warten). Manchmal behebt sich dieses Problem auf *magische* Weise, genauso wie es auch kaputt geht. Allerdings ist es in der Regel nur entweder 7-Tage Handels-Sperre, temporäres Steam-Problem oder beides. Es ist am besten, ihm ein paar Tage vor der manuellen Überprüfung zu geben, was falsch ist, es sei denn, Sie haben den Drang, die wahre Ursache zu finden (und normalerweise wirst Sie gezwungen sein, trotzdem zu warten, weil Fehlermeldungen keinen Sinn ergeben und dir auch nicht im Geringsten helfen).

In jedem Fall kann ASF nur **versuchen**, eine ordnungsgemäße Anfrage an Steam zu senden, um das Handelsangebot anzunehmen/senden. Ob Steam diese Anfrage annimmt oder nicht, liegt außerhalb des Anwendungsbereichs von ASF, und ASF wird es nicht auf magische Weise zum Funktionieren bringen. Es gibt keinen Fehler im Zusammenhang mit dieser Funktion, und es gibt auch nichts zu verbessern, da die Logik außerhalb von ASF stattfindet. Deshalb, bitten Sie nicht um die Behebung von Dingen, die nicht kaputt sind, und fragen Sie auch nicht, warum ASF keine Handelsangebote annehmen oder senden kann – **Ich weiß es nicht, und ASF weiß es auch nicht**. Leben Sie damit, oder beheben Sie es selbst, wenn Sie es besser wissen.

---

### Warum muss ich bei der Anmeldung jedesmal den 2FA/SteamGuard-Code eingeben? / *Abgelaufener Anmeldeschlüssel entfernt*

ASF verwendet Anmeldeschlüssel (wenn Sie `UseLoginKeys` aktiviert haben), um die Anmeldeinformationen gültig zu halten, den gleichen Mechanismus, den Steam verwendet - 2FA/SteamGuard-Code ist nur einmal erforderlich. Aufgrund von Steam-Netzwerkproblemen und -Eigenarten ist es jedoch durchaus möglich, dass der Anmelde-Schlüssel nicht im Netzwerk gespeichert ist. Wir haben solche Probleme bereits nicht nur mit ASF, sondern auch mit dem normalen Steam-Client gesehen (eine Notwendigkeit, bei jedem Durchlauf Login + Passwort einzugeben, unabhängig von der Option „Angemeldet bleiben“) .

Sie könnten (falls vorhanden) `BotName.db` und `BotName.bin` des betroffenen Kontos entfernen und versuchen, ASF wieder mit Ihrem Konto zu verbinden, aber das ändert vermutlich nichts. Einige Benutzer haben berichtet, dass **[alle Geräte](https://store.steampowered.com/twofactor/manage)** auf Steamseite deautorisieren sollte, dass das Ändern des Passworts dasselbe tut. Dies sind jedoch nur Workarounds, die nicht einmal für die Arbeit garantiert sind. die echte ASF-basierte Lösung besteht darin, Ihren Authentifikator als **[ASF 2FA](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Two-factor-authentication)** zu importieren - auf diese Weise kann ASF automatisch Tokens generieren, wenn diese benötigt werden und Sie müssen diese nicht manuell eingeben. In der Regel löst sich das Problem nach einiger Zeit von selbst, so dass man es einfach abwarten kann. Natürlich können Sie auch Valve nach einer Lösung fragen, denn ich kann das Steam-Netzwerk nicht zwingen, unsere Login-Schlüssel zu akzeptieren.

Als Randbemerkung können Sie auch die Anmeldeschlüssel mit `UseLoginKeys` Konfigurationseigenschaft auf `false` deaktivieren, aber das wird das Problem nicht lösen, sondern nur den Fehler des ersten Anmeldeschlüssels überspringen. ASF ist sich des hier beschriebenen Problems bereits bewusst und wird versuchen, keine Anmeldeschlüssel zu verwenden, wenn es sich selbst alle Anmeldeinformationen zuschicken kann, sodass es nicht notwendig ist, `UseLoginKeys` manuell zu optimieren, wenn Sie alle Zugangsdaten zusammen mit ASF-2FA angeben können.

---

### Ich erhalte den Fehler: *Die Anmeldung bei Steam ist nicht möglich: `InvalidPassword` oder `RateLimitExceeded`*

Dieser Fehler kann vieles bedeuten, unter anderem auch:

- Ungültige Login/Passwort-Kombination (offensichtlich)
- Abgelaufener Anmeldeschlüssel, der von ASF für die Anmeldung verwendet wird
- Zu viele fehlgeschlagene Anmeldeversuche in kurzer Zeit (Anti-Bruteforce)
- Zu viele Anmeldeversuche in kurzer Zeit (Rate-Limiting/ Anfragelimit)
- Erfordernis eines Captcha zum Anmelden (sehr wahrscheinlich durch die beiden obigen Gründe verursacht)
- Alle anderen Gründe, die das Steam-Netzwerk daran hindern könnten, sich anzumelden

Im Falle von Anti-Bruteforce und Rate-Limiting wird das Problem nach einiger Zeit verschwinden, also warte einfach und versuche dich in der Zwischenzeit nicht anzumelden. Wenn Sie dieses Problem häufiger haben, ist es vielleicht ratsam, `LoginLimiterDelay` Konfigurationseigenschaft von ASF zu erhöhen. Übermäßige Programmneustarts und andere absichtliche/nicht absichtliche Anmeldeanforderungen werden bei diesem Problem definitiv nicht helfen, also vermeide es, wenn möglich.

Im Falle eines abgelaufenen Anmeldeschlüssels wird ASF den alten entfernen und beim nächsten Anmelden nach einem neuen fragen (was erfordert, dass Sie einen 2FA-Code setzt, wenn Ihr Konto 2FA-geschützt ist). Wenn Ihr Konto ASF-2FA verwendet, wird ein Code generiert und automatisch verwendet. Dies kann natürlich mit der Zeit geschehen, aber wenn Sie dieses Problem bei jedem Login erhalten, es ist möglich, dass Steam aus irgendeinem Grund beschlossen hat, unsere Login-Schlüssel zu ignorieren, wie im Fall **[oben](#why-do-i-have-to-put-2fasteamguard-code-on-each-login--removed-expired-login-key)** erwähnt. Sie können natürlich `UseLoginKeys` komplett deaktivieren, aber das löst das Problem nicht, sondern vermeidet nur, dass jedes mal abgelaufene Login Schlüssel entfernt werden müssen. Die wirkliche Lösung besteht darin, wie im Punkt oben erwähnt, ASF-2FA zu verwenden.

Und schlussendlich, wenn Sie eine falsche Kombination aus Login und Passwort verwendet haben, musst Sie dies natürlich korrigieren oder den Bot deaktivieren, der versucht, sich mit diesen Zugangsdaten zu verbinden. ASF kann nicht von selbst erraten, ob `InvalidPassword` ungültige Anmeldeinformationen bedeutet, oder einen der oben genannten Gründe, daher wird es weiter versuchen, bis es erfolgreich ist.

Bedenke, dass ASF über ein eigenes eingebautes System verfügt, um entsprechend auf Steam-Schrullen zu reagieren, irgendwann wird es sich verbinden und seine Arbeit wieder aufnehmen, daher ist es nicht erforderlich, etwas zu tun, wenn das Problem vorübergehend ist. Ein Neustart von ASF, um Probleme magisch zu beheben, wird die Situation nur verschlimmern (da der neue ASF den vorherigen ASF-Zustand nicht kennt, dass er sich nicht anmelden kann, und versucht, eine Verbindung herzustellen, anstatt zu warten), also sollten Sie das nicht tun, es sei denn, Sie weißt, was Sie tust.

Abschließend kann sich ASF, wie bei jeder Steam-Anfrage, nur **versuchen** mit den von Ihnen angegebenen Zugangsdaten anmelden. Ob diese Anforderung erfolgreich ist oder nicht, liegt außerhalb des Umfangs und der Logik von ASF - es gibt keinen Fehler, und in dieser Hinsicht kann nichts behoben oder verbessert werden.

---

### Ich kann keine Anmeldedaten eingeben, die ASF verlangt
### `System.InvalidOperationException: Schlüssel können nicht gelesen werden, wenn eine Anwendung keine Konsole hat oder wenn die Konsoleneingabe umgeleitet wurde`
### `System.IO.IOException: Input/output error`
### `RequestInput() input is invalid!`

Wenn dieser Fehler während der ASF-Eingabe auftrat (z. Sie können `GetUserInput()` im Stacktrace sehen, dann wird es durch Ihre Umgebung verursacht, die ASF das Lesen von Standardeingaben Ihrer Konsole verbietet. Das kann aus vielen Gründen passieren, aber der häufigste ist der Einsatz von ASF in der falschen Umgebung (z. im `systemd`, `nohup` oder `&` Hintergrund statt e. . `Bildschirm` unter Linux). Wenn ASF nicht auf die Standardeingabe zugreifen kann, wird dieser Fehler protokolliert und ASF kann Ihre Daten während der Ausführung nicht verwenden.

Normalerweise sollten Sie das obige Problem korrigieren, d.h. ASF den Zugriff auf die Standardeingabe erlauben, um die Details anzugeben. Wenn Sie jedoch **erwarten**, dass dies geschieht, dann **möchten** Sie ASF in einer eingabefreien Umgebung ausführen; daher sollten Sie ASF ausdrücklich sagen, dass dies der Fall ist, indem Sie den **[`Headless`](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Configuration-de-DE#headless)**-Modus entsprechend einstellen. Um für Sie ein sicheres Ausführen in eingabefreien Umgebungen zu gewährleisten, wird ASF damit angehalten, niemals nach weiteren Benutzereingaben zu fragen. Ausgewählte Eingabeaufforderungen können Sie in diesem Modus mit anderen Mitteln beantworten, z.B. in ASF-ui.

---

### `System.Net.Http.WinHttpException: A security error occurred`

Dieser Fehler tritt auf, wenn ASF keine sichere Verbindung mit dem angegebenen Server herstellen kann, fast ausschließlich wegen des Misstrauens gegen ein SSL-Zertifikat.

In fast allen Fällen wird dieser Fehler durch ein **falsches Datum/Uhrzeit auf Ihrer Maschine** verursacht. Jedes SSL-Zertifikat hat ein Ausstellungsdatum und ein Verfallsdatum. Wenn Ihr Datum ungültig ist und aus diesen beiden Grenzen entfernt ist, kann dem Zertifikat aufgrund einer möglichen **[MITM](https://en.wikipedia.org/wiki/Man-in-the-middle_attack)** Attacke nicht vertraut werden, und ASF weigert sich, eine Verbindung herzustellen.

Eine offensichtliche Lösung ist das Datum auf Ihrer Maschine entsprechend einzustellen. Es wird dringend empfohlen, eine automatische Datumssynchronisation zu verwenden, wie z.B. die unter Windows verfügbare native Synchronisation oder `ntpd` unter Linux.

Sobald Sie sich sicher sind, dass das Datum auf Ihrem Gerät korrekt ist und der Fehler nicht verschwinden will, dann könnten SSL-Zertifikate, denen Ihr System vertraut, veraltet oder ungültig sein. In diesem Fall sollten Sie sicherstellen, dass Ihre Maschine sichere Verbindungen herstellen kann, z. B. indem Sie über einen beliebigen Browser oder mit einem CLI-Tool wie `curl` überprüfst, ob Sie auf `https://github.com` zugreifen können. Wenn Sie bestätigt haben, dass dies richtig funktioniert, können Sie uns um Unterstützung bitten.

---

### `System.Threading.Tasks.TaskCanceledException: A task was canceled`

Diese Warnung bedeutet, dass Steam nicht innerhalb einer bestimmten Zeit auf die ASF-Anfrage geantwortet hat. Normalerweise wird dies durch Steam-Netzwerkproblemen verursacht und hat keine Auswirkung auf ASF. In manchen Fällen ist es das Gleiche, als wenn die Anfrage nach 5 Versuchen fehlschlägt. Die Meldung dieses Problems macht meistens keinen Sinn, da wir Steam nicht zwingen können, auf unsere Anfragen zu reagieren.

---

### `The type initializer for ’System.Security.Cryptography.CngKeyLite’ threw an exception`

Dieses Problem wird fast ausschließlich durch einem deaktivierten/gestoppten `CNG Key Isolation`-Windows-Dienst, die ASF Kernkryptografie-Funktionalität bietet, ohne dessen das Programm nicht ausführbar ist. Sie können dieses Problem beheben, indem Sie `services.msc` starten und sicherstellen, dass Windows den Dienst `CNG Key Isolation` nicht deaktiviert hat und derzeit ausgeführt wird.

---

### ASF wird von meinem AntiVirus als Schadsoftware erkannt! Was ist hier los?

**Stelle sicher, dass du ASF von einer vertrauenswürdigen Quelle heruntergeladen hast**. Die einzige offizielle und vertrauenswürdige Quelle ist **[ASF veröffentlicht](https://github.com/JustArchiNET/ArchiSteamFarm/releases/latest)** Seite auf GitHub (und dies ist auch die Quelle für ASF Auto-Updates) - **jede andere Quelle ist per Definition nicht vertrauenswürdig und kann Malware enthalten, die von anderen Leuten** hinzugefügt wurde - Sie sollten keinem anderen Downloadort vertrauen stellen Sie sicher, dass Ihre ASF immer von uns kommt.

Wenn Sie überprüft haben, dass ASF von einer vertrauenswürdigen Quelle heruntergeladen wurde, dann ist es höchstwahrscheinlich nur ein Fehlalarm. Das **ist in der Vergangenheit**passiert, **findet gerade**statt, und **wird in der Zukunft** stattfinden. Wenn Sie dir um die tatsächliche Sicherheit bei der Verwendung von ASF Sorgen machst, dann schlage ich vor, ASF mit vielen verschiedenen AVs nach der tatsächlichen Erkennungsrate zu scannen, zum Beispiel durch **[VirusTotal](https://www.virustotal.com)** (oder einem anderen Webdienst Ihrer Wahl).

Wenn die von dir verwendete AV-Software ASF fälschlicherweise als Schadsoftware erkennt, dann **ist es eine gute Idee, dieses Dateibeispiel an die Entwickler Ihrer AV-Software zu senden, damit sie es analysieren und Ihre Erkennungsmaschine verbessern können**, da sie offensichtlich nicht so gut funktioniert, wie Sie denkst. Es gibt kein Sicherheitsproblem im ASF-Code, und es gibt auch nichts zu beheben, da wir keine Schadsoftware verteilen, daher macht es auch keinen Sinn uns diese Fehlalarme zu melden. Wir empfehlen dringend, ASF-Beispiele für weitere Analysen wie oben beschrieben zu versenden, aber wenn Sie sich nicht darum kümmern möchtest, dann können Sie ASF immer zu den AV-Ausnahmen hinzufügen, Ihre AV-Software deaktivieren oder einfach ein andere verwenden. Leider sind wir es gewohnt, dass AV-Softwares dumm sind, da ab und zu einige AV-Softwares ASF als Virus erkennen, was normalerweise sehr kurz andauert und schnell von den Entwicklern ausgebessert wird, aber wie wir oben erwähnt haben - **es passierte**, **passiert** und **wird immer passieren**. ASF enthält keinen schädlichen Code, Sie können ASF-Code überprüfen und sogar selbst den Quellcode kompilieren. Wir sind keine Hacker die den ASF-Code verschleiern, um sich vor AV-Heuristiken und Fehlalarmen zu verstecken, also erwarte nicht von uns, dass wir reparieren, was nicht kaputt ist - es gibt keinen "Virus", den wir beseitigen können.