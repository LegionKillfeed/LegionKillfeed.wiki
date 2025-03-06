# [Legion Killfeed](https://killfeed.co) Wiki

Benvenuto nel **Wiki di Legion Killfeed**, la tua risorsa di riferimento per comprendere e utilizzare tutte le funzionalità del bot. Qui troverai documentazione su comandi, guide all'installazione, domande frequenti e altro ancora.

## Per iniziare

- [Come configurare il bot] (#how-to-set-up-the-bot)
- [Domande frequenti e suggerimenti](#faqs)

---

### Come configurare il bot

- ➥ Diventa un membro Discord di 'Legion Killfeed'
- ➥ Vai su [Sito Web di Ko-Fi](https://Ko-Fi.com "Fai clic per aprire il sito Web di Ko-Fi") e crea un account
- ➥ Collega il tuo  account "Ko-Fi" al tuo  account "discord" [Impostazioni discord](https://ko-fi.com/Discord/Settings "Fai clic per aprire il sito Web delle impostazioni Ko-Fi")
- ➥ Iscriviti su [Ko-Fi](https://ko-fi.com/LegionKillfeed/tiers "Clicca per aprire il sito web Ko-Fi")

**Su Nitrado:**

- Il mio account ⬎
- [Portale per sviluppatori](https://server.nitrado.net/eng/developer/tokens) ⬎
- Gettoni di lunga vita ⬎
- Login ⬎
- Solo servizio di spunta ⬎
- Token nome (qualsiasi cosa) ⬎
- Copia il token e usa `/setup token NITRADO_TOKEN`
- Se il token ha successo, fai `/setup channels` e il bot spiega il resto.

### ['Invito bot'](https://discord.com/oauth2/authorize?client_id=1122337769008680971 "Clicca per aggiungere il bot al tuo server")

---

## Comandi

### Solo per abbonati

| Comando | Descrizione |
|---------|-------------|
| `/ripristina statistiche giocatore` | Cancella le statistiche di un giocatore. [ATTENZIONE: Questo non può essere annullato!!]|
| `/ripristina il server delle statistiche` | Cancella le statistiche di un server. [ATTENZIONE: Questo non può essere annullato!!]|

### Impostazione

| Comando | Descrizione |
|---------|-------------|
| `/token di configurazione` |  Aggiungi Server/i utilizzando un Token Nitrado (TOKEN USER ONLY)|
| `/configura canali` |  Configurazione automatizzata (creazione del canale + permanenti del canale) necessaria per attivare killfeed (TOKEN USER ONLY)|
| `/setup activate` |  Riattiva il processo di killfeed se per qualsiasi motivo è stato disattivato dal bot. (SOLO UTENTE TOKEN)|
| `/set discord` |  Assegna il server discord (SOLO UTENTE TOKEN)|

### Impostazioni aggiuntive

| Comando | Descrizione |
|---------|-------------|
| `/impostazioni assegnazione canali` |  Assegna il feed al canale (Admin+)|
| `/impostazioni canali crea` |  Aggiungi un canale dall'elenco dei canali per il server selezionato (Admin+)|
| `/settings flag_logs` |  Contrassegnare i log di compilazione per separare il canale (amministratore)|
| `/Avvio automatico di Legion` |  Riavvia automaticamente il server se fermato per 10 minuti|

---

### Amministratore

| Comando | Descrizione |
|---------|-------------|
| `/admin tracker` | Tenere traccia dell'utilizzo dei comandi|

### Impostazioni per Killfeed (Admin)

| Comando | Descrizione |
|---------|-------------|
| `/visualizzazione impostazioni` |  Visualizza le impostazioni del tuo server nel database di Legion.|
| `/settings ruoli di amministratore` |  Aggiungi l'autorizzazione killfeed a un ruolo discord da un elenco di autorizzazioni (Admin)|
| `/settings ruolo collegato` |  Ruolo assegnato ai membri quando collegano il loro account|
| `/impostazioni alimenta pulito` |  Abilita/Disabilita i messaggi di eliminazione per Stato, Mappe di calore, Classifiche|
| `/impostazioni economia` |  Tutte le impostazioni economiche tranne le taglie|
| `/impostazioni bounty` |  Assegna ai tuoi server l'importo predefinito della ricompensa (necessario per abilitare il canale della ricompensa)|
| `/settings plon` |  Abilita/Disabilita l'uso del  comando `/plon` da parte dei giocatori|
| `/impostazioni set_plon_prefix` |  Cambia il prefisso in Conteggio canali vocali online dei giocatori|
| `/logs autofeed` |  Assegna canale di download automatico dei registri|

### Stile

| Comando | Descrizione |
|---------|-------------|
| `/Visualizzazione colori legione` | Guarda quali colori abbiamo a disposizione per gli inserti|
| `/Assegna i colori della legione` | Assegna il colore di incorporamento da visualizzare sugli incorporamenti ovunque non sia presente un colore di incorporamento predefinito|
| `/impostazioni aggiungi logo` | Aggiungi o rimuovi un logo tramite URL per un server selezionato da visualizzare sugli incorporamenti ovunque sia disponibile uno slot per immagini di riserva|
| `/impostazioni posizioni` | Impostazioni di posizione per più feed *molte opzioni* (Amministratore)|

### Opzioni di rinomina (amministratore)

| Comando | Descrizione |
|---------|-------------|
| `/impostazioni rinomina` | Cambia il nome del server nel killfeed|
| `/modifica dettagli server` | Cambia nome/descrizione del server|
| `/visualizzazione dettagli server` | Visualizza il nome e la descrizione del server + altri dettagli |

### Scheduler (solo il danno funziona)

| Comando | Descrizione |
|---------|-------------|
| `/pianifica il riavvio del server` | Pianifica il riavvio automatico del server tramite bot. (WIP)|
| `/programmare l'annullamento dei danni` | Annulla il pianificatore automatico dei danni base (Admin)|
| `/programma danni abilitati` | Imposta il giorno, l'ora e il fuso orario per l'attivazione del danno base (Admin)|
| `/programmare i danni disabilitati` | Imposta il giorno, l'ora e il fuso orario in cui disattivare il danno base (Admin)|

### Ban automatico della mappa completa

| Comando | Descrizione |
|---------|-------------|
| `/impostazioni modalità autoban` | Autoban in caso di uccisione, Autoban in caso di morte, No Autoban (Admin)|
| `/impostazioni modalità ignora` | Gamertag che possono uccidere quando il ban automatico è attivo (Moderatore)|

### Trader/Shoppi (Trader + Moderatore + Amministratore + Fondatore + Proprietario) (BUGGATO IN QUESTO MOMENTO)

| Comando | Descrizione |
|---------|-------------|
| `/shoppi admin location` | Imposta la posizione del commerciante per gli oggetti da generare o disabilitare per consentirli ovunque|
| `/shoppi admin status` | Visualizza lo stato di Shoppi, gli ordini in sospeso, ecc|
| `/shoppi config start` | Invia i file di configurazione per il trader che sarà presto |
| `/shoppi configurazione configurazione` | Imposta la configurazione (richiede un file) e assegna i canali per il trader|
| `/shoppi config colore` | Imposta il colore degli inserti|
| `/shoppi config si riavvia` | Imposta il tempo tra i riavvii e se il bot si riavvia o meno|

### Types.xml Modifica dei file

| Comando | Descrizione |
|---------|-------------|
| `/types local validate` | Convalida file XML locale (file locale, non sul server)|
| `/types local boost` | Aumento di massa di tutti i nominali e minuti a un importo 'x', ad esempio, aumento da 100 a 1000 (file locale, non sul server)|
| `/types modifica locale` | Modifica in blocco del file di Types.XML locale per categoria, tag, utilizzo o valore. (File locale, non sul server)|
| `/tipi potenziamento del server` | Aumento di massa di tutti i nominali e minuti a un importo 'x', ad esempio, aumento da 100 a 1000 (codice server live)|
| `/aggiornamenti` | Confronta i tuoi file con l'ultima versione di github e ottieni un elenco di elementi mancanti dai tuoi file (utile per gli aggiornamenti)|

---

### Personale

| Comando | Descrizione |
|---------|-------------|
| `/admin getid` | Ottieni l'ID di un membro (solitamente utilizzato per gli sviluppatori)|
| `/admin cerca` | Cerca un gamertag o un membro|
| `/admin plocs` | Posizioni attuali dei giocatori online|
| `/collegamento forzato dell'amministratore` | Forza il collegamento della discordia di qualcuno al suo gamertag|
| `/admin forza il collegamento` | Forza lo scollegamento di un membro della discordia dal loro gamertag|
| `/danno base` | Attiva/disattiva i danni alla base e al contenitore sul tuo server |
| «/car_wipe» | Questo comando esegue una cancellazione dell'auto, il server si riavvia due volte|
| `/ultime località` | Ultime 20 posizioni per un gamertag|
| `/legion embed` | Invio di un messaggio in un incorporamento (deve contenere meno di 4000 caratteri)|
| `/logs scarica corrente` | Scarica il file di registro corrente|
| `/logs download uccide` | Scarica il file di registro delle uccisioni attuali|
| `/logs scarica tutto` | Scarica tutti i file di registro|
| `/status` | Ottenere l'ultimo riavvio e lo stato di tutti i server|

### Economia

| Comando | Descrizione |
|---------|-------------|
| `/economy amoney user` | Consente a un amministratore di dare o rimuovere denaro dall'account di un utente.|
| `/economia amoney all` | Consente a un amministratore di dare o rimuovere denaro da tutti gli account collegati.|
| `/Ripristino dell'economia e dei soldi` | Consente a un amministratore di cancellare denaro.|
| `/economia amoney default` | Consente a un amministratore di assegnare saldi predefiniti.|

### Modifica dei file

| Comando | Descrizione |
|---------|-------------|
| `/modifica del gameplay` | Modifica il file cfggameplay.json per il server selezionato (Aggiungi o Rimuovi) genera file di ingranaggi/generatori di oggetti nel file cfggameplay.json|
| `/admin spawner aggiunge` | Aggiungi oggetti per spawnare tramite Events.xml e CfgEventSpawns.xml|
| `/admin spawner remove` | Rimuovi gli oggetti dallo spawn tramite Events.xml e CfgEventSpawns.xml|
| `/genera teleporti` | Posiziona 2 oggetti separati dove vuoi che sia la posizione del teletrasporto e la posizione sicura|
| `/genera qrcode` | Fornisci un URL, le coordinate e seleziona l'orientamento della bussola per ottenere un cartello con codice QR scansionabile nel gioco |

### L'interfaccia web di Nitrado

| Comando | Descrizione |
|---------|-------------|
| `/aggiornamento interfaccia web` | Opzioni di aggiornamento sull'interfaccia web di Nitrado|
| `/elenco delle attività dell'interfaccia web` | Visualizza i tuoi server Attività automatizzate gestite da Nitrado|
| `/attività di interfaccia web aggiungi` | Aggiungi le attività automatizzate gestite da Nitrado|
| `/webinterface tasks delete` | Elimina le attività automatizzate gestite da Nitrado dal tuo server|
| `/caricamento dell'interfaccia web` | Carica il file nella cartella sul tuo server|
| `/download dell'interfaccia web` | Scarica il file da qualsiasi cartella sul tuo server|
| `/riavvio della legione` | Riavvia il tuo server|
| `/legione fermarsi` | Arresta il tuo server|
| `/legione rimuovi` | Rimuovi il file di arresto/riavvio|
| `/legion restartloop` | Interrompi un ciclo di riavvio per il tuo server|

### Radar di base

| Comando | Descrizione |
|---------|-------------|
| `/base radar aggiungi` | Crea un radar di base per il server selezionato|
| `/base radar modifica` | Modifica di un radar di base per il server selezionato|
| `/base radar cancella` | Eliminazione di un radar di base dal server selezionato|
| `/elenco radar di base` | Elenca i radar di base per il server selezionato|

### Commerciante/Negozio

| Comando | Descrizione |
|---------|-------------|
| `/shoppi modalità` | Abilita/Disabilita l'uso di Shoppi Auto Trader|
| `/shoppi items` | Invia dettagli dell'articolo, allegati, munizioni, caricatori|
| `/shoppi prezzi` | Invia i prezzi al canale trader|

### Mappe di calore

| Comando | Descrizione |
|---------|-------------|
| `/heatmap uccide` |  Il PVP uccide la mappa di calore|
| `/heatmap Danno` |  Mappa termica dei danni PVP|
| `/heatmap Posizioni` |  Mappa di calore delle posizioni dei giocatori|
| `/heatmap Pinmap` |  Mappa precisa delle posizioni dei giocatori|
| `/heatmap Utilizzo di Nitrado` |  Utilizzo CPU/RAM|

---

### Guardiano (+Moderatore +Proprietario +Fondatore)

### Varie

| Comando | Descrizione |
|---------|-------------|
| `/aggiungi info_whitelist` | Nessuna descrizione fornita.|
| `/aggiungi upload_whitelist` | Carica un file per aggiungere gamertag alla whitelist|
| `/remove rebuild_whitelist` | Ricostruisci la whitelist|

### Divieto

| Comando | Descrizione |
|---------|-------------|
| `/aggiungi ban` | Vieta gamertag/gamertag|
| `/rimuovi il divieto` | Sblocca gamertag/gamertag|
| `/visualizza i divieti` | Visualizza la lista delle banlist|

### Lista bianca

| Comando | Descrizione |
|---------|-------------|
| `/aggiungi whitelist` | Whitelist gamertag/gamertag|
| `/rimuovi whitelist` | Sblocca gamertag/gamertag|
| `/visualizza whitelist` | Visualizza Whitelist|

### Priorità

| Comando | Descrizione |
|---------|-------------|
| `/aggiungi priorità` | Dai la priorità a gamertag/gamertag|
| `/rimuovi priorità` | Gamertag non prioritario/gamertag|
| `/visualizza priorità` | Visualizza l'elenco delle priorità|

---

### Generale (non sono necessarie permanenti)

| Comando | Descrizione |
|---------|-------------|
| `/iscriviti` | Prezzo dell'abbonamento Legion Killfeed Premium|
| `/aiuto` | Seleziona una categoria per visualizzare i comandi della guida|
| `/info` | Informazioni sul bot|
| `/killfeed annuncio` | Pubblicità Legion Killfeed|
| `/killfeed supporto` | Ricevi un invito discord al discord Support di Legion Killfeed|
| `/bug` | Invia una segnalazione di bug agli sviluppatori|
| `/combattere` | Sfida un utente a combattere, il perdente sarà scaduto.|
| `/godmode` | Un falso comando "God Mode" per i lol|
| `/plon` | Giocatori online (la risposta è lenta per la precisione)|
| `/localizza` | DM ha collegato il giocatore la sua ultima posizione registrata|
| `/ultimo riavvio` | Ottieni online l'ultimo riavvio, il prossimo riavvio e i giocatori attuali |

### Statistiche

| Comando | Descrizione |
|---------|-------------|
| `/globale` | Classifiche globali|
| `/leaderboard` | Classifica del server|
| `/collegamento` | Collega la tua discordia al tuo gamertag|
| `/scollega` | Scollega la tua discordia dal tuo gamertag|
| `/stats` | Ottieni statistiche per il server selezionato|
| `/mio` | Ottieni statistiche per il server selezionato|

### Contributi

| Comando | Descrizione |
|---------|-------------|
| `/legion invia suggerimento` | Invia un suggerimento/richiesta di funzionalità killfeed al discord di Legion|
| `/legione sottometti arrosto` | Invia "Death Roasts" per gli insulti delle vittime alla discordia di Legion|

### Shoppi/Trader (Comandi del giocatore) BUGGATO IN QUESTO MOMENTO

| Comando | Descrizione |
|---------|-------------|
| `/shoppi carrello aggiungi` | Aggiungi articoli al carrello prima del checkout|
| `/shoppi carrello clear` | Rimuovi articoli/articoli dal carrello prima del checkout|
| `/shoppi visualizzazione carrello` | Visualizza gli articoli nel carrello prima del checkout|
| `/shoppi checkout carrello` | Checkout con carrello (Paga e carica json)|
| `/shoppi consegna` | Imposta le coordinate per gli oggetti da generare|

### Base Ignore (Proprietario della Base e Moderatori+)

| Comando | Descrizione |
|---------|-------------|
| `/base ignora aggiungi` | Aggiungere un gamertag all'elenco di base del radar ignorato|
| `/base ignora rimuovi` | Rimozione di un gamertag dall'elenco dei radar ignorati di base|
| `/base ignora informazioni` | Elenca le informazioni sul radar di base del tuo canale attuale.|

### Denaro (deve essere nel canale economico)

| Comando | Descrizione |
|---------|-------------|
| `/aiuto all'economia` | Visualizza l'elenco dei comandi e una breve descrizione.|
| `/classifica dell'economia` | Classifica Economia (solo per i membri collegati)|

### Operazioni bancarie (membri collegati)

| Comando | Descrizione |
|---------|-------------|
| `/paga` | Paga qualcuno (deve aver giocato al server)|
| «/ritiro» | Preleva denaro dalla banca del tuo server di riferimento|
| `/deposito` | Deposita denaro sulla tua banca|
| `/bal` | Controlla il tuo saldo|

### Guadagnare (Membri Collegati)

| Comando | Descrizione |
|---------|-------------|
| `/giornaliero` | Richiedi la tua ricompensa giornaliera|
| `/pesce` | Vai a pescare per guadagnare soldi|
| `/lavoro` | Lavora per guadagnare soldi|
| `/rob` | Deruba fino al 50% di denaro da un altro utente|

### Giochi d'azzardo (Membri collegati)

| Comando | Descrizione |
|---------|-------------|
| `/slots` | Gioca alle slot|
| `/roulette` | Gioca a una partita di roulette|
| `/rps` | Gioca a sasso-carta-forbici|
| `/blackjack` | Gioca a blackjack|
| `/diceroll` | Gioca a un gioco di lancio di dadi|

### Taglie (devono essere nel canale economico)

| Comando | Descrizione |
|---------|-------------|
| `/bounty add` | Aggiungi una taglia a qualcuno|
| `/vista taglie` | Visualizza l'elenco delle taglie dei server|
| `/bounty pay` | Paga una taglia, tua o di qualcun altro|

---

### <a name="faqs">FAQ Domande Frequenti</a>

---

**Q: Come si configura il bot?**<br>
**A: [#! !️ istruzioni !!️](https://discord.com/channels/1122399232414990438/1296259339220287529) ha i passaggi esatti descritti in 7 lingue e collegamenti ai luoghi appropriati**

> [!NOTE]
> Non aprire un ticket per chiedere come configurarlo, a meno che non si verifichino problemi

> [!CAUTION]
> Aprire un ticket e non dire nulla ti farà ottenere un timeout di una settimana.

> [!WARNING]
> Il ping del personale nei ticket sarà accolto con rabbia, siamo già nel ticket, risponderemo quando possiamo.
---

**Q: C'è un commerciante?**<br>
**A: C'è un bug con questa funzione che causa un errore, è in fase di correzione ma è una funzionalità codificata in modo molto complesso, quindi ci vuole un po' di tempo per risolvere il problema, nel frattempo abbiamo soluzioni alternative che gli amministratori possono fare:**

> [!NOTE]
> `/admin spawner add selection: xcoord: ycoord: zcoord: item: lifetime: eventname: nominal: maxamount: minamount: restock:` <sub>è creare un evento tramite discord direttamente nei tuoi file</sub>
> `/admin spawer remove eventname:EXACT EVENT NAME`  <sub>per rimuoverlo dai tuoi file</sub>

> [!NOTE]
> `/webinterface upload file: folder:` <sub>per caricare un file JSON personalizzato sul tuo server<sub>
>
> `/gameplay edit choice: option: filename:` <sub>per aggiungere il nuovo file json all'ObjectSpawnerArr in cfggameplay.json<sub>
---

**Q: Quali caratteristiche ha Legion Killfeed?**<br>
**A: Non esiste ancora un elenco completo delle funzionalità, ma la maggior parte di esse è elencata in [#features](https://discord.com/channels/1122399232414990438/1130522659017465966)**

- Abbiamo la maggior parte delle funzionalità di tutti i concorrenti
- Abbiamo oltre 150 comandi discord

> [!NOTE]
> La nostra dashboard è attualmente in fase di sviluppo
---

**Q: Esiste uno scheduler?**<br>
**A: Ce ne sarà uno che aiuterà a risolvere il problema con il trader**
> [!WARNING]
> Attualmente, tutti i comandi di pianificazione visualizzati in discord non funzioneranno fino al completamento.
---

**Q: Mi sembra che il killfeed sia lento?**<br>
**A: Il killfeed è sempre ritardato solo dalla lentezza di Nitrado nell'aggiornare i log, controlliamo la presenza di nuovi log ogni 4-7 minuti, che viene mostrato in [#killfeed-loop](https://discord.com/channels/1122399232414990438/1122435730271113258) (canale visibile solo agli abbonati e al loro staff)**

> [!NOTE]
> Se sono trascorsi più di 15 minuti da quando un messaggio è stato pubblicato in quel canale, segnalalo alla nostra attenzione e i ritardi verranno immediatamente esaminati se uno sviluppatore è online.
---

**Q: Perché Soul è uno stronzo/maleducato/un cazzo?**<br>
**A: Ci sono molte ragioni per cui potresti "pensare" che  Soul sia uno stronzo, non ha intenzione di sembrare uno stronzo o di apparire scortese (la maggior parte delle volte).**

- È australiano, è così che parla la maggior parte degli australiani
- È solo diretto e crudo/senza filtri

> [!NOTE]
> Se sta eseguendo il debug di un problema mentre ti risponde, sta anche controllando:
>
> - il file di log del bot
> - l'utilizzo del comando
> - la banca dati e
> - il codice
> - tutto in una volta, per questo spesso la sua velocità di risposta è vista come scortese

> [!CAUTION]
> Lui impreca, è un adulto, superalo, non insulta nessuno, usa parolacce per esprimere frustrazione o fastidio

> [!WARNING]
> ha l'ADHD, la maggior parte delle persone con ADHD ha problemi a comunicare correttamente e spesso ha problemi:
>
> - capire cosa dicono gli altri
> - ricordare i dettagli
> - comprendere le sfumature sociali
> - organizzare i pensieri
> - rimanere concentrati durante le conversazioni
>
---

**Q: Il mio server ha esaurito il tempo, come faccio a riattivare il killfeed?**<br>
**A: Attualmente, devi fare `/setup token` poi `/setup activate` per riattivarlo**

> [!NOTE]
> Il  comando `/setup new` non lo aggiungerà più poiché è stato abusato per aggirare il pagamento dell'abbonamento.
---

**Q: Perché uno dei miei membri è stato inserito nella lista nera del bot?**<br>
**A: Potrebbero esserci una serie di motivi, la maggior parte delle persone nella lista nera ha entrambi;**

- Ha minacciato il personale qui
- Ha minacciato i membri del personale, i familiari,
- Sono stati sorpresi a usare dispositivi di imbroglio per aumentare le loro statistiche (come un crono)
- Hanno utilizzato il killfeed poi alla fine dei loro abbonamenti hanno richiesto un rimborso tramite PayPal
- Violato i nostri [ToS](https://killfeed.co/legal#terms-of-service).

> [!WARNING]
> Queste persone non avranno mai più accesso ai nostri servizi, è colpa loro e non verranno fatti compromessi.
---

**Q: Perché mi dice di abbonarmi se l'ho già fatto?**<br>
**A: Ci sono diversi motivi per cui potresti ricevere questo messaggio, controlla tutto quanto segue prima di aprire un ticket.**

- Il tuo account discord è collegato al tuo account ko-fi?
  - Se non lo linka [qui](https://ko-fi.com/Discord/Settings)
- Eri un membro di discord al momento dell'iscrizione o prima di provare a utilizzare il token?
  - Se non lo eri, apri un ticket [qui](https://discord.com/channels/1122399232414990438/1138583694517489764) e chiedi a uno sviluppatore di controllare la tua attivazione

> [!NOTE]
> Se tutto è attivo ma ricevi ancora l'errore, ad esempio da un comando, potrebbe essere che non ti trovi nel canale assegnato per quei comandi, il messaggio di sottoscrizione è una risposta di fallback su alcuni comandi, li stiamo aggiornando per essere accurati all'errore.
---

**Q: Come si configura il sistema di ticket?**<br>
**A: Il sistema di ticket si elimina automaticamente se non è completamente configurato correttamente, una volta terminato:**

- `/tickets setup panel` & `/tickets setup welcome` & `/ticket setup style` fai `/tickets setup finish'
>
> - il bot creerà un:
> - categoria
> - canale ticket
> - Canale archivio

> [!NOTE]
>
> - Il pannello dei ticket è il messaggio che si utilizza per aprire i ticket
> - Il primo messaggio nel ticket è il Pannello di benvenuto

![ticket-system.png](https://i.postimg.cc/tCvbTtQY/ticket-system.png)

> [!NOTE]
> Quando si aprono sono solo thread privati
> Viene eseguito il ping del ruolo del ticket, che aggiunge il personale al thread privato
> Solo gli amministratori e il proprietario possono aggiungere persone a un ticket, ma per farlo basta eseguire un ping di qualcuno e viene aggiunto

> [!WARNING]
> Il ping di un ruolo aggiungerà tutti i membri con il ruolo al ticket

---

**Q: Che cos'è un killfeed in DayZ?**<br>
**A:** Killfeed è una funzione che tiene traccia e mostra le uccisioni dei giocatori, le morti e altri eventi di gioco significativi in tempo semi-reale. I feed delle uccisioni sono comunemente usati sui server DayZ per fornire ai giocatori informazioni sulle attività relative al combattimento.

---

**Q: Perché dovrei usare un killfeed per il mio server DayZ?**<br>
**A:** L'utilizzo di un killfeed come [Legion Killfeed](https://killfeed.co) ha molti vantaggi come:

> - Migliora l'esperienza del giocatore
> - Migliorare la gestione dei server
> - Aiuta gli amministratori a monitorare le attività di gioco
> - Consente ai giocatori di tenere traccia delle proprie prestazioni

---

**Q: In che modo il Feed uccisioni di Legion differisce dagli altri feed uccisioni?**<br>
**A:** Legion Killfeed, disponibile su [Killfeed.co](https://killfeed.co), è il killfeed più avanzato e affidabile per i server DayZ. Alcune delle sue caratteristiche principali includono:

- Aggiornamenti quasi in tempo reale
- Stile di incorporamento personalizzabile
- Caratteristiche uniche e geniali
- Perfetta integrazione con Discord
- Sistema di ticket integrato
- Supporto di esperti
- Accumula di più

Rendendolo la scelta migliore per le comunità PS4/PS5 e Xbox DayZ, come si può vedere dalle legittime [Recensioni di Trustpilot](https://www.trustpilot.com/review/killfeed.co).

---

**Q: Posso personalizzare gli eventi monitorati da Legion Killfeed?**<br>
**A:** Sì, [Legion Killfeed](https://killfeed.co) è altamente personalizzabile. È possibile configurare gli eventi da rilevare, ad esempio:

- Uccisioni
- decessi
- teleporti
- inconscio/cosciente
- connessione
- e accumula più feed

Inoltre, puoi personalizzare gli incorporamenti del killfeed con il logo del tuo server e il colore dell'embed.

---

**Q: Come faccio a configurare il Killfeed di Legion sul mio server DayZ?**<br>
**A:** La configurazione di [Legion Killfeed](https://killfeed.co) è programmata in modo avanzato per essere estremamente semplice purché vengano seguiti i passaggi. Dopo esserti abbonato al servizio e aver collegato il tuo account discord al tuo [account Ko-Fi](https://ko-fi.com/Discord/Settings), il bot discord di Ko-Fi ti aggiungerà un ruolo in [Discord di Legion](https://discord.gg/LegionKillfeed) che verrà rilevato da **Legion** che attiverà il `/setup token` per il tuo account e riceverai un DM con una guida dettagliata alla configurazione. Il processo di configurazione è semplice, sono solo due comandi e il bot fa la maggior parte del lavoro.

> [!WARNING]
> Devi assicurarti di collegare assolutamente, al 100% il tuo [account discord al tuo account Ko-Fi](https://ko-fi.com/Discord/Settings), questo passaggio viene spesso perso.
> <sub>Se hai bisogno di aiuto, apri un ticket!</sub>

---

**Q: Legion cancella qualcosa?**<br>
**A:** Assolutamente no! [Legion Killfeed](https://killfeed.co) è progettato solo per creare canali, gli unici messaggi che elimina sono i suoi e questo è solo per ridurre lo spam. Legion non è in grado di accedere ai messaggi in quanto non ha [intenti del messaggio](https://support-dev.discord.com/hc/en-us/articles/4404772028055-Message-Content-Privileged-Intent-FAQ) abilitati, senza tali intenti il nostro bot vede solo i membri necessari per il collegamento, l'assegnazione dell'amministratore, l'aggiunta di ruoli, ecc.

---

**Q: Posso usare il Killfeed di Legion con altri bot e strumenti di DayZ?**<br>
**A:** Sì, [Legion Killfeed](https://killfeed.co) non può influenzare in alcun modo un altro bot.

---

**Q: Legion Killfeed influisce sulle prestazioni del server?**<br>
**A:** No, [Legion Killfeed](https://killfeed.co) trascorre meno di 5 secondi connesso al tuo server quando scarica i log, tutto viene gestito dal bot una volta recuperati i log, tranne i comandi di gestione del server Nitrado (ovviamente devono connettersi al server).

---

**Q: Con quale frequenza Legion Killfeed aggiorna le sue funzionalità?**<br>
**A:** [Legion Killfeed](https://killfeed.co) viene continuamente aggiornato con nuove funzionalità e miglioramenti. Il team di sviluppo rilascia regolarmente aggiornamenti basati sul feedback della comunità per garantire che il killfeed rimanga l'opzione migliore per i server DayZ, Soul funziona giorno e notte aggiornando il codice e il sito web.

---

**Q: Come posso contattare l'assistenza per Legion Killfeed?**<br>
**A:** Se hai bisogno di assistenza con [Legion Killfeed](https://killfeed.co), puoi contattare il team di supporto tramite il [server Discord](https://discord.gg/LegionKillfeed). Il team di supporto è reattivo e pronto ad aiutarti con qualsiasi domanda o problema tu possa avere.

---

**Q: Posso provare Legion Killfeed prima di iscrivermi?**<br>
**A:** <sub>'È solo $7USD/mese per un massimo di 10 server per dell'account Nitrado</sub >

Attualmente, [Legion Killfeed](https://killfeed.co) offre servizi basati su abbonamento. Tuttavia, il prezzo accessibile e le funzionalità di prim'ordine lo rendono un investimento utile per qualsiasi proprietario di server DayZ che desideri migliorare il proprio server con il killfeed più affidabile e utile, al prezzo basso di un caffè.

---

**Q: Quali sono i vantaggi dell'utilizzo di Legion Killfeed rispetto alle alternative gratuite?**<br>
**A:** I feed di uccisioni gratuiti possono offrire funzionalità di base, ma i feed di uccisioni gratuiti hanno un rischio maggiore (e la storia) di vendere i tuoi dati a terzi.

Where-as [Legion Killfeed](https://killfeed.co) fornisce un set completo di funzionalità, tra cui:

- aggiornamenti semi-in tempo reale
- elevata personalizzazione
- Supporto trasparente e onesto

combinato con:

- la sua affidabilità
- Integrazione esperta con Nitrado
- convenienza
- Tracciamento globale dei server
- e un sacco di altro

In fin dei conti, Legion è la scelta preferita per le comunità di server DayZ serie.

---

**Q: In che modo Legion Killfeed gestisce la privacy dei dati?**<br>
**A:** [Legion Killfeed](https://killfeed.co) dà priorità alla privacy e alla sicurezza dei dati. Legion non memorizza i dati personali oltre a quanto necessario per il funzionamento del servizio. Inoltre, tutta la trasmissione dei dati è protetta con crittografia standard del settore, scopri di più leggendo la nostra [Informativa sulla privacy](https://killfeed.co/legal#privacy-policy).

---

**Q: Posso usare Legion Killfeed su più server con un unico abbonamento?**<br>
**A:** Sì, [Legion Killfeed](https://killfeed.co) offre fino a 10 server per account Nitrado (la dimensione dello slot non ha importanza), nessun piano di abbonamento restrittivo, ti permettiamo sempre di utilizzare il killfeed su più server.

---

**Q: C'è una comunità intorno a Legion Killfeed?**<br>
**A:** Sì, [Legion Killfeed](https://killfeed.co) ha una community attiva di proprietari di server DayZ e si dedica a dare la caccia ai giocatori della classifica globale. Puoi unirti alla community tramite il [server Discord](https://discord.gg/LegionKillfeed), dove puoi condividere suggerimenti, richiedere funzionalità, trovare server e ottenere aiuto da altri utenti.

---

![Logo Legion Killfeed](https://killfeed.co/a/i/LK.gif) [![ LegionKillfeed](https://killfeed.co/a/i/lkb.png)](https://killfeed.co)
