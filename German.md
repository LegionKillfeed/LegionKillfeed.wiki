# [Legion Killfeed](https://killfeed.co) Wiki

Willkommen im **Legion Killfeed Wiki**, deiner Anlaufstelle, um alle Funktionen des Bots zu verstehen und zu nutzen. Hier finden Sie Dokumentationen zu Befehlen, Setup-Anleitungen, FAQs und mehr.

## Erste Schritte

- [So richten Sie den Bot ein](#how-zum-einrichten-den-Bot)
- [FAQs & Tipps](#faqs)

---

### So richten Sie den Bot ein

- ➥ Sei ein Discord-Mitglied von 'Legion Killfeed'
- ➥ Gehen Sie auf [Ko-Fi-Website](https://Ko-Fi.com "Klicken Sie hier, um die Ko-Fi-Website zu öffnen") und erstellen Sie ein Konto
- ➥ Verknüpfen Sie Ihr "Ko-Fi"-Konto mit Ihrem "Discord"-Konto [Discord-Einstellungen](https://ko-fi.com/Discord/Settings "Klicken Sie hier, um die Website für die Ko-Fi-Einstellungen zu öffnen")
- ➥ Abonnieren Sie auf [Ko-Fi](https://ko-fi.com/LegionKillfeed/tiers "Klicken Sie hier, um die Ko-Fi-Website zu öffnen")

**Über Nitrado:**

- Mein Konto ⬎
- [Entwicklerportal](https://server.nitrado.net/eng/developer/tokens) ⬎
- Langlebige Token ⬎
- Anmelden ⬎
- NUR Dienst ankreuzen ⬎
- Namenstoken (alles) ⬎
- Kopieren Sie das Token und verwenden Sie '/setup token NITRADO_TOKEN'
- Wenn das Token erfolgreich ist, führen Sie '/setup channels' aus und der Bot erklärt den Rest.

### ['Bot-Einladung'](https://discord.com/oauth2/authorize?client_id=1122337769008680971 "Klicken Sie hier, um den Bot zu Ihrem Server hinzuzufügen")

---

## Befehle

### Nur für Abonnenten

| Befehl | Beschreibung |
|---------|-------------|
| `/Statistiken Spieler zurücksetzen` | Lösche die Statistiken eines Spielers. [WARNUNG: Dies kann nicht rückgängig gemacht werden!!]|
| `/Statistikserver zurücksetzen` | Löschen Sie die Statistiken eines Servers. [WARNUNG: Dies kann nicht rückgängig gemacht werden!!]|

### Einrichtung

| Befehl | Beschreibung |
|---------|-------------|
| `/Setup-Token` |  Hinzufügen von Servern mit einem Nitrado-Token (NUR TOKEN-BENUTZER)|
| `/Kanäle einrichten` |  Automatisierte Einrichtung (Kanalerstellung + Kanalberechtigungen) erforderlich, um den Killfeed zu aktivieren (NUR TOKEN-BENUTZER)|
| `/setup aktivieren` |  Schaltet den Killfeed-Prozess wieder ein, wenn er aus irgendeinem Grund vom Bot ausgeschaltet wurde. (NUR TOKEN-BENUTZER)|
| `/Zwietracht setzen` |  Discord-Server zuweisen (NUR TOKEN-BENUTZER)|

### Zusätzliche Einstellungen

| Befehl | Beschreibung |
|---------|-------------|
| `/Einstellungen Kanäle zuweisen` |  Feed zum Kanal zuweisen (Admin+)|
| `/Einstellungen Kanäle erstellen` |  Fügen Sie einen Kanal aus der Liste der Kanäle für den ausgewählten Server hinzu (Admin+)|
| `/settings flag_logs` |  Kennzeichnen von Buildprotokollen in separatem Kanal (Admin)|
| `/legion autostart` |  Automatischer Neustart des Servers, wenn er 10 Minuten lang angehalten wird|

---

### Administrator

| Befehl | Beschreibung |
|---------|-------------|
| `/admin tracker` | Nachverfolgen der Befehlsverwendung|

### Einstellungen für Killfeed (Admin)

| Befehl | Beschreibung |
|---------|-------------|
| `/Einstellungen Ansicht` |  Zeigen Sie die Einstellungen Ihres Servers in der Datenbank von Legion an.|
| `/settings Admin-Rollen` |  Hinzufügen der Killfeed-Berechtigung zu einer Discord-Rolle aus einer Liste von Berechtigungen (Admin)|
| `/settings verknüpfte Rolle` |  Rolle, die Mitgliedern zugewiesen wird, wenn sie ihr Konto verknüpfen|
| `/Einstellungen Feeds sauber` |  Aktivieren/Deaktivieren von Löschmeldungen für Status, Heatmaps, Bestenlisten|
| `/Einstellungen Wirtschaft` |  Alle Wirtschaftseinstellungen außer Kopfgeld|
| `/settings bounty` |  Weisen Sie Ihrem Server den Standard-Kopfgeldbetrag zu (erforderlich, um den Kopfgeldkanal zu aktivieren)|
| `/settings plon` |  Aktivieren/Deaktivieren der Verwendung des  Befehls '/plon' durch Spieler|
| `/settings set_plon_prefix` |  Ändern Sie das Präfix in die Anzahl der Online-Sprachkanäle des Players|
| `/logs automatischer Feed` |  Zuweisen des Kanals für automatische Download-Protokolle|

### Styling

| Befehl | Beschreibung |
|---------|-------------|
| `/Legion Farben ansehen` | Sehen Sie, welche Farben wir für Embeds|
| `Legionsfarben zuweisen` | Zuweisen einer Einbettungsfarbe, die auf Einbettungen angezeigt werden soll, wenn es keine vordefinierte Einbettungsfarbe gibt|
| `/settings Logo hinzufügen` | Hinzufügen oder Entfernen eines Logos über die URL für einen ausgewählten Server, das in Einbettungen angezeigt werden soll, wo immer ein freier Bildplatz verfügbar ist|
| `/Einstellungen Standorte` | Standorteinstellungen für mehrere Feeds *viele Optionen* (Admin)|

### Umbenennungsoptionen (Admin)

| Befehl | Beschreibung |
|---------|-------------|
| `/Einstellungen umbenennen` | Ändern Sie den Namen des Servers in der Datei killfeed|
| `/Serverdetails bearbeiten` | Namen/Beschreibung des Servers ändern|
| `/Server-Detailansicht` | Name und Beschreibung des Servers + andere Details anzeigen|

### Scheduler (funktioniert nur)

| Befehl | Beschreibung |
|---------|-------------|
| `/Serverneustarts planen` | Planen Sie automatisierte Serverneustarts per Bot. (WIP)|
| `/damage cancel` | Automatischen Basisschadenplaner abbrechen (Admin)|
| `/Schaden planen, aktiviert` | Legen Sie den Tag, die Uhrzeit und die Zeitzone fest, in der der Basisschaden aktiviert werden soll (Admin)|
| `/schedule damage disabled` | Legen Sie den Tag, die Uhrzeit und die Zeitzone fest, in der der Basisschaden ausgeschaltet werden soll (Admin)|

### Vollständiges automatisches Verbot der Karte

| Befehl | Beschreibung |
|---------|-------------|
| `/settings mode autoban` | Autoban bei Kill, Autoban bei Tod, Kein Autoban (Admin)|
| `/settings mode ignore` | Gamertags, die töten dürfen, wenn die automatische Sperre aktiviert ist (Moderator)|

### Trader/Shoppi (Trader + Moderator + Admin + Gründer + Besitzer) (GERADE FEHLERHAFT)

| Befehl | Beschreibung |
|---------|-------------|
| `/shoppi admin-Standort` | Festlegen des Händlerstandorts für Gegenstände, die spawnen oder deaktiviert werden sollen, um überall zuzulassen|
| `/shoppi Admin-Status` | Shoppi-Status, ausstehende Bestellungen usw. anzeigen|
| `/shoppi Konfigurationsstart` | Sendet Konfigurationsdateien für den Händler, der in Kürze verfügbar ist|
| `/shoppi Konfiguration einrichten` | Konfiguration einrichten (Datei erforderlich) und Kanäle für Trader zuweisen|
| `/shoppi config Farbe` | Farbe der Einbettungen festlegen|
| `/shoppi config wird neu gestartet` | Legen Sie die Zeit zwischen den Neustarts fest und ob der Bot neu gestartet wird oder nicht|

### Types.xml Bearbeiten von Dateien

| Befehl | Beschreibung |
|---------|-------------|
| `/types lokal validieren` | Lokale XML-Datei validieren (Lokale Datei, nicht auf dem Server)|
| `/types lokaler Boost` | Massenanhebung aller Nominale und Mins auf 'x' Betrag, z.B. Boost 100 auf 1000 (Lokale Datei, nicht auf dem Server)|
| `/types lokal bearbeiten` | Massenbearbeitung Lokaler Types.XML Datei nach Kategorie, Tag, Verwendung oder Wert. (Lokale Datei, nicht auf dem Server)|
| `/types Server-Boost` | Massenanhebung aller Nominale und Minuten auf 'x' Betrag, z. B. Boost 100 auf 1000 (Live-Server-Code)|
| `/updates` | Vergleichen Sie Ihre Dateien mit der neuesten Github-Version und erhalten Sie eine Liste der fehlenden Elemente aus Ihren Dateien (nützlich für Updates)|

---

### Mitarbeiter

| Befehl | Beschreibung |
|---------|-------------|
| `/admin getid` | Holen Sie sich die ID eines Mitglieds (wird normalerweise für Entwickler verwendet)|
| `/admin-Suche` | Suche nach einem Gamertag oder Mitglied|
| `/admin plocs` | Aktuelle Standorte von Online-Spielern|
| `/admin Link erzwingen` | Erzwingen Sie die Verknüpfung des Discords einer Person mit ihrem Gamertag|
| `/admin erzwingt das Aufheben der Verknüpfung` | Erzwingen Sie die Trennung eines Mitglieds von seinem Gamertag|
| `/Basisschaden` | Schalten Sie Basis- und Containerschäden auf Ihrem Server ein/aus|
| `/car_wipe` | Dieser Befehl führt einen Auto-Wipe durch, der Server wird zweimal neu gestartet|
| `/letzte Standorte` | Die letzten 20 Orte für einen Gamertag|
| `/legion einbetten` | Senden einer Nachricht in einem Embed (muss weniger als 4000 Zeichen lang sein)|
| `/logs download aktuell` | Aktuelle Logdatei herunterladen|
| `/logs Download-Kills` | Aktuelle Logdatei nur für Kills herunterladen|
| `/logs alle herunterladen` | Alle Logfiles herunterladen|
| `/status` | Abrufen des letzten Neustarts und des Status aller Server|

### Wirtschaft

| Befehl | Beschreibung |
|---------|-------------|
| `Wirtschaft und Geldnutzer` | Ermöglicht es einem Administrator, Geld vom Konto eines Benutzers zu geben oder zu entfernen.|
| `economy amoney all` | Ermöglicht es einem Administrator, Geld von allen verknüpften Konten zu geben oder zu entfernen.|
| `Wirtschaft und Geld zurücksetzen` | Ermöglicht es einem Administrator, Geld zu löschen.|
| `Wirtschaft und Zahlungsausfall` | Ermöglicht es einem Administrator, Standardsalden zuzuweisen.|

### Bearbeiten von Dateien

| Befehl | Beschreibung |
|---------|-------------|
| `/gameplay bearbeiten` | Bearbeiten Sie Ihre cfggameplay.json-Datei für den ausgewählten Server (Hinzufügen oder Entfernen) Spawn-Ausrüstungs-/Objekt-Spawner-Dateien in der cfggameplay.json Datei|
| `/admin Spawner hinzufügen` | Füge Gegenstände hinzu, in denen du spawnen kannst, über Events.xml & CfgEventSpawns.xml|
| `/admin Spawner entfernen` | Entferne Gegenstände aus dem Spawn über Events.xml & CfgEventSpawns.xml|
| `/Teleports generieren` | Platzieren Sie 2 separate Gegenstände an der Stelle, an der sich der Teleportort und der sichere Ort befinden sollen. |
| `/QR-Code generieren` | Geben Sie eine URL und Koordinaten an und wählen Sie Ihre Kompassausrichtung aus, um ein im Spiel scannbares QR-Code-Zeichen zu erhalten. |

### Das Webinterface von Nitrado

| Befehl | Beschreibung |
|---------|-------------|
| `/webinterface aktualisieren` | Update-Optionen auf der Weboberfläche von Nitrado|
| `/webinterface Aufgabenliste` | Anzeigen Ihrer Server Automatisierte Aufgaben mit Nitrado|
| `/webinterface Aufgaben hinzufügen` | Hinzufügen von automatisierten Aufgaben, die von Nitrado verarbeitet werden|
| `/webinterface Aufgaben löschen` | Löschen von automatisierten Tasks, die von Nitrado verarbeitet wurden, von Ihrem Server|
| `/webinterface hochladen` | Datei in Ordner auf dem Server hochladen|
| `/webinterface herunterladen` | Datei aus einem beliebigen Ordner auf dem Server herunterladen|
| `/Legion Neustart` | Starten Sie Ihren Server neu|
| `/Legion Stopp` | Stoppen Sie Ihren Server|
| `/Legion entfernen` | Datei zum Stoppen/Neustarten entfernen|
| `/legion restartloop` | Unterbrechen einer Neustartschleife für Ihren Server|

### Basis-Radar

| Befehl | Beschreibung |
|---------|-------------|
| `/base radar hinzufügen` | Erstellen Sie ein Basisradar für den ausgewählten Server|
| `/base radar bearbeiten` | Bearbeiten eines Basisradars für den ausgewählten Server|
| `/Basisradar löschen` | Löschen eines Basisradars vom ausgewählten Server|
| `/Basis-Radarliste` | Auflisten von Basisradaren für den ausgewählten Server|

### Händler/Shoppi

| Befehl | Beschreibung |
|---------|-------------|
| `/shoppi-Modus` | Aktivieren/Deaktivieren der Verwendung von Shoppi Auto Trader|
| `/shoppi Artikel` | Sendet Gegenstandsdetails, Anhänge, Munition, Magazine|
| `/shoppi Preisgestaltung` | Sendet Preise an den Händlerkanal |

### Heatmaps

| Befehl | Beschreibung |
|---------|-------------|
| `/heatmap tötet` |  PvP tötet Heatmap|
| `/heatmap Schaden` |  Heatmap zu PvP-Schäden|
| `/heatmap Standorte` |  Heatmap der Spielerstandorte|
| `/heatmap Pinmap` |  Genaue Karte der Spielerstandorte|
| `/heatmap Nitrado Nutzung` |  CPU/RAM-Auslastung|

---

### Gatekeeper (+Moderator + Eigentümer + Gründer)

### Sonstiges

| Befehl | Beschreibung |
|---------|-------------|
| `/info_whitelist hinzufügen` | Keine Beschreibung angegeben.|
| `/upload_whitelist hinzufügen` | Laden Sie eine Datei hoch, um Gamertags zur Whitelist hinzuzufügen|
| `/remove rebuild_whitelist` | Whitelist neu erstellen|

### Sperren

| Befehl | Beschreibung |
|---------|-------------|
| `/Sperre hinzufügen` | Gamertag/Gamertags sperren|
| `/Bann aufheben` | Entsperren Sie Gamertag/Gamertags|
| `/Sperren anzeigen` | Banlist anzeigen|

### Whitelisting

| Befehl | Beschreibung |
|---------|-------------|
| `/Whitelist hinzufügen` | Gamertag/Gamertags auf die Whitelist setzen|
| `/Whitelist entfernen` | Gamertag/Gamertags auf die Whitelist setzen|
| `/Whitelist anzeigen` | Whitelist anzeigen|

### Priorität

| Befehl | Beschreibung |
|---------|-------------|
| `/Priorität hinzufügen` | Gamertag/Gamertags priorisieren|
| `/Priorität entfernen` | Gamertag/Gamertags ohne Priorität|
| `/Priorität anzeigen` | Prioritätenliste anzeigen|

---

### Allgemein (keine Dauerwellen erforderlich)

| Befehl | Beschreibung |
|---------|-------------|
| `/abonnieren` | Legion Killfeed Premium Abonnementpreis |
| `/Hilfe` | Wählen Sie eine Kategorie aus, um Hilfebefehle anzuzeigen|
| `/info` | Bot-Informationen|
| `/killfeed-Anzeige` | Legion Killfeed Werbung |
| `/killfeed-Unterstützung` | Holen Sie sich eine Discord-Einladung zum Support-Discord von Legion Killfeed|
| `/Fehler` | Senden Sie einen Fehlerbericht an die Entwickler|
| `/kämpfen` | Fordere einen Benutzer zu einem Kampf heraus, der Verlierer erhält eine Zeitüberschreitung.|
| `/Gottmodus` | Ein gefälschter "God Mode"-Befehl für die lols|
| `/plon` | Spieler online (Die Antwort ist aus Gründen der Genauigkeit langsam)|
| `/lokalisieren` | DM-verknüpfter Spieler, ihr zuletzt geloggter Standort|
| `/letzter Neustart` | Holen Sie sich den letzten Neustart, den nächsten Neustart und die aktuellen Spieler online|

### Statistiken

| Befehl | Beschreibung |
|---------|-------------|
| `/global` | Globale Bestenlisten|
| `/bestenliste` | Bestenliste des Servers|
| `/link` | Verknüpfen Sie Ihren Discord mit Ihrem Gamertag|
| `/Verknüpfung aufheben` | Trennen Sie Ihren Discord von Ihrem Gamertag|
| `/stats` | Abrufen von Statistiken für den ausgewählten Server|
| `/meins` | Abrufen von Statistiken für den ausgewählten Server|

### Einreichungen

| Befehl | Beschreibung |
|---------|-------------|
| `/Legion unterbreitet Vorschlag` | Senden Sie einen Killfeed-Vorschlag/eine Feature-Anfrage an den Discord von Legion|
| `/Legion reicht Braten ein` | Reiche 'Death Roasts' für Opferbeleidigungen bei der Zwietracht der Legion ein|

### Shoppi/Trader (Spielerbefehle) JETZT FEHLERHAFT

| Befehl | Beschreibung |
|---------|-------------|
| `/shoppi Warenkorb hinzufügen` | Legen Sie Artikel vor dem Checkout in den Warenkorb|
| `/shoppi Warenkorb frei` | Artikel/Artikel vor dem Checkout aus dem Warenkorb entfernen|
| `/shoppi Warenkorbansicht` | Artikel im Warenkorb vor dem Checkout anzeigen|
| `/shoppi Warenkorb zur Kasse` | Checkout mit Warenkorb (Pay & Upload json)|
| `/shoppi Lieferung` | Festlegen von Koordinaten für zu spawnende Gegenstände|

### Basis ignorieren (Basisbesitzer & Moderatoren+)

| Befehl | Beschreibung |
|---------|-------------|
| `/base ignorieren hinzufügen` | Hinzufügen eines Gamertags zur Basis-Radar-Ignorierliste|
| `/base ignorieren entfernen` | Entfernen eines Gamertags aus der Basis-Radar-Ignorierliste|
| `/base ignoriere Informationen` | Listen Sie Basisradarinformationen auf, das Basisradar Ihres aktuellen Kanals.|

### Geld (muss sich im Economy-Kanal befinden)

| Befehl | Beschreibung |
|---------|-------------|
| `Hilfe für die Wirtschaft` | Sehen Sie sich die Liste der Befehle und eine kurze Beschreibung an.|
| `/Wirtschafts-Bestenliste` | Economy-Bestenliste (nur verknüpfte Mitglieder)|

### Banking (verknüpfte Mitglieder)

| Befehl | Beschreibung |
|---------|-------------|
| `/bezahlen` | Bezahlen Sie jemanden (Muss auf dem Server gespielt haben)|
| `/zurückziehen` | Geld von der Bank Ihres entsprechenden Servers abheben|
| `/Kaution` | Zahlen Sie Geld auf Ihre Bank ein|
| `/bal` | Überprüfen Sie Ihr Guthaben|

### Sammeln (verknüpfte Mitglieder)

| Befehl | Beschreibung |
|---------|-------------|
| `/täglich` | Fordern Sie Ihre tägliche Belohnung an|
| `/Fisch` | Gehen Sie angeln, um Geld zu verdienen |
| `/Arbeit` | Arbeite, um Geld zu verdienen|
| `/rob` | Rauben Sie bis zu 50 Prozent des Bargelds von einem anderen Benutzer|

### Glücksspiel (Verknüpfte Mitglieder)

| Befehl | Beschreibung |
|---------|-------------|
| `/slots` | Spielautomaten spielen|
| `/roulette` | Spielen Sie ein Roulette-Spiel|
| `/rps` | Spielen Sie eine Partie Schere-Stein-Papier|
| `/blackjack` | Spielen Sie eine Partie Blackjack |
| `/diceroll` | Spielen Sie ein Würfelspiel|

### Kopfgelder (Muss im Economy-Kanal sein)

| Befehl | Beschreibung |
|---------|-------------|
| `/bounty hinzufügen` | Fügen Sie jemandem ein Kopfgeld hinzu|
| `/Kopfgeld-Ansicht` | Server-Bounty-Liste anzeigen|
| `Kopfgeld` | Zahle ein Kopfgeld, entweder dein eigenes oder das von jemand anderem|

---

### <a name="faqs">FAQs Häufig gestellte Fragen</a>

---

**F: Wie richte ich den Bot ein?**<br>
**A: [#! !️ Anleitung !!️](https://discord.com/channels/1122399232414990438/1296259339220287529) hat die genauen Schritte in 7 Sprachen beschrieben und Links zu den entsprechenden Stellen**

> [!NOTE]
> Bitte öffnen Sie kein Ticket, um zu fragen, wie Sie es einrichten können, es sei denn, Sie haben Probleme

> [!CAUTION]
> Wenn Sie ein Ticket öffnen und nichts sagen, erhalten Sie eine einwöchige Auszeit.

> [!WARNING]
> Das Pingen von Mitarbeitern in Tickets wird mit Ärger quittiert, wir sind bereits im Ticket, wir werden antworten, wenn wir können.
---

**F: Gibt es einen Händler?**<br>
**A: Es gibt einen Fehler mit dieser Funktion, der einen Fehler verursacht, er wird behoben, aber es ist eine sehr komplex programmierte Funktion, so dass es einige Zeit dauert, das Problem zu lösen, in der Zwischenzeit haben wir alternative Lösungen, die Administratoren durchführen können:**

> [!NOTE]
> '/admin spawner add selection: xcoord: ycoord: zcoord: item: lifetime: eventname: nominal: maxamount: minamount: restock:' <sub>ist es, ein Event über Discord direkt in deine Dateien zu bauen</sub>
> '/admin spawer remove eventname:EXACT EVENT NAME'  <sub>um es aus Ihren Dateien zu entfernen</sub>

> [!NOTE]
> '/webinterface file upload: folder:' <sub>, um eine benutzerdefinierte JSON-Datei auf Ihren Server<Sub hochzuladen>
>
> '/gameplay edit choice: option: filename:' <sub>, um die neue JSON-Datei zum ObjectSpawnerArr in cfggameplay.json<sub hinzuzufügen>
---

**F: Welche Funktionen hat Legion Killfeed?**<br>
**A: Es gibt noch keine vollständige Liste der Funktionen, aber die meisten von ihnen sind in [#features](https://discord.com/channels/1122399232414990438/1130522659017465966)** aufgeführt.

- Wir haben die meisten Funktionen, die alle Mitbewerber haben
- Wir haben über 150 Discord-Befehle

> [!NOTE]
> Unser Dashboard befindet sich derzeit in der Entwicklung
---

**F: Gibt es einen Planer?**<br>
**A: Es wird einen geben, der hilft, das Problem mit dem Händler zu lösen**
> [!CAUTION]
> Derzeit funktionieren alle Scheduler-Befehle, die in Discord angezeigt werden, erst, wenn sie abgeschlossen sind.
---

**F: Ich habe das Gefühl, dass der Killfeed langsam ist?**<br>
**A: Der Killfeed wird immer nur dadurch verzögert, dass Nitrado die Logs nur langsam aktualisiert, wir suchen alle 4-7 Minuten nach neuen Logs, was in der [#killfeed-Schleife](https://discord.com/channels/1122399232414990438/1122435730271113258) angezeigt wird (Kanal nur für Abonnenten und ihre Mitarbeiter sichtbar)**

> [!NOTE]
> Wenn es mehr als 15 Minuten her ist, dass eine Nachricht in diesem Kanal gepostet wurde, machen Sie uns darauf aufmerksam und die Verzögerungen werden sofort untersucht, wenn ein Entwickler online ist.
---

**F: Warum ist Soul ein Arschloch/unhöflich/ein Arschloch?**<br>
**A: Es gibt viele Gründe, warum man "denken" könnte  , dass Soul ein Arschloch ist, er hat nicht die Absicht, wie ein Arschloch zu klingen oder unhöflich rüberzukommen (meistens).**

- Er ist Australier, so sprechen die meisten Australier
- Er ist einfach direkt und roh/ungefiltert

> [!NOTE]
> Wenn er ein Problem debuggt, während er Ihnen antwortet, überprüft er auch:
>
> - die Bot-Protokolldatei
> - die Verwendung von Befehlen
> - die Datenbank und
> - der Code
> - alles auf einmal, deshalb wird seine Reaktionsgeschwindigkeit oft als unhöflich angesehen

> [!WARNING]
> Er flucht, er ist erwachsen, komm darüber hinweg, er beschimpft niemanden, er benutzt Schimpfwörter, um Frust oder Ärger auszudrücken

> [!CAUTION]
> Er ADHS hat, haben die meisten Menschen mit ADHS Probleme, richtig zu kommunizieren und haben oft Probleme:
>
> - Verstehen, was andere sagen
> - Details merken
> - Gesellschaftliche Nuancen verstehen
> - Gedanken ordnen
> - bei Gesprächen bei der Sache bleiben
>
---

**F: Meinem Server ist die Zeit ausgegangen, wie schalte ich den Killfeed dafür wieder ein?**<br>
**A: Derzeit müssen Sie '/setup token' und dann '/setup activate' ausführen,  um es wieder zu aktivieren**

> [!NOTE]
> Der  Befehl '/setup new' fügt es nicht mehr zurück, da er missbraucht wurde, um die Zahlung für das Abonnement zu umgehen.
---

**F: Warum wird eines meiner Mitglieder vom Bot auf die schwarze Liste gesetzt?**<br>
**A: Es kann eine Reihe von Gründen geben, die meisten Leute, die auf der schwarzen Liste stehen, haben beides;**

- Drohungen gegen das Personal hier ausgesprochen
- Drohungen gegen Familienmitglieder von Mitarbeitern ausgesprochen
- Du wurdest dabei erwischt, wie du Betrüger benutzt hast, um ihre Werte zu verbessern (wie z.B. ein Cronus)
- Sie haben den Killfeed verwendet und am Ende ihrer Abonnements eine Rückerstattung über PayPal beantragt.
- gegen unsere [ToS](https://killfeed.co/legal#terms-of-service) verstoßen haben.

> [!WARNING]
> Diese Menschen werden nie wieder Zugang zu unseren Diensten erhalten, es ist ihre eigene Schuld und es werden keine Kompromisse gemacht.
---

**F: Warum wird mir gesagt, dass ich ein Abonnement abschließen soll, wenn ich es bereits getan habe?**<br>
**A: Es gibt mehrere Gründe, warum Sie diese Meldung erhalten könnten. Überprüfen Sie alle unten aufgeführten Punkte, bevor Sie ein Ticket eröffnen.**

- Ist dein Discord-Konto mit deinem Ko-Fi-Konto verknüpft?
  - Wenn nicht, verlinke es [hier](https://ko-fi.com/Discord/Settings)
- Warst du zum Zeitpunkt des Abonnements oder bevor du versucht hast, Token zu verwenden, Mitglied des Discords?
  - Wenn nicht, öffnen Sie ein Ticket [hier](https://discord.com/channels/1122399232414990438/1138583694517489764) und bitten Sie einen Entwickler, Ihre Aktivierung zu überprüfen

> [!NOTE]
> Wenn alles aktiv ist, Sie aber immer noch den Fehler erhalten, z. B. von einem Befehl, könnte es sein, dass Sie sich nicht im zugewiesenen Kanal für diese Befehle befinden, die Abonnementnachricht eine Fallback-Antwort auf einige Befehle ist, wir aktualisieren diese, um dem Fehler gerecht zu werden.
---

**F: Wie richte ich das Ticketsystem ein?**<br>
**A: Das Ticketsystem löscht automatisch, wenn es nicht vollständig korrekt eingerichtet ist. Sobald Sie fertig sind:**

- '/tickets setup panel' & '/tickets setup willkommen' & '/ticket setup style' führen Sie ' /tickets setup finished aus'
>
> - Der Bot erstellt eine:
> - Kategorie
> - Ticketkanal
> - Kanal archivieren

> [!NOTE]
>
> - Ticket Panel ist die Nachricht, die Sie zum Öffnen von Tickets verwenden
> - Die erste Nachricht im Ticket ist das Willkommensfenster

! [ticket-system.png](https://i.postimg.cc/tCvbTtQY/ticket-system.png)

> [!NOTE]
> Wenn sie geöffnet werden, sind sie nur private Threads
> Die Ticketrolle wird angepingt, wodurch der Mitarbeiter zum privaten Thread hinzugefügt wird.
> Nur Administratoren und Eigentümer können Personen zu einem Ticket hinzufügen, aber dazu pingen Sie einfach jemanden an und er wird hinzugefügt

> [!WARNING]
> Wenn Sie eine Rolle anpingen, werden alle Mitglieder mit der Rolle zum Ticket hinzugefügt.

---

**F: Was ist ein Killfeed in DayZ?**<br>
A:** Killfeed ist eine Funktion, die Kills, Tode und andere wichtige Ereignisse im Spiel in Semi-Echtzeit verfolgt und anzeigt. Killfeeds werden häufig auf DayZ-Servern verwendet, um Spielern Informationen über kampfbezogene Aktivitäten zur Verfügung zu stellen.

---

**F: Warum sollte ich einen Killfeed für meinen DayZ-Server verwenden?**<br>
**A:** Die Verwendung eines Killfeeds wie [Legion Killfeed](https://killfeed.co) hat viele Vorteile, wie zum Beispiel:

> - Verbessert das Spielerlebnis
> - Verbessern Sie die Serververwaltung
> - Es hilft Administratoren, Aktivitäten im Spiel zu überwachen
> - Ermöglicht es den Spielern, ihre Leistung im Auge zu behalten

---

**F: Wie unterscheidet sich Legion Killfeed von anderen Killfeeds?**<br>
**A:** Legion Killfeed, verfügbar unter [Killfeed.co](https://killfeed.co), ist der fortschrittlichste und zuverlässigste Killfeed für DayZ-Server. Zu den wichtigsten Funktionen gehören:

- Updates nahezu in Echtzeit
- Anpassbares Einbettungsstyling
- Einzigartige und geniale Funktionen
- Nahtlose Integration mit Discord
- Eingebautes Ticketsystem
- Kompetente Unterstützung
- Haufenweise mehr

Damit ist es die erste Wahl sowohl für PS4/PS5- als auch für Xbox DayZ-Communities, wie aus legitimen [Trustpilot-Bewertungen](https://www.trustpilot.com/review/killfeed.co) hervorgeht.

---

**F: Kann ich die von Legion Killfeed verfolgten Ereignisse anpassen?**<br>
**A:** Ja, [Legion Killfeed](https://killfeed.co) ist hochgradig anpassbar. Sie können konfigurieren, welche Ereignisse nachverfolgt werden, z. B.:

- Tötet
- Todesfälle
- teleportiert sich
- unbewusst/bewusst
- Anschluss
- und haufenweise mehr Feeds

Zusätzlich kannst du die Killfeed-Einbettungen mit deinem Server-Logo und deiner Einbettungsfarbe anpassen.

---

**F: Wie richte ich Legion Killfeed auf meinem DayZ-Server ein?**<br>
**A:** Das Einrichten von [Legion Killfeed](https://killfeed.co) ist so programmiert, dass es extrem einfach ist, solange die Schritte befolgt werden. Nachdem Sie den Dienst abonniert und Ihr Discord-Konto mit Ihrem [Ko-Fi-Konto](https://ko-fi.com/Discord/Settings) verknüpft haben, fügt Ihnen der Discord-Bot von Ko-Fi eine Rolle im Discord von [Legion](https://discord.gg/LegionKillfeed) hinzu, die von **Legion** erkannt wird  , die das '/setup-Token' aktiviert Befehle für Ihr Konto und Sie erhalten eine DM mit einer detaillierten Einrichtungsanleitung. Der Einrichtungsprozess ist einfach, es sind nur zwei Befehle und der Bot erledigt die meiste Arbeit.

> [!WARNING]
> Sie sicherstellen müssen, dass Sie Ihr [Discord-Konto zu 100% mit Ihrem Ko-Fi-Konto] (<https://ko-fi.com/Discord/Settings>) verknüpfen, wird dieser Schritt häufig übersehen.
> <sub>Wenn Sie Hilfe benötigen, öffnen Sie ein Ticket!</sub>

---

**F: Löscht Legion etwas?**<br>
**A:** Absolut nicht! [Legion Killfeed](https://killfeed.co) ist nur dazu gedacht, Kanäle zu erstellen, die einzigen Nachrichten, die es jemals löscht, sind seine eigenen und das nur, um Spam zu reduzieren. Legion kann nicht auf Nachrichten zugreifen, da [message intents](https://support-dev.discord.com/hc/en-us/articles/4404772028055-Message-Content-Privileged-Intent-FAQ) nicht aktiviert ist, ohne diese Intents sieht unser Bot nur die Mitglieder, was für das Verknüpfen, Zuweisen von Administratoren, Hinzufügen von Rollen usw. erforderlich ist.

---

**F: Kann ich Legion Killfeed mit anderen DayZ-Bots und -Tools verwenden?**<br>
**A:** Ja, [Legion Killfeed](https://killfeed.co) kann einen anderen Bot in keiner Weise beeinflussen.

---

**F: Wirkt sich Legion Killfeed auf die Serverleistung aus?**<br>
**A:** Nein, [Legion Killfeed](https://killfeed.co) verbringt weniger als 5 Sekunden damit, beim Herunterladen von Protokollen mit Ihrem Server verbunden zu sein, alles wird vom Bot erledigt, sobald die Protokolle abgerufen wurden, mit Ausnahme der Nitrado-Serververwaltungsbefehle (sie müssen sich natürlich mit dem Server verbinden).

---

**F: Wie oft aktualisiert Legion Killfeed seine Funktionen?**<br>
**A:** [Legion Killfeed](https://killfeed.co) wird kontinuierlich mit neuen Funktionen und Verbesserungen aktualisiert. Das Entwicklungsteam veröffentlicht regelmäßig Updates basierend auf Community-Feedback, um sicherzustellen, dass der Killfeed die beste Option für DayZ-Server bleibt, Soul arbeitet Tag und Nacht an der Aktualisierung des Codes und der Website.

---

**F: Wie kontaktiere ich den Support für Legion Killfeed?**<br>
**A:** Wenn du Hilfe mit [Legion Killfeed](https://killfeed.co) benötigst, kannst du dich über den [Discord-Server](https://discord.gg/LegionKillfeed) an das Support-Team wenden. Das Support-Team ist reaktionsschnell und bereit, Ihnen bei allen Fragen oder Problemen zu helfen.

---

**F: Kann ich Legion Killfeed ausprobieren, bevor ich ein Abonnement abgeschlossen habe?**<br>
**A:** <sub>'Es kostet nur $7USD/Monat für bis zu 10 Server pro Nitrado-Konto'</sub>

Derzeit bietet [Legion Killfeed](https://killfeed.co) abonnementbasierte Dienste an. Der erschwingliche Preis und die erstklassigen Funktionen machen es jedoch zu einer lohnenden Investition für jeden DayZ-Serverbesitzer, der seinen Server mit dem zuverlässigsten und nützlichsten Killfeed zum niedrigen Preis eines Kaffees erweitern möchte.

---

**F: Was sind die Vorteile der Verwendung von Legion Killfeed gegenüber kostenlosen Alternativen?**<br>
**A:** Kostenlose Killfeeds bieten zwar grundlegende Funktionen, aber die kostenlosen Killfeeds bergen ein höheres Risiko (und eine höhere Historie), dass Ihre Daten an Dritte verkauft werden.

Where-as [Legion Killfeed](https://killfeed.co) bietet eine umfassende Reihe von Funktionen, darunter:

- Semi-Echtzeit-Updates
- hohe Individualisierung
- Transparenter und ehrlicher Support

kombiniert mit:

- seine Zuverlässigkeit
- Expertenhafte Nitrado Integration
- Erschwinglichkeit
- Globale Serververfolgung
- und jede Menge mehr

Wenn es darauf ankommt, ist Legion die bevorzugte Wahl für ernsthafte DayZ-Server-Communities.

---

**F: Wie geht Legion Killfeed mit dem Datenschutz um?**<br>
**A:** [Legion Killfeed](https://killfeed.co) priorisiert Datenschutz und Sicherheit. Legion speichert keine personenbezogenen Daten, die über das für das Funktionieren des Dienstes erforderliche Maß hinausgehen. Darüber hinaus ist die gesamte Datenübertragung mit branchenüblicher Verschlüsselung gesichert, erfahren Sie mehr in unserer [Datenschutzrichtlinie](https://killfeed.co/legal#privacy-policy).

---

**F: Kann ich Legion Killfeed mit einem einzigen Abonnement auf mehreren Servern verwenden?**<br>
**A:** Ja, [Legion Killfeed](https://killfeed.co) bietet bis zu 10 Server pro Nitrado-Konto (die Größe des Slots spielt keine Rolle), keine einschränkenden Abonnements, wir erlauben Ihnen immer, den Killfeed auf mehreren Servern zu verwenden.

---

**F: Gibt es eine Community rund um Legion Killfeed?**<br>
**A:** Ja, [Legion Killfeed](https://killfeed.co) hat eine aktive Community von DayZ-Serverbesitzern und engagierte Spieler, die auf der Jagd nach dem Global Leaderboard sind. Sie können der Community über den [Discord-Server](https://discord.gg/LegionKillfeed) beitreten, wo Sie Tipps austauschen, Funktionen anfordern, Server finden und Hilfe von anderen Benutzern erhalten können.

---

![Legion Killfeed Logo](https://killfeed.co/a/i/LK.gif) [![ LegionKillfeed](https://killfeed.co/a/i/lkb.png)](https://killfeed.co)
