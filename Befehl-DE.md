# [Legion Killfeeds Schrägstrichbefehle](https://killfeed.co/commands)
![Legion Killfeed is rated the best](https://i.ibb.co/VYG3WVvg/Legion-Best.png)

### Besitzer
| Befehl | Beschreibung |
|---------|-------------|
| `/reset stats player` | Löscht die Statistiken eines Spielers. [WARNUNG: Dies kann nicht rückgängig gemacht werden!!!]|
| `/reset stats server` | Löscht die Statistiken eines Servers. [WARNUNG: Dies kann nicht rückgängig gemacht werden!!!]|

### Setup
| Befehl | Beschreibung |
|---------|-------------|
| `/setup token` | Server mit einem Nitrado-Token hinzufügen (NUR TOKEN-BENUTZER)|
| `/setup channels` | Automatisches Setup (Kanalerstellung + Kanalberechtigungen) erforderlich, um Killfeed zu aktivieren (NUR TOKEN-BENUTZER)|
| `/setup activate` | Killfeed-Prozess wieder einschalten, wenn er aus irgendeinem Grund vom Bot ausgeschaltet wurde. (NUR TOKEN-BENUTZER)|
| `/set discord` | Discord-Server zuweisen (NUR TOKEN-BENUTZER)|

### Zusätzliche Einstellungen
| Befehl | Beschreibung |
|---------|-------------|
| `/settings channels assign` | Feed dem Kanal zuweisen (Admin+)|
| `/settings channels create` | Einen Kanal aus der Liste der Kanäle für Ihren ausgewählten Server hinzufügen (Admin+)|
| `/settings flag_logs` | Build-Protokolle in separatem Kanal kennzeichnen (Admin)|
| `/legion autostart` | Server automatisch neu starten, wenn er für 10 Minuten angehalten wurde|

### Admin
| Befehl | Beschreibung |
|---------|-------------|
| `/admin tracker` | Befehlsverwendung verfolgen|

### Einstellungen für Killfeed (Admin)
| Befehl | Beschreibung |
|---------|-------------|
| `/settings view` | Einstellungen Ihres Servers in der Datenbank von Legion anzeigen.|
| `/settings admin roles` | Killfeed-Berechtigung einer Discord-Rolle aus einer Liste von Berechtigungen hinzufügen (Admin)|
| `/settings linked role` | Rolle, die Mitgliedern zugewiesen wird, wenn sie ihre Konten verknüpfen|
| `/settings feeds clean` | Bereinigungsnachrichten für Status, Heatmaps, Bestenlisten aktivieren/deaktivieren|
| `/settings economy` | Alle Wirtschaftseinstellungen außer Kopfgelder|
| `/settings bounty` | Weisen Sie Ihrem Server den Standard-Kopfgeldbetrag zu (erforderlich, um den Kopfgeldkanal zu aktivieren)|
| `/settings plon` | Aktivieren/Deaktivieren der Verwendung des Befehls `/plon` durch Spieler|
| `/settings set_plon_prefix` | Ändern Sie das Präfix in die Anzahl der Online-Sprachkanäle des Spielers|
| `/logs autofeed` | Weisen Sie den Kanal für den automatischen Download von Protokollen zu|

### Styling
| Befehl | Beschreibung |
|---------|----------|
| `/legion colors view` | Sehen Sie, welche Farben für Einbettungen verfügbar sind|
| `/legion colors assign` | Weisen Sie eine Einbettungsfarbe zu, die auf Einbettungen angezeigt werden soll, wenn keine vordefinierte Einbettungsfarbe vorhanden ist|
| `/settings add logo` | Fügen Sie über eine URL ein Logo für einen ausgewählten Server hinzu oder entfernen Sie es, das auf Einbettungen angezeigt werden soll, wenn ein freier Bildplatz verfügbar ist|
| `/settings locations` | Standorteinstellungen für mehrere Feeds *viele Optionen* (Admin)|

### Umbenennungsoptionen (Admin)
| Befehl | Beschreibung |
|---------|-------------|
| `/settings rename` | Ändere den Servernamen im Killfeed|
| `/server details edit` | Ändere den Servernamen/die Beschreibung|
| `/server details view` | Zeige Servernamen und -beschreibung + weitere Details an|

### Planer (Nur Schaden funktioniert)
| Befehl | Beschreibung |
|---------|-------------|
| `/schedule server restarts` | Plane automatische Serverneustarts per Bot. (In Bearbeitung)|
| `/schedule damage cancel` | Bricht den automatischen Basisschadensplaner ab (Admin)|
| `/schedule damage enabled` | Stelle Tag, Uhrzeit und Zeitzone für die Aktivierung des Basisschadens ein (Admin)|
| `/schedule damage disabled` | Stelle Tag, Uhrzeit und Zeitzone für die Deaktivierung des Basisschadens ein (Admin)|

### Automatisches Sperren der gesamten Karte
| Befehl | Beschreibung |
|---------|-------------|
| `/settings mode autoban` | Automatische Sperre bei Tötung, Automatische Sperre bei Tod, Keine automatische Sperre (Admin)|
| `/settings mode ignore` | Gamertags, die töten dürfen, wenn die automatische Sperre aktiviert ist (Moderator)|

### Trader/Shoppi (Trader + Moderator + Admin + Gründer + Besitzer) (GERADE FEHLERHAFT)
| Befehl | Beschreibung |
|---------|-------------|
| `/shoppi admin location` | Trader-Standort für das Erscheinen von Gegenständen festlegen oder deaktivieren, um überall zuzulassen|
| `/shoppi admin status` | Shoppi-Status, ausstehende Bestellungen usw. anzeigen|
| `/shoppi config start` | Sendet Konfigurationsdateien für Trader, die in Kürze verfügbar sind|
| `/shoppi config setup` | Konfiguration einrichten (erfordert Datei) und Kanäle für Trader zuweisen|
| `/shoppi config colour` | Farbe der Einbettungen festlegen|
| `/shoppi config restarts` | Zeit zwischen Neustarts festlegen und festlegen, ob der Bot neu gestartet wird oder nicht|

### Bearbeiten der Datei Types.xml
| Befehl | Beschreibung |
|---------|-------------|
| `/types local validate` | Lokale XML-Datei validieren (lokale Datei, nicht auf dem Server)|
| `/types local boost` | Alle Nominal- und Minwerte massenweise auf den Betrag 'x' erhöhen, z. B. von 100 auf 1000 erhöhen (lokale Datei, nicht auf dem Server)|
| `/types local edit` | Massenbearbeitung der lokalen Types.XML-Datei nach Kategorie, Tag, Verwendung oder Wert. (lokale Datei, nicht auf dem Server)|
| `/types server boost` | Alle Nominal- und Minwerte massenweise auf den Betrag 'x' erhöhen, z. B. von 100 auf 1000 erhöhen (Live-Servercode)|
| `/updates` | Vergleichen Sie Ihre Dateien mit der neuesten GitHub-Version und erhalten Sie eine Liste der fehlenden Elemente in Ihren Dateien (nützlich für Updates)|

### Mitarbeiter
| Befehl | Beschreibung |
|---------|-------------|
| `/admin getid` | Ruft die ID eines Mitglieds ab (normalerweise für Entwickler verwendet)|
| `/admin search` | Suche nach einem Gamertag oder Mitglied|
| `/admin plocs` | Aktuelle Online-Standorte der Spieler|
| `/admin force link` | Erzwinge die Verknüpfung des Discords einer Person mit ihrem Gamertag|
| `/admin force unlink` | Erzwinge die Aufhebung der Verknüpfung des Discords eines Mitglieds mit seinem Gamertag|
| `/base damage` | Schalte Basis- und Containerschaden auf deinem Server ein/aus|
| `/car_wipe` | Dieser Befehl führt einen Car Wipe durch, der Server wird zweimal neu gestartet|
| `/last locations` | Letzte 20 Standorte für einen Gamertag|
| `/legion embed` | Sende eine Nachricht in einem Embed (darf nicht länger als 4000 Zeichen sein)|
| `/logs download current` | Aktuelle Logdatei herunterladen|
| `/logs download kills` | Nur aktuelle Kills-Logdatei herunterladen|
| `/logs download all` | Alle Logdateien herunterladen|
| `/status` | Letzten Neustart und Status aller Server abrufen|

### Wirtschaft
| Befehl | Beschreibung |
|---------|-------------|
| `/economy amoney user` | Ermöglicht einem Administrator, Geld auf das Konto eines Benutzers zu überweisen oder von diesem abzuheben.|
| `/economy amoney all` | Ermöglicht einem Administrator, Geld auf alle verknüpften Konten zu überweisen oder von diesen abzuheben.|
| `/economy amoney reset` | Ermöglicht einem Administrator, Geld zu löschen.|
| `/economy amoney default` | Ermöglicht einem Administrator, Standardguthaben zuzuweisen.|

### Dateibearbeitung
| Befehl | Beschreibung |
|---------|-------------|
| `/gameplay edit` | Bearbeiten Sie Ihre cfggameplay.json-Datei für Ihren ausgewählten Server (Hinzufügen oder Entfernen). Spawn-Ausrüstung/Objekt-Spawner-Dateien in der cfggameplay.json-Datei|
| `/admin spawner add` | Fügen Sie über Events.xml & CfgEventSpawns.xml Elemente zum Spawnen hinzu|
| `/admin spawner remove` | Entfernen Sie über Events.xml & CfgEventSpawns.xml Elemente aus dem Spawn|
| `/generate teleports` | Platzieren Sie 2 separate Elemente dort, wo der Teleport-Standort und der sichere Standort sein sollen|
| `/generate qrcode` | Geben Sie eine URL und Koordinaten an und wählen Sie Ihre Kompassausrichtung aus, um ein im Spiel scannbares QR-Code-Zeichen zu erhalten|

### Nitrados Webinterface
| Befehl | Beschreibung |
|---------|-------------|
| `/webinterface update` | Update-Optionen auf Nitrados Webinterface|
| `/webinterface tasks list` | Von Nitrado ausgeführte automatisierte Aufgaben Ihres Servers anzeigen|
| `/webinterface tasks add` | Von Nitrado ausgeführte automatisierte Aufgaben hinzufügen|
| `/webinterface tasks delete` | Von Nitrado ausgeführte automatisierte Aufgaben von Ihrem Server löschen|
| `/webinterface upload` | Datei in Ordner auf Ihrem Server hochladen|
| `/webinterface download` | Datei aus einem beliebigen Ordner auf Ihrem Server herunterladen|
| `/legion restart` | Server neu starten|
| `/legion stop` | Server stoppen|
| `/legion remove` | Stopp-/Neustartdatei entfernen|
| `/legion restartloop` | Neustartschleife für Ihren Server unterbrechen|

### Basisradar
| Befehl | Beschreibung |
|---------|-------------|
| `/base radar add` | Basisradar für Ihren ausgewählten Server erstellen|
| `/base radar edit` | Basisradar für Ihren ausgewählten Server bearbeiten|
| `/base radar delete` | Löscht ein Basisradar von Ihrem ausgewählten Server|
| `/base radar list` | Listet Basisradare für Ihren ausgewählten Server auf|

### Trader/Shoppi
| Befehl | Beschreibung |
|---------|-------------|
| `/shoppi mode` | Aktiviert/Deaktiviert die Verwendung von Shoppi Auto Trader|
| `/shoppi items` | Sendet Artikeldetails, Anhänge, Munition, Magazine|
| `/shoppi pricing` | Sendet Preise an den Trader-Kanal|

### Heatmaps
| Befehl | Beschreibung |
|---------|-------------|
| `/heatmap Kills` | PVP-Kills-Heatmap|
| `/heatmap Damage` | PVP-Schadens-Heatmap|
| `/heatmap Locations` | Heatmap der Spielerstandorte|
| `/heatmap Pinmap` | Genaue Karte der Spielerstandorte|
| `/heatmap Nitrado Usage` | CPU-/RAM-Auslastung|

### Gatekeeper (+ Eigentümer + Gründer)
| Befehl | Beschreibung |
|---------|-------------|
| `/add info_whitelist` | Keine Beschreibung angegeben.|
| `/add upload_whitelist` | Laden Sie eine Datei hoch, um Gamertags zur Whitelist hinzuzufügen|
| `/remove rebuild_whitelist` | Whitelist neu erstellen|

### Sperren
| Befehl | Beschreibung |
|---------|-------------|
| `/add ban` | Gamertag/Gamertags sperren|
| `/remove ban` | Gamertag/Gamertags aufheben|
| `/view bans` | Sperrliste anzeigen|

### Whitelist
| Befehl | Beschreibung |
|---------|-------------|
| `/add whitelist` | Gamertag/Gamertags auf die Whitelist setzen|
| `/remove whitelist` | Gamertag/Gamertags auf die Whitelist setzen|
| `/view whitelist` | Whitelist anzeigen|

### Priorität
| Befehl | Beschreibung |
|---------|-------------|
| `/add priority` | Gamertag/Gamertags priorisieren|
| `/remove priority` | Gamertag/Gamertags entpriorisieren|
| `/view priority` | Prioritätenliste anzeigen|

### Allgemein (keine Berechtigungen erforderlich)
| Befehl | Beschreibung |
|---------|-------------|
| `/subscribe` | Preis für Legion Killfeed Premium-Abonnement|
| `/help` | Wählen Sie eine Kategorie aus, um Hilfebefehle anzuzeigen|
| `/info` | Bot-Informationen|
| `/killfeed advert` | Legion Killfeed-Werbung|
| `/killfeed support` | Erhalten Sie eine Discord-Einladung zum Support-Discord von Legion Killfeed|
| `/bug` | Senden Sie den Entwicklern einen Fehlerbericht|
| `/fight` | Fordere einen Benutzer zu einem Kampf heraus. Für den Verlierer wird eine Zeitüberschreitung gemeldet.|
| `/godmode` | Ein gefälschter „God Mode“-Befehl zum Lachen|
| `/plon` | Spieler online (Antwort ist langsam, um Genauigkeit zu gewährleisten)|
| `/locate` | DM-verlinkter Spieler, letzter angemeldeter Standort|
| `/last restart` | Letzten Neustart, nächsten Neustart und aktuell online befindliche Spieler abrufen|

### Statistiken
| Befehl | Beschreibung |
|---------|-------------|
| `/global` | Globale Bestenlisten|
| `/leaderboard` | Bestenliste des Servers|
| `/link` | Verknüpfen Sie Ihren Discord mit Ihrem Gamertag|
| `/unlink` | Trennen Sie Ihren Discord von Ihrem Gamertag|
| `/stats` | Statistiken für Ihren ausgewählten Server abrufen|
| `/mine` | Statistiken für Ihren ausgewählten Server abrufen|

### Einsendungen
| Befehl | Beschreibung |
|---------|-------------|
| `/legion Vorschlag einreichen` | Senden Sie einen Killfeed-Vorschlag/Funktionswunsch an Legions Discord|
| `/legion submit roast` | Senden Sie `Death Roasts` | für Opferbeleidigungen an Legions Discord|

### Shoppi/Trader (Spielerbefehle) GERADE FEHLERHAFT
| Befehl | Beschreibung |
|---------|-------------|
| `/shoppi cart add` | Artikel vor dem Bezahlen zum Warenkorb hinzufügen|
| `/shoppi cart clear` | Artikel/Artikel vor dem Bezahlen aus dem Warenkorb entfernen|
| `/shoppi cart view` | Artikel im Warenkorb vor dem Bezahlen anzeigen|
| `/shoppi cart checkout` | Mit Warenkorb bezahlen (Bezahlen & JSON hochladen)|
| `/shoppi delivery` | Koordinaten für zu spawnende Artikel festlegen|

### Basis ignorieren (Basisbesitzer & Moderatoren+)
| Befehl | Beschreibung |
|---------|-------------|
| `/base ignore add` | Einen Gamertag zur Ignorierliste des Basisradars hinzufügen|
| `/base ignore remove` | Einen Gamertag aus der Ignorierliste des Basisradars entfernen|
| `/base ignore info` | Basisradarinfo des Basisradars Ihres aktuellen Kanals auflisten.|

### Geld (Muss im Wirtschaftskanal sein)
| Befehl | Beschreibung |
|---------|-------------|
| `/economy help` | Befehlsliste und kurze Beschreibung anzeigen.|
| `/economy leaderboard` | Wirtschafts-Bestenliste (Nur verknüpfte Mitglieder)|

### Banking (verknüpfte Mitglieder)
| Befehl | Beschreibung |
|---------|-------------|
| `/pay` | Jemanden bezahlen (Muss auf dem Server gespielt haben)|
| `/withdraw` | Geld von der Bank Ihres zugehörigen Servers abheben|
| `/deposit` | Geld auf Ihre Bank einzahlen|
| `/bal` | Ihren Kontostand prüfen|

### Verdienst (verknüpfte Mitglieder)
| Befehl | Beschreibung |
|---------|-------------|
| `/daily` | Fordern Sie Ihre tägliche Belohnung an|
| `/fish` | Gehen Sie angeln, um Geld zu verdienen|
| `/work` | Arbeiten Sie, um Geld zu verdienen|
| `/rob` | Stehlen Sie bis zu 50 % des Bargelds eines anderen Benutzers|

### Glücksspiel (Verlinkte Mitglieder)
| Befehl | Beschreibung |
|---------|-------------|
| `/slots` | Spielautomaten spielen|
| `/roulette` | Ein Roulette-Spiel spielen|
| `/rps` | Eine Partie Schere-Stein-Papier spielen|
| `/blackjack` | Eine Partie Blackjack spielen|
| `/diceroll` | Ein Würfelspiel spielen|

### Kopfgelder (Muss im Wirtschaftskanal sein)
| Befehl | Beschreibung |
|---------|-------------|
| `/bounty add` | Jemandem ein Kopfgeld auferlegen|
| `/bounty view` | Kopfgeldliste des Servers anzeigen|
| `/bounty pay` | Ein Kopfgeld zahlen, entweder Ihr eigenes oder das eines anderen|

[![LegionKillfeed](https://killfeed.co/a/i/lkb.png)](https://killfeed.co) ![Legion Killfeed Logo](https://killfeed.co/a/i/LK.gif)

## [Killfeed-Website](https://killfeed.co/)
## [Befehle](https://killfeed.co/commands)
## [FAQs](https://killfeed.co/faqs)
## [Rechtliches](https://killfeed.co/legal)
## [Wirtschafts- und Händlertool](https://killfeed.co/tools)
## [Video-Tutorials](https://killfeed.co/videos)

# FAQ Häufig gestellte Fragen – Legion Killfeed

## Was ist ein Killfeed in DayZ?

Ein Killfeed ist eine Funktion, die Spielerkills, -tode und andere wichtige Ereignisse im Spiel in quasi-Echtzeit verfolgt und anzeigt. Killfeeds werden häufig auf DayZ-Servern verwendet, um Spielern Informationen zu kampfbezogenen Aktivitäten zu liefern.

## Warum sollte ich einen Killfeed für meinen DayZ-Server verwenden?
Die Verwendung eines Killfeeds wie [Legion Killfeed](https://killfeed.co) verbessert das Spielerlebnis, indem es Transparenz bietet und die Serververwaltung verbessert. Es hilft Administratoren, Aktivitäten im Spiel zu überwachen, und ermöglicht es Spielern, ihre Leistung im Auge zu behalten.

## Wie unterscheidet sich Legion Killfeed von anderen Killfeeds?

Legion Killfeed, verfügbar unter [Killfeed.co](https://killfeed.co), ist der fortschrittlichste und zuverlässigste Killfeed für DayZ-Server. Es bietet halb-Echtzeit-Updates, anpassbare Funktionen und eine nahtlose Integration mit Discord, was es zur ersten Wahl für PS4/PS5- und Xbox-DayZ-Communitys macht.

## Kann ich die von Legion Killfeed verfolgten Ereignisse anpassen?

Ja, [Legion Killfeed](https://killfeed.co) ist hochgradig anpassbar. Sie können konfigurieren, welche Ereignisse verfolgt werden, z. B. Kills, Tode und Beute-Pickups. Darüber hinaus können Sie die Killfeed-Einbettungen mit Ihrem Serverlogo und Ihrer Einbettungsfarbe anpassen.

## Wie richte ich Legion Killfeed auf meinem DayZ-Server ein?
Das Einrichten von [Legion Killfeed](https://killfeed.co) ist unkompliziert. Nachdem Sie den Dienst abonniert haben, fügt Ihnen ein Discord-Bot automatisch eine Rolle hinzu, die von Legion erkannt wird und die Befehle für Ihr Konto aktiviert. Außerdem erhalten Sie eine DM mit einer detaillierten Einrichtungsanleitung. Der Einrichtungsprozess ist unkompliziert: zwei Befehle und der Bot erledigt den Großteil der Arbeit.

## Löscht Legion etwas?
Absolut nicht! [Legion Killfeed](https://killfeed.co) ist nur zum Erstellen von Kanälen konzipiert. Die einzigen Nachrichten, die es jemals löscht, sind seine eigenen und das nur, um Spam zu reduzieren. Legion kann nicht auf Nachrichten zugreifen, da [Nachrichtenabsichten](https://support-dev.discord.com/hc/en-us/articles/4404772028055-Message-Content-Privileged-Intent-FAQ) nicht aktiviert sind. Ohne diese Absichten sieht unser Bot nur Mitglieder, was zum Verknüpfen, Zuweisen von Administratoren, Hinzufügen von Rollen usw. erforderlich ist.

## Kann ich Legion Killfeed mit anderen DayZ-Bots und -Tools verwenden?
Ja, [Legion Killfeed](https://killfeed.co) kann einen anderen Bot in keiner Weise beeinflussen.

## Beeinträchtigt Legion Killfeed die Serverleistung?
Nein, [Legion Killfeed](https://killfeed.co) ist beim Herunterladen von Protokollen weniger als 5 Sekunden mit Ihrem Server verbunden. Sobald die Protokolle abgerufen sind, wird alles vom Bot erledigt, mit Ausnahme der Nitrado-Serververwaltungsbefehle (diese müssen sich natürlich mit dem Server verbinden).

## Wie oft aktualisiert Legion Killfeed seine Funktionen?

[Legion Killfeed](https://killfeed.co) wird kontinuierlich mit neuen Funktionen und Verbesserungen aktualisiert. Das Entwicklungsteam veröffentlicht regelmäßig Updates basierend auf dem Feedback der Community, um sicherzustellen, dass Killfeed die beste Option für DayZ-Server bleibt. Soul arbeitet Tag und Nacht daran, den Code und die Website zu aktualisieren.

## Wie kontaktiere ich den Support für Legion Killfeed?

Wenn Sie Hilfe mit [Legion Killfeed](https://killfeed.co) benötigen, können Sie das Supportteam über den [Discord-Server](https://discord.gg/LegionKillfeed) erreichen. Das Supportteam ist reaktionsschnell und hilft Ihnen gerne bei allen Fragen oder Problemen weiter.

## Kann ich Legion Killfeed ausprobieren, bevor ich mich anmelde?
Derzeit bietet [Legion Killfeed](https://killfeed.co) abonnementbasierte Dienste an. Die erschwinglichen Preise und die erstklassigen Funktionen machen es jedoch zu einer lohnenden Investition für jeden DayZ-Serverbesitzer, der seinen Server mit einem professionellen Killfeed erweitern möchte (mindestens 7 USD).

## Welche Vorteile bietet die Verwendung von Legion Killfeed gegenüber kostenlosen Alternativen?
Während kostenlose Killfeeds grundlegende Funktionen bieten, bietet [Legion Killfeed](https://killfeed.co) einen umfassenden Satz an Funktionen, darunter halb-Echtzeit-Updates, hohe Anpassungsmöglichkeiten und professionellen Support. Seine Zuverlässigkeit und nahtlose Discord-Integration machen es zur bevorzugten Wahl für ernsthafte DayZ-Serveradministratoren. Darüber hinaus bergen kostenlose Alternativen ein höheres Risiko, Ihre Daten an Dritte zu verkaufen, und die damit verbundenen anderen Bedenken.

## Wie geht Legion Killfeed mit dem Datenschutz um?

[Legion Killfeed](https://killfeed.co) priorisiert Datenschutz und Sicherheit. Es speichert keine personenbezogenen Daten über das hinaus, was für die Funktion des Dienstes erforderlich ist. Darüber hinaus wird die gesamte Datenübertragung mit branchenüblicher Verschlüsselung gesichert.

## Kann ich Legion Killfeed mit einem einzigen Abonnement auf mehreren Servern verwenden?
Ja, [Legion Killfeed](https://killfeed.co) bietet flexible Abonnementpläne, mit denen Sie Killfeed auf mehreren Servern verwenden können. Weitere Informationen zur Unterstützung mehrerer Server finden Sie in den Abonnementdetails auf der Website.

## Wie lässt sich Legion Killfeed in Discord integrieren?
[Legion Killfeed](https://killfeed.co) lässt sich in Discord integrieren, indem es halb-Echtzeit-Benachrichtigungen direkt an die dafür vorgesehenen Kanäle Ihres Servers sendet. So können Spieler und Administratoren über Ereignisse im Spiel informiert bleiben, auch wenn sie nicht im Spiel angemeldet sind.

## Gibt es eine Community rund um Legion Killfeed?
Ja, [Legion Killfeed](https://killfeed.co) hat eine aktive Community aus DayZ-Serverbesitzern und -Spielern. Sie können der Community über den [Discord-Server](https://discord.gg/LegionKillfeed) beitreten, wo Sie Tipps austauschen, Funktionen anfordern und Hilfe von anderen Benutzern erhalten können.

## Wie fange ich mit Legion Killfeed an?
Um mit [Legion Killfeed](https://killfeed.co) zu beginnen, besuchen Sie einfach die Website, wählen Sie ein Abonnement und folgen Sie den Einrichtungsanweisungen. Sie können im Handumdrehen mit dem besten DayZ-Killfeed loslegen!

## [Killfeed-Website](https://killfeed.co/)
## [Befehle](https://killfeed.co/commands)
## [FAQs](https://killfeed.co/faqs)
## [Rechtliches](https://killfeed.co/legal)
## [Wirtschafts- und Händlertool](https://killfeed.co/tools)
## [Video-Tutorials](https://killfeed.co/videos)

![Legion Killfeed is rated the best](https://i.ibb.co/VYG3WVvg/Legion-Best.png)