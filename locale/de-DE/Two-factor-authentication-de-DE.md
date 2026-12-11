# Zwei-Faktor-Authentifizierung (2FA)

Steam verfügt über ein System zur Zwei-Faktor-Authentifizierung, das bei verschiedenen Aktivitäten in Bezug auf das Konto zusätzliche Angaben erfordert. Sie können **[hier](https://help.steampowered.com/faqs/view/2E6E-A02C-5581-8904)** und **[hier](https://help.steampowered.com/faqs/view/34A1-EA3F-83ED-54AB)** mehr darüber lesen. Diese Seite befasst sich mit dem 2FA-System sowie unserer Lösung, die mit ihm integriert wird (ASF-2FA).

---

# ASF-Logik

Unabhängig davon, ob Sie ASF-2FA nutzen oder nicht, enthält ASF die entsprechende Logik und berücksichtigt auf Steam durch 2FA geschützte Konten vollständig. Es fragt Sie nach den erforderlichen Details, sobald diese benötigt werden (z. B. beim Anmelden). Während Sie diese Informationen auch manuell angeben können, setzen bestimmte ASF-Funktionen (wie `MatchActively`) voraus, dass ASF-2FA auf Ihrem Bot-Konto aktiv ist, wodurch immer dann, wenn es von ASF benötigt wird, automatisch auf 2FA-Abfragen geantwortet werden kann.

---

# ASF-2FA

ASF-2FA ist ein eingebautes Modul, das für die Bereitstellung von 2FA-Funktionen für den ASF-Prozess verantwortlich ist, wie dem Erzeugen von Codes und das Annehmen von Bestätigungen. Es kann entweder im eigenständigen Modus arbeiten oder indem die Daten Ihres bestehenden Authentifikators dupliziert werden (sodass Sie Ihren aktuellen Authentifikator und ASF-2FA gleichzeitig nutzen können).

Sie können überprüfen, ob Ihr Bot-Konto bereits ASF-2FA verwendet, indem Sie den **[Befehl](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Commands-de-DE)** `2fa` ausführen. Ohne die Installation von ASF-2FA sind alle standardmäßigen `2fa`-Befehle funktionslos, was bedeutet, dass Ihr Bot nicht für erweiterte ASF-Funktionen zur Verfügung steht, die ein aktives Modul voraussetzen.

---

# Empfehlungen

Wir bieten Ihnen eine Vielzahl an Möglichkeiten, ASF 2FA operativ zu behandeln. Unsere Empfehlungen basieren auf Ihrer aktuellen Situation:

- Wenn Sie bereits eine inoffizielle Drittanbieter-App verwenden, mit der sich die 2FA-Daten problemlos auslesen lassen, **[importieren](#import)** Sie diese einfach in ASF.
- Wenn Sie die offizielle App verwenden und Sie nichts dagegen haben, Ihre 2FA-Anmeldeinformationen zurückzusetzen; dann ist der beste Weg, 2FA zu deaktivieren, dann **[](#erstellung)** neue 2FA-Anmeldedaten unter Verwendung des **[gemeinsamen Authentifikators](#gemeinsamer-authentifikator)**, mit der Sie die offizielle App und ASF-2FA verwenden können. Diese Methode **erfordert weder Root-Rechte** noch einen Jailbreak oder fortgeschrittene Kenntnisse – es genügt, den hier aufgeführten Anweisungen zu folgen – und ist für dieses Szenario wohl die bessere Wahl.
- Wenn Sie die offizielle App verwenden und Ihre 2FA-Anmeldeinformationen nicht neu erstellen möchten, sind Ihre Optionen sehr begrenzt; typischerweise benötigen Sie *root* und zusätzliches Experimentieren, um diese Details **[zu importieren](#importieren)**, und sogar mit diesem könnte es unmöglich sein.
- Wenn Sie noch keine 2FA nutzen und Ihnen das egal ist, empfehlen wir Ihnen, ASF-2FA mit einem **[eigenständigen Authentifikator](#standalone-authenticator)** oder einem **[gemeinsamen Authentifikator](#joint-authenticator)** zusammen mit der offiziellen App zu verwenden (wie oben beschrieben).

Im Folgenden diskutieren wir alle möglichen Optionen und bekannte Methoden.

---

## Erstellung

ASF enthält eine offizielle `MobileAuthenticator`-**[Erweiterung](https://github.com/JustArchiNET/ArchiSteamFarm/wiki/Plugins)**, die ASF-2FA um zusätzliche Funktionen erweitert und es Ihnen ermöglicht, einen komplett neuen 2FA-Authentifikator zu verknüpfen. Dies kann hilfreich sein, wenn Sie nicht bereit oder in der Lage sind, andere Tools zu verwenden und es keine Einwände gibt, dass ASF-2FA Ihr (möglicherweise einziger) Hauptauthentifikator sein wird. Der Erstellungsprozess kommt auch beim Verfahren mit gemeinsamem Authentifikator zum Einsatz – in diesem Szenario kann Ihr Authentifikator natürlich an zwei Orten zugleich koexistieren: Beide generieren dieselben Codes und können dieselben Bestätigungsanfragen annehmen.

### Gemeinsame Schritte für beide Szenarien

Unabhängig davon, ob Sie ASF als eigenständigen oder gemeinsamen Authentifikator nutzen möchten, müssen Sie diese Initialisierungsschritte durchführen:

1. Erstellen Sie einen ASF-Bot für das Zielkonto, starten Sie ihn und melden Sie sich an (was Sie wahrscheinlich bereits getan haben).
2. Weisen Sie dem Konto **[hier](https://store.steampowered.com/phone/manage)** eine funktionierende und aktive Telefonnummer zu, die vom Bot verwendet werden soll. Dadurch können Sie den SMS-Code empfangen und bei Bedarf eine Kontowiederherstellung durchführen. Dieser Schritt ist nicht in jedem Szenario verpflichtend, allerdings empfehlen wir ihn, es sei denn, Sie wissen genau, was Sie tun.
3. Stellen Sie sicher, dass Sie 2FA bisher nicht für Ihr Konto verwenden; deaktivieren Sie es zuerst, falls doch. Dadurch **wird** Ihr Konto vorübergehend mit einer Handelssperre belegt – daran führt kein Weg vorbei, nur der **[Import](#import)**-Vorgang kann diese umgehen.
4. Führen Sie den Befehl `2fainit [Bot]` aus, indem Sie `[Bot]` durch den Namen Ihres Bots ersetzen.

Vorausgesetzt, Sie haben eine positive Rückmeldung erhalten, sind die folgenden beiden Dinge passiert:

- Eine neue Datei `<Bot>.maFile.PENDING` wurde von ASF in Ihrem `Konfigurations`-Verzeichnis generiert.
- SMS wurde von Steam an die Telefonnummer gesendet, die Sie für das oben genannte Konto zugewiesen haben. Wenn Sie keine Telefonnummer angegeben haben, wurde stattdessen eine E-Mail an die E-Mail-Adresse des Kontos gesendet.

Die Authentifikator-Details sind noch nicht betriebsbereit, allerdings können Sie die erzeugte Datei überprüfen, wenn Sie möchten. Wenn Sie auf Nummer sicher gehen möchten, können Sie sich beispielsweise schon jetzt den Widerrufscode notieren. Die weiteren Schritte richten sich nach Ihrem gewählten Szenario.

### Eigenständiger Authentifikator

Wenn Sie ASF als Ihren Haupt-Authentifikator (oder sogar als einzigen Authentifikator) verwenden möchten, müssen Sie jetzt den letzten Schritt zur Fertigstellung durchführen:

5. Führt den Befehl `2fafinalize [Bot] <ActivationCode>` aus; ersetzt `[Bot]` mit dem Namen Ihres Bots und `<ActivationCode>` mit dem Code, den Sie im vorherigen Schritt per SMS oder E-Mail erhalten haben.

### Gemeinsamer Authentifikator

Wenn Sie denselben Authentifikator sowohl in ASF als auch in der offiziellen Steam-Mobile-App verwenden möchten, müssen Sie nun die nächsten, etwas kniffligeren Schritte ausführen:

5. **Ignorieren** Sie den SMS- oder E-Mail-Code, den Sie im vorherigen Schritt erhalten haben.
6. Installieren Sie die mobilen Steam App, falls sie bisher nicht installiert ist, und öffnen Sie diese. Navigieren Sie zur Registerkarte „Steam Guard“ und fügen Sie einen neuen Authentifikator hinzu, indem Sie den Anweisungen der App folgen.
7. Nachdem Ihr Authentifikator in der mobilen App hinzugefügt wurde und funktioniert, kehren Sie zu ASF zurück. Anstelle einer Finalisierung müssen wir ASF nun lediglich mitteilen, dass die mobile App unsere zuvor generierten Daten bereits aktiviert hat:
 - Warten Sie, bis der nächste 2FA-Code in der Steam-Mobile-App angezeigt wird, und verwenden Sie den Befehl `2fafinalized [Bot] <2FACodeFromApp>`, wobei Sie `[Bot]` durch den Namen Ihres Bots und `<2FACodeFromApp>` durch den Code ersetzen, den Sie aktuell in der Steam-Mobile-App sehen – also denselben Code, den Sie auch für die Anmeldung bei Steam verwenden würden (**NICHT** den Code, den Sie bereits für die Aktivierung genutzt haben). Wenn der von ASF generierte Code und der von Ihnen eingegebene Code übereinstimmen, geht ASF davon aus, dass ein Authentifikator korrekt hinzugefügt wurde, und fährt mit dem Importieren Ihres neu erstellten Authentifikators fort.
 - Wir empfehlen dringend, die vorherige Schritte zu befolgen, um sicherzustellen, dass Ihre Anmeldedaten gültig sind. Wenn Sie jedoch nicht überprüfen möchten (oder können), ob Codes identisch sind und Sie wissen, was Sie tun; dann können Sie stattdessen den Befehl `2fafinalizedforce [Bot]` verwenden (`[Bot]` mit dem Namen Ihres Bots ersetzen). ASF geht davon aus, dass der Authentifikator korrekt eingefügt und Sie nun mit dem Import Ihres neuen Authentifikators beginnen werden. Beachten Sie, dass ASF in diesem Modus nicht überprüfen kann, ob die Codes übereinstimmen – was bedeutet, dass Sie unter Umständen ungültige (nicht aktivierte) Zugangsdaten importieren können.

### Nach Abschluss

Sofern alles einwandfrei funktioniert hat, wurde die zuvor erzeugte `<Bot>.maFile.PENDING`-Datei in `<Bot>.maFile.NEW` umbenannt. Dies zeigt an, dass Ihre 2FA-Zugangsdaten nun gültig und aktiv sind. Wir empfehlen Ihnen, diese Datei aus dem Verzeichnis `config` zu verschieben und **an einem sicheren Ort aufzubewahren**. Darüber hinaus empfehlen wir Ihnen, falls Sie sich für die Verwendung eines eigenständigen Authentifikators entschieden haben, die Datei in einem Editor Ihrer Wahl zu öffnen und den `revocation_code` zu notieren – damit können Sie, wie der Name schon sagt, den Authentifikator widerrufen, falls Sie ihn verlieren. Bei der Methode gemeinsamer Authentifikator sollten Sie das bereits in der Steam-App erledigt haben, Sie können diesen Schritt hier aber gerne nochmal wiederholen, sollte Sie dies wünschen.

Was technische Details betrifft, enthält die erstellte `maFile` alle Daten, die wir beim Verknüpfen des Authentifikators vom Steam-Server erhalten haben, und zusätzlich das Feld `device_id`, das möglicherweise für andere Authentifikatoren (Drittanbieter) benötigt wird, falls Sie sich jemals entscheiden, diese `maFile` dort zu importieren.

ASF importiert automatisch Ihren Authentifikator. Sobald die Prozedur abgeschlossen ist, sollten `2fa` und andere verwandte Befehle nun für das Bot-Konto funktionieren, mit dem Sie den Authentifikator verbunden haben. Wir empfehlen Ihnen, dies zu überprüfen.

---

## Importieren

Der Import erfordert bereits einen verknüpften und funktionsfähigen Authentifikator, der von ASF unterstüzt wird. Wir bieten Anleitungen für verschiedene offizielle und inoffizielle 2FA-Quellen – zusätzlich zur manuellen Methode, bei der Sie die erforderlichen Zugangsdaten selbst angeben können. Bitte beachten Sie, dass diese Anleitungen **nur** verwendet werden sollten, wenn Sie die jeweilige Lösung bereits nutzen – da dieser Vorgang Anwendungen und Tools von Drittanbietern umfasst, **raten wir von deren Verwendung ab** und erwähnen ihn ausschließlich für Personen, die sich bereits für deren Nutzung entschieden haben und die erzeugten Daten in ASF-2FA importieren möchten.

Im Allgemeinen besteht der Importvorgang darin, die `maFile` im passenden Format in das `config`-Verzeichnis von ASF abzulegen, woraufhin ASF diese Datei einliest und aus Sicherheitsgründen automatisch entfernt.

Alle folgenden Anleitungen setzen voraus, dass Sie bereits einen **funktionsfähigen und betriebsbereiten** Authentifikator nutzen, der mit dem jeweiligen Tool bzw. der jeweiligen Anwendung verwendet wird. ASF-2FA wird nicht ordnungsgemäß funktionieren, wenn Sie ungültige Daten importieren. Stellen Sie daher sicher, dass Ihr Authentifikator ordnungsgemäß funktioniert, bevor Sie versuchen, ihn zu importieren. Dazu gehört auch das Testen und Überprüfen, ob die folgenden Authentifikator-Funktionen ordnungsgemäß funktionieren:
- Sie können Codes erzeugen, die vom Steam-Netzwerk akzeptiert werden (Sie können sich mit ihnen anmelden)
- Sie können Bestätigungen abrufen und diese kommen auf Ihrem mobilen Authentifikator an
- Sie können auf diese Bestätigungen reagieren, und sie werden vom Steam-Netzwerk ordnungsgemäß als bestätigt bzw. abgelehnt erkannt

Stellen Sie sicher, dass Ihr Authentifikator funktioniert, indem Sie prüfen, ob die oben genannten Aktionen funktionieren – falls nicht, werden sie auch in ASF nicht funktionieren.

### Android-Handy

Im Allgemeinen benötigen Sie für den Import des Authentifikators von Ihrem Android-Smartphone **[Root](https://en.wikipedia.org/wiki/Rooting_(Android_OS))**-Zugriff. Die folgenden Anleitungen setzen recht fundierte Kenntnisse im Bereich Android-Modding voraus – wir werden hier definitiv nicht jeden einzelnen Schritt erklären. Besuchen Sie **[XDA](https://xdaforums.com)** und weitere Quellen für zusätzliche Informationen bzw. Hilfe zu den folgenden Schritten.

**Derzeit ist keine bekannte, bestätigte Extraktionsmethode verfügbar, die weiterhin funktioniert. Sie können versuchen, die folgenden Schritte dennoch zu befolgen, z. B. mit einer veralteten Version der Anwendung – wir garantieren jedoch nicht, dass es ordnungsgemäß funktioniert. Ziehen Sie stattdessen die Verwendung der Methode mit dem gemeinsamen Authentifikator in Betracht.**

<details>
  <summary>Archivierungsanweisungen</summary>

Unter der Voraussetzung, dass die offizielle **[Steam-App](https://play.google.com/store/apps/details?id=com.valvesoftware.android.steam.community)** bei Ihnen einwandfrei funktioniert und einsatzbereit ist (für das Folgende ist ein Rooting Ihres Geräts erforderlich):

- Installieren Sie **[Magisk](https://topjohnwu.github.io/Magisk/install.html)** und aktivieren Sie Zygisk in den Einstellungen.
- Installieren Sie **[LSPosed](https://github.com/LSPosed/LSPosed?tab=readme-ov-file#install)** (für Zygisk) und stellen Sie sicher, dass es funktioniert.
- Installieren Sie das LSPosed-Modul **[SteamGuardDump](https://github.com/YifePlayte/SteamGuardDump/releases/latest)** oder **[SteamGuardExtractor](https://github.com/hax0r31337/SteamGuardExtractor?tab=readme-ov-file#usage)** und aktivieren Sie es in den LSPosed-Einstellungen.
- Erzwingen Sie das Beenden der Steam-App und öffnen Sie sie anschließend erneut – die Steam-Guard-Details sollten nun zum Kopieren in die Zwischenablage verfügbar sein.

Nachdem Sie die erforderlichen Details erfolgreich extrahiert haben, deaktivieren Sie das Modul, um das automatische Kopieren bei jedem Start zu verhindern, und kopieren Sie anschließend die Werte von `shared_secret` und `identity_secret` des Accounts, den Sie zu ASF-2FA hinzufügen möchten, in eine neue Textdatei mit der folgenden Struktur:

```json
{
  "shared_secret": "STRING",
  "identity_secret": "STRING"
}
```

Ersetzen Sie jeden `STRING` Wert durch einen passenden privaten Schlüssel aus den extrahierten Details. Benennen Sie die Datei in `BotName.maFile` um, wobei `BotName` der Name Ihres Bots ist, zu dem Sie ASF-2FA hinzufügen und legen Sie es in ASF’s Verzeichnis `config` ab, wenn Sie es bislang nicht getan haben.

Starten Sie ASF, wodurch Ihre Datei erkannt und importiert werden sollte. Unter der Voraussetzung, dass Sie die richtige Datei mit gültigen geheimen Schlüsseln importiert haben, sollte alles ordnungsgemäß funktionieren – was Sie mithilfe der `2fa`-Befehle überprüfen können. Falls Sie einen Fehler gemacht haben, können Sie `Bot.db` jederzeit entfernen und bei Bedarf neu beginnen.

</details>

### SteamDesktopAuthenticator (SDA)

Wenn Sie Ihren Authentifikator bereits in SDA nutzen, dann sollten Sie die Datei `steamID.maFile` im Ordner `maFiles` beachten. Vergewissern Sie sich, dass `maFile` in unverschlüsselter Form vorliegt, da ASF diese SDA-Dateien nicht entschlüsseln kann – unverschlüsselte Dateiinhalte sollten mit dem Zeichen `{` beginnen und endet mit `}`. Falls notwendig, können Sie die Verschlüsselung zuerst aus den SDA-Einstellungen entfernen und im Anschluss erneut aktivieren, sobald Sie fertig sind. Sobald die Datei in unverschlüsselter Form vorliegt, kopieren Sie sie in das ASF-Verzeichnis `config`.

Sie sollten nun `steamID.maFile` in `BotName.maFile` im ASF-Konfigurationsverzeichnis umbenennen, wobei `BotName` der Name Ihres Bots darstellt, den Sie ASF-2FA hinzufügen. Alternativ können Sie es so lassen wie es ist; ASF wird es dann nach dem Einloggen automatisch auswählen. Die Umbenennung der Datei erlaubt ASF die Verwendung der ASF-2FA vor dem Einloggen. Falls Sie dies unterlassen, dann kann die Datei erst ausgewählt werden, sobald ASF sich erfolgreich einloggt hat (da ASF `steamID` Ihres Kontos nicht kennt, bevor Sie sich tatsächlich anmelden).

Starten Sie ASF, wodurch Ihre Datei erkannt und importiert werden sollte. Unter der Voraussetzung, dass Sie die richtige Datei mit gültigen geheimen Schlüsseln importiert haben, sollte alles ordnungsgemäß funktionieren – was Sie mithilfe der `2fa`-Befehle überprüfen können. Falls Ihnen ein Fehler unterlaufen ist, können Sie `Bot.db` jederzeit entfernen und bei Bedarf von vorne beginnen.

### WinAuth

Erstellen Sie zunächst eine neue, leere `BotName.maFile`-Datei im ASF-Konfigurationsverzeichnis, wobei `BotName` der Name Ihres Bot darstellt, dem Sie ASF-2FA hinzufügen. Falls Sie einen falschen Namen angeben, wird dieser nicht von ASF ausgewählt.

Nun starten Sie WinAuth wie gewohnt. Nach einem Rechtsklick auf das Steam-Symbol wählen Sie *»Show SteamGuard and Recovery Code«*. Dann setzen Sie einen Haken bei *»Allow copy«*. Ihnen sollte die JSON-Struktur am unteren Rand des Fensters vertraut vorkommen – beginnend mit `{`. Kopieren Sie den gesamten Text in die Datei `BotName.maFile`, die Sie im vorherigen Schritt erstellt haben.

Starten Sie ASF, wodurch Ihre Datei erkannt und importiert werden sollte. Unter der Voraussetzung, dass Sie die richtige Datei mit gültigen geheimen Schlüsseln importiert haben, sollte alles ordnungsgemäß funktionieren – was Sie mithilfe der `2fa`-Befehle überprüfen können. Falls Ihnen ein Fehler unterlaufen ist, können Sie `Bot.db` jederzeit entfernen und bei Bedarf von vorne beginnen.

### Manuell

Wenn Sie ein fortgeschrittener Benutzer sind, können Sie die maFile-Datei auch manuell generieren. Dies kann in solchen Fällen verwendet werden, wenn Sie den Authentifikator aus anderen, als den oben erläuterten Quellen, importieren möchten. Es sollte eine **[gültige JSON-Struktur](https://jsonlint.com)** aufweisen:

```json
{
  "shared_secret": "STRING",
  "identity_secret": "STRING"
}
```

Standard-Authentifikatordaten beinhalten mehr Felder – sie werden von ASF beim Import völlig ignoriert, da sie nicht benötigt werden. Sie müssen diese nicht entfernen – ASF erfordert lediglich gültiges JSON mit den 2 oben beschriebenen Pflichtfeldern und ignoriert zusätzliche Felder (falls vorhanden). Natürlich müssen Sie im obigen Beispiel `STRING` Platzhalter durch gültige Werte für Ihr Konto ersetzen. Jede `STRING` sollte eine base64 kodierte Darstellung von Bytes sein, aus denen der entsprechende private Schlüssel besteht.

---

## FAQ (häufig gestellte Fragen)

### Wie nutzt ASF das 2FA-Modul?

Wenn ASF-2FA verfügbar ist, wird ASF es für die automatische Bestätigung von Handelsangeboten verwenden, die von ASF gesendet oder akzeptiert werden. Es wird auch in der Lage sein, automatisch 2FA-Codes zu generieren, z. B. um sich anzumelden. Überdies ermöglicht ASF-2FA auch die Verwendung von `2fa`-Befehlen.

### Wie kann ich einen 2FA-Code erhalten?

Sie benötigen einen 2FA-Code, um auf das 2FA-geschützte Konto zuzugreifen, das auch jedes Konto mit ASF-2FA einbezieht. Wenn Sie sich für den eigenständigen Authentifikator entschieden haben, sollten Sie den Befehl `2fa <BotNames>` verwenden, um einen temporären Code für die angegebenen Bot-Instanzen zu generieren. In allen anderen Szenarien empfehlen wir, den ursprünglichen Authentifikator zu verwenden, den Sie bereits genutzt haben, obwohl Sie auch den Befehl verwenden können, falls dies für Sie bequemer ist.

### Kann ich nach dem Import zu ASF-2FA meinen Original-Authentifikator verwenden?

Ja, Ihr Original-Authentifikator bleibt funktionsfähig und Sie können ihn zusammen mit ASF-2FA verwenden. Bedenken Sie jedoch, dass wenn Sie ihn auf irgendeine Weise ungültig machen, die verknüpften ASF-2FA-Anmeldedaten ebenfalls nicht mehr gültig sind.

### Wie entferne ich ASF-2FA?

Stoppen Sie einfach ASF und entfernen Sie die zugehörige Datei `BotName.db` des Bots mit der verlinkten ASF-2FA, die Sie entfernen möchten. Diese Option entfernt die mit ASF verknüpfte importierte 2FA, macht Ihren Authentifikator jedoch NICHT ungültig (hebt die Verknüpfung nicht auf). Wenn Sie stattdessen Ihren Authentifikator ungültig machen möchten, sollten Sie ihn (zuerst) aus ASF entfernen und anschließend in dem ursprünglichen Authentifikator Ihrer Wahl entkoppeln. Wenn Sie das aus irgendeinem Grund nicht tun können, zum Beispiel weil Sie ASF-2FA im eigenständigen Modus verwenden, nutzen Sie stattdessen den Widerrufscode, den Sie während der Einrichtung erhalten haben, auf der Steam-Website. Es ist nicht möglich, Ihren Authentifikator über ASF ungültig zu machen.

### Ich habe den Authentifikator in einer Drittanbieter-App verknüpft und ihn anschließend in ASF importiert. Kann ich ihn jetzt wieder auf meinem Telefon verknüpfen?

**Nein**. Dadurch werden die zuvor importierten Anmeldedaten ungültig und Ihre ASF-2FA funktioniert nicht mehr (da Codes generiert werden, die Steam nicht mehr akzeptiert). Entscheiden Sie zunächst, wo sich Ihr ursprünglicher oder Drittanbieter-Authentifikator befinden soll, und importieren Sie ihn anschließend als ASF-2FA.

### Ich verwende den gemeinsamen Authentifikator – kann ich meine App auf ein anderes Telefon übertragen?

**Nein**. Was Steam als „Verschieben“ oder „Übertragen“ des Authentifikators bezeichnet, entspricht in Wirklichkeit dem Deaktivieren des alten und dem Zuweisen eines neuen Authentifikators in einem Schritt. Dadurch können Sie beispielsweise eine übermäßig lange Wartezeit umgehen, verglichen mit der getrennten Durchführung dieser beiden Schritte. Für ASF werden dadurch jedoch die zuvor generierten Anmeldedaten ungültig, wodurch das gesamte ASF-2FA-Modul funktionsunfähig wird.

Der empfohlene Weg besteht darin, den Authentifikator auf dem alten Telefon vollständig zu entfernen und auf dem neuen Telefon erneut die Methode für den gemeinsamen Authentifikator zu verwenden. Wenn Sie Ihren Authentifikator bereits verschoben haben, sind die alten ASF-2FA-Anmeldedaten bereits ungültig – Sie müssen jetzt also nur noch den „verschobenen“ Authentifikator entfernen und erneut über die Methode für den gemeinsamen Authentifikator einen neuen verknüpfen.

### Ist die Verwendung von ASF-2FA besser als ein Drittanbieter-Authentifikator, der auf das Annehmen aller Bestätigungen eingestellt ist?

**Ja**, auf unterschiedlicher Weise. Die erste und wichtigste – die Verwendung von ASF-2FA erhöht **erheblich** Ihre Sicherheit, da das ASF-2FA-Modul sicherstellt, dass ASF nur automatisch seine eigenen Bestätigungen akzeptiert; sodass, wenngleich der Angreifer ein schädliches Handelsangebot sendet, ASF-2FA dieses Handelsangebot **nicht** akzeptiert, da er nicht von ASF generiert wurde. Zusätzlich zum Sicherheitsaspekt bringt die Verwendung von ASF-2FA auch Leistungs-/Optimierungsvorteile, da ASF-2FA Bestätigungen sofort nach ihrer Generierung abruft und annimmt – und nur dann –, im Gegensatz zum ineffizienten Polling von Bestätigungen alle X Minuten, wie es andere Lösungen machen. Es gibt keinen Grund, gegenüber ASF-2FA einen Drittanbieter-Authentifikator zu verwenden, wenn Sie planen, von ASF generierte Bestätigungen zu automatisieren – genau dafür ist ASF-2FA da, und die Verwendung steht nicht im Konflikt damit, dass Sie alles andere in einem Authentifikator Ihrer Wahl bestätigen. Wir empfehlen dringend, ASF-2FA für die gesamte ASF-Aktivität zu verwenden.