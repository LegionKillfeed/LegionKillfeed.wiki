# [Comandi slash di Legion Killfeed](https://killfeed.co/commands)
![Legion Killfeed is rated the best](https://i.ibb.co/VYG3WVvg/Legion-Best.png)

### Proprietario
| Comando | Descrizione |
|---------|---------|
| `/reset stats player` | Cancella le statistiche di un giocatore. [ATTENZIONE: questa operazione non può essere annullata!!!]|
| `/reset stats server` | Cancella le statistiche di un server. [ATTENZIONE: questa operazione non può essere annullata!!!]|

### Setup
| Comando | Descrizione |
|---------|---------|
| `/setup token` | Aggiungi server usando un token Nitrado (SOLO UTENTE TOKEN)|
| `/setup channels` | Configurazione automatica (creazione canale + permessi canale) richiesta per attivare killfeed (SOLO UTENTE TOKEN)|
| `/setup activate` | Riattiva il processo killfeed se per qualsiasi motivo è stato disattivato dal bot. (SOLO UTENTE TOKEN)|
| `/set discord` | Assegna server Discord (SOLO UTENTE TOKEN)|

### Impostazioni aggiuntive
| Comando | Descrizione |
|---------|---------|
| `/settings channels assign` | Assegna feed al canale (Admin+)|
| `/settings channels create` | Aggiungi un canale dall'elenco dei canali per il tuo server selezionato (Admin+)|
| `/settings flag_logs` | Segnala i log di build su un canale separato (Admin)|
| `/legion autostart` | riavvia automaticamente il tuo server se è fermo per 10 minuti|

### Admin
| Comando | Descrizione |
|---------|---------|
| `/admin tracker` | Traccia l'utilizzo dei comandi|

### Impostazioni per Killfeed (Admin)
| Comando | Descrizione |
|---------|---------|
| `/settings view` | Visualizza le impostazioni del tuo server nel database di Legion.|
| `/settings admin roles` | Aggiungi l'autorizzazione Killfeed a un ruolo Discord da un elenco di autorizzazioni (Admin)|
| `/settings linked role` | Ruolo assegnato ai membri quando collegano il loro account|
| `/settings feeds clean` | Abilita/disabilita i messaggi di eliminazione per Stato, Mappe di calore, Classifiche|
| `/settings economy` | Tutte le impostazioni economiche eccetto le taglie|
| `/settings bounty` | Assegna l'importo di taglia predefinito ai tuoi server (necessario per abilitare il canale taglia)|
| `/settings plon` | Abilita/disabilita l'uso da parte dei giocatori di `/plon` | comando|
| `/settings set_plon_prefix` | cambia il prefisso al conteggio del canale vocale online dei giocatori|
| `/logs autofeed` | Assegna canale di download automatico dei registri|

### Stile
| Comando | Descrizione |
|---------|---------|
| `/legion colors view` | Guarda quali colori sono disponibili per gli incorporamenti|
| `/legion colors assign` | Assegna il colore di incorporamento da visualizzare negli incorporamenti laddove non ci sia un colore di incorporamento predefinito|
| `/settings add logo` | Aggiungi o rimuovi un logo tramite URL per un server selezionato da visualizzare negli incorporamenti ovunque ci sia uno slot immagine disponibile|
| `/settings locations` | Impostazioni posizione per più feed *molte opzioni* (amministratore)|

### Opzioni rinomina (amministratore)
| Comando | Descrizione |
|---------|---------|
| `/settings rename` | Cambia il nome del server nel killfeed|
| `/server details edit` | Cambia il nome/la descrizione del server|
| `/server details view` | Visualizza il nome e la descrizione del server + altri dettagli|

### Scheduler (funziona solo Damage)
| Comando | Descrizione |
|---------|---------|
| `/schedule server restarts` | Pianifica i riavvii automatici del server tramite bot. (WIP)|
| `/schedule damage cancel` | Annulla il pianificatore automatico dei danni di base (Admin)|
| `/schedule damage activated` | Imposta giorno, ora e fuso orario per l'attivazione dei danni di base (Admin)|
| `/schedule damage disabled` | Imposta giorno, ora e fuso orario per la disattivazione dei danni di base (Admin)|

### Ban automatico mappa completa
| Comando | Descrizione |
|---------|---------|
| `/settings mode autoban` | Ban automatico all'uccisione, Ban automatico alla morte, Nessun ban automatico (Admin)|
| `/settings mode ignore` | Gamertag autorizzati a uccidere quando il ban automatico è attivo (Moderatore)|

### Trader/Shoppi (Trader + Moderatore + Admin + Fondatore + Proprietario) (BUGGATO AL MOMENTO)
| Comando | Descrizione |
|---------|---------|
| `/shoppi admin location` | Imposta la posizione del commerciante per gli oggetti da generare o disabilita per consentire ovunque|
| `/shoppi admin status` | Visualizza lo stato di Shoppi, ordini in sospeso, ecc.|
| `/shoppi config start` | Invia file di configurazione per il commerciante in arrivo|
| `/shoppi config setup` | Imposta la configurazione (richiede un file) e assegna i canali per il commerciante|
| `/shoppi config colour` | Imposta il colore degli incorporamenti|
| `/shoppi config restarts` | Imposta il tempo tra i riavvii e se il bot si riavvia o meno|

### Modifica file Types.xml
| Comando | Descrizione |
|---------|---------|
| `/types local validate` | Convalida file XML locale (file locale, non sul server)|
| `/types local boost` | Esegui un aumento di massa di tutti i valori nominali e minimi fino a 'x' quantità, ad esempio, aumenta da 100 a 1000 (file locale, non sul server)|
| `/types local edit` | Modifica in blocco del file Types.XML locale per categoria, tag, utilizzo o valore. (file locale, non sul server)|
| `/types server boost` | Esegui un aumento di massa di tutti i valori nominali e minimi fino a 'x' quantità, ad esempio, aumenta da 100 a 1000 (codice server live)|
| `/updates` | Confronta i tuoi file con l'ultima versione di github e ottieni un elenco degli elementi mancanti dai tuoi file (utile per gli aggiornamenti)|

### Staff
| Comando | Descrizione |
|---------|---------|
| `/admin getid` | Ottieni l'ID di un membro (solitamente utilizzato per gli sviluppatori)|
| `/admin search` | Cerca un gamertag o un membro|
| `/admin plocs` | Posizioni attuali dei giocatori online|
| `/admin force link` | Forza il collegamento del Discord di qualcuno al suo gamertag|
| `/admin force unlink` | Forza lo scollegamento del Discord di un membro dal suo gamertag|
| `/base damage` | Attiva/disattiva il danno alla base e al contenitore sul tuo server|
| `/car_wipe` | Questo comando esegue una cancellazione dell'auto, il server si riavvia due volte|
| `/last locations` | Ultime 20 posizioni per un gamertag|
| `/legion embed` | Invia un messaggio in un embed (deve essere inferiore a 4000 caratteri)|
| `/logs download current` | Scarica il file di registro corrente|
| `/logs download kills` | Scarica il file di registro corrente solo kill|
| `/logs download all` | Scarica tutti i file di registro|
| `/status` | Ottieni l'ultimo riavvio e lo stato di tutti i server|

### Economia
| Comando | Descrizione |
|---------|---------|
| `/economy amoney user` | Consente a un amministratore di dare o rimuovere denaro dall'account di un utente.|
| `/economy amoney all` | Consente a un amministratore di dare o rimuovere denaro da tutti gli account collegati.|
| `/economy amoney reset` | Consente a un amministratore di cancellare denaro su.|
| `/economy amoney default` | Consente a un amministratore di assegnare saldi predefiniti.|

### Modifica file
| Comando | Descrizione |
|---------|---------|
| `/gameplay edit` | Modifica il tuo file cfggameplay.json per il server selezionato (Aggiungi o Rimuovi) file di spawn di equipaggiamento/oggetto nel file cfggameplay.json|
| `/admin spawner add` | Aggiungi oggetti da spawnare tramite Events.xml e CfgEventSpawns.xml|
| `/admin spawner remove` | Rimuovi oggetti da spawn tramite Events.xml e CfgEventSpawns.xml|
| `/generate teleports` | Posiziona 2 oggetti separati dove vuoi che siano la posizione del teletrasporto e la posizione sicura|
| `/generate qrcode` | Fornisci un URL, le coordinate e seleziona l'orientamento della bussola per ottenere un codice QR scansionabile nel gioco|

### Interfaccia Web di Nitrado
| Comando | Descrizione |
|---------|---------|
| `/webinterface update` | Opzioni di aggiornamento sull'interfaccia web di Nitrado|
| `/webinterface tasks list` | Visualizza le attività automatiche gestite da Nitrado sui tuoi server|
| `/webinterface tasks add` | Aggiungi attività automatiche gestite da Nitrado|
| `/webinterface tasks delete` | Elimina le attività automatiche gestite da Nitrado dal tuo server|
| `/webinterface upload` | Carica il file nella cartella sul tuo server|
| `/webinterface download` | Scarica il file da qualsiasi cartella sul tuo server|
| `/legion restart` | Riavvia il tuo server|
| `/legion stop` | Arresta il tuo server|
| `/legion remove` | Rimuovi il file di arresto/riavvio|
| `/legion restartloop` | Interrompi un ciclo di riavvio per il tuo server|

### Radar di base
| Comando | Descrizione |
|---------|---------|
| `/base radar add` | Crea un radar di base per il server selezionato|
| `/base radar edit` | Modifica un radar di base per il server selezionato|
| `/base radar delete` | Elimina un radar di base dal server selezionato|
| `/base radar list` | Elenca i radar di base per il server selezionato|

### Trader/Shoppi
| Comando | Descrizione |
|---------|---------|
| `/shoppi mode` | Abilita/disabilita l'uso di Shoppi Auto Trader|
| `/shoppi items` | Invia dettagli oggetto, allegati, munizioni, caricatori|
| `/shoppi pricing` | Invia i prezzi al canale del trader|

### Mappe termiche
| Comando | Descrizione |
|---------|---------|
| `/heatmap Kills` | Mappa termica uccisioni PVP|
| `/heatmap Damage` | Mappa termica danni PVP|
| `/heatmap Locations` | Heatmap delle posizioni dei giocatori|
| `/heatmap Pinmap` | Mappa precisa delle posizioni dei giocatori|
| `/heatmap Nitrado Usage` | Utilizzo CPU/Ram|

### Gatekeeper (+ Proprietario + Fondatore)
| Comando | Descrizione |
|---------|---------|
| `/add info_whitelist` | Nessuna descrizione fornita.|
| `/add upload_whitelist` | Carica un file per aggiungere gamertag alla whitelist|
| `/remove rebuild_whitelist` | Ricostruisci whitelist|

### Banning
| Comando | Descrizione |
|---------|---------|
| `/add ban` | Ban gamertag/gamertag|
| `/remove ban` | Sban gamertag/gamertag|
| `/view bans` | Visualizza banlist|

### Whitelisting
| Comando | Descrizione |
|---------|---------|
| `/add whitelist` | Inserisci gamertag/gamertag nella whitelist|
| `/remove whitelist` | Rimuovi gamertag/gamertag dalla whitelist|
| `/view whitelist` | Visualizza whitelist|

### Priorità
| Comando | Descrizione |
|---------|---------|
| `/add priority` | Dai priorità a gamertag/gamertag|
| `/remove priority` | Rimuovi priorità a gamertag/gamertag|
| `/view priority` | Visualizza elenco priorità|

### Generale (nessun permesso richiesto)
| Comando | Descrizione |
|---------|---------|
| `/subscribe` | Prezzo abbonamento Premium Legion Killfeed|
| `/help` | Seleziona una categoria per visualizzare i comandi di aiuto|
| `/info` | Informazioni bot|
| `/killfeed advert` | Pubblicità Legion Killfeed|
| `/killfeed support` | Ottieni un invito Discord per il supporto Discord di Legion Killfeed|
| `/bug` | Invia un report di bug agli sviluppatori|
| `/fight` | Sfida un utente a un combattimento, il perdente verrà messo fuori gioco.|
| `/godmode` | Un falso comando 'God Mode' per i lol|
| `/plon` | Giocatori online (la risposta è lenta per la precisione)|
| `/locate` | Invia al giocatore collegato tramite DM la sua ultima posizione registrata|
| `/last restart` | Ottieni l'ultimo riavvio, il prossimo riavvio e i giocatori attualmente online|

### Statistiche
| Comando | Descrizione |
|---------|---------|
| `/global` | Classifiche globali|
| `/leaderboard` | Classifica del server|
| `/link` | Collega il tuo Discord al tuo gamertag|
| `/unlink` | Scollega il tuo Discord dal tuo gamertag|
| `/stats` | Ottieni statistiche per il tuo server selezionato|
| `/mine` | Ottieni statistiche per il tuo server selezionato|

### Invii
| Comando | Descrizione |
|---------|---------|
| `/legion submit suggestion` | Invia un suggerimento/richiesta di funzionalità per killfeed al discord di Legion|
| `/legion submit roast` | Invia `Death Roasts` | per insulti alle vittime al discord di Legion|

### Shoppi/Trader (comandi del giocatore) BUGATO ADESSO
| Comando | Descrizione |
|---------|---------|
| `/shoppi cart add` | Aggiungi articoli al carrello prima del pagamento|
| `/shoppi cart clear` | Rimuovi articoli/articoli dal carrello prima del pagamento|
| `/shoppi cart view` | Visualizza gli articoli nel carrello prima del pagamento|
| `/shoppi cart checkout` | Pagamento con carrello (paga e carica json)|
| `/shoppi delivery` | Imposta le coordinate per gli articoli da generare|

### Ignora base (proprietario base e moderatori+)
| Comando | Descrizione |
|---------|---------|
| `/base ignore add` | Aggiungi un gamertag all'elenco ignorati del radar di base|
| `/base ignore remove` | Rimuovi un gamertag dall'elenco ignorati del radar di base|
| `/base ignore info` | Elenca le informazioni del radar di base del tuo attuale canale radar di base.|

### Denaro (deve essere nel canale economy)
| Comando | Descrizione |
|---------|---------|
| `/economy help` | Visualizza l'elenco dei comandi e una breve descrizione.|
| `/economy leaderboard` | Classifica economy (solo membri collegati)|

### Servizi bancari (membri collegati)
| Comando | Descrizione |
|---------|---------|
| `/pay` | Paga qualcuno (deve aver giocato sul server)|
| `/withdraw` | Preleva denaro dalla banca del tuo server correlato|
| `/deposit` | Deposita denaro nella tua banca|
| `/bal` | Controlla il tuo saldo|

### Guadagno (membri collegati)
| Comando | Descrizione |
|---------|---------|
| `/daily` | Richiedi la tua ricompensa giornaliera|
| `/fish` | Vai a pescare per guadagnare soldi|
| `/work` | Lavora per guadagnare soldi|
| `/rob` | Ruba fino al 50 percento di denaro da un altro utente|

### Gioco d'azzardo (membri collegati)
| Comando | Descrizione |
|---------|---------|
| `/slots` | Gioca alle slot|
| `/roulette` | Gioca a una partita di roulette|
| `/rps` | Gioca a una partita di sasso-carta-forbici|
| `/blackjack` | Gioca a una partita di blackjack|
| `/diceroll` | Gioca a una partita di lancio di dadi|

### Taglie (devono essere nel canale economico)
| Comando | Descrizione |
|---------|-------------|
| `/bounty add` | Aggiungi una taglia a qualcuno|
| `/bounty view` | Visualizza l'elenco delle taglie dei server|
| `/bounty pay` | Paga una taglia, la tua o quella di qualcun altro|

[![LegionKillfeed](https://killfeed.co/a/i/lkb.png)](https://killfeed.co) ![Logo Legion Killfeed](https://killfeed.co/a/i/LK.gif)

## [Sito web Killfeed](https://killfeed.co/)
## [Comandi](https://killfeed.co/commands)
## [FAQ](https://killfeed.co/faqs)
## [Legale](https://killfeed.co/legal)
## [Strumento per economia e trader](https://killfeed.co/tools)
## [Video tutorial](https://killfeed.co/videos)

# FAQ Domande frequenti - Legion Killfeed

## Cos'è un killfeed in DayZ? Un killfeed è una funzionalità che traccia e mostra le uccisioni, le morti e altri eventi significativi del gioco in semi-tempo reale. I killfeed sono comunemente usati sui server DayZ per fornire ai giocatori informazioni sulle attività correlate al combattimento.

## Perché dovrei usare un killfeed per il mio server DayZ?
L'uso di un killfeed come [Legion Killfeed](https://killfeed.co) migliora l'esperienza del giocatore offrendo trasparenza e migliorando la gestione del server. Aiuta gli amministratori a monitorare le attività di gioco e consente ai giocatori di tenere traccia delle proprie prestazioni.

## In che modo Legion Killfeed si differenzia dagli altri killfeed?
Legion Killfeed, disponibile su [Killfeed.co](https://killfeed.co), è il killfeed più avanzato e affidabile per i server DayZ. Offre aggiornamenti in semi-tempo reale, funzionalità personalizzabili e un'integrazione perfetta con Discord, rendendolo la scelta migliore per le community DayZ sia PS4/PS5 che Xbox.

## Posso personalizzare gli eventi tracciati da Legion Killfeed?
Sì, [Legion Killfeed](https://killfeed.co) è altamente personalizzabile. Puoi configurare quali eventi vengono tracciati, come uccisioni, morti e bottini. Inoltre, puoi personalizzare gli incorporamenti di killfeed con il logo del tuo server e il colore dell'incorporamento.

## Come faccio a configurare Legion Killfeed sul mio server DayZ?
Configurare [Legion Killfeed](https://killfeed.co) è semplice. Dopo esserti iscritto al servizio, un bot discord ti aggiungerà automaticamente un ruolo che verrà rilevato da Legion, che attiverà i comandi per il tuo account e riceverai un DM con una guida di configurazione dettagliata. Il processo di configurazione è semplice, due comandi e il bot fa la maggior parte del lavoro.

## Legion elimina qualcosa?
Assolutamente no! [Legion Killfeed](https://killfeed.co) è progettato solo per creare canali, gli unici messaggi che elimina sono i suoi e questo solo per ridurre lo spam. Legion non è in grado di accedere ai messaggi perché non ha [intenti dei messaggi](https://support-dev.discord.com/hc/en-us/articles/4404772028055-Message-Content-Privileged-Intent-FAQ) abilitati, senza quegli intenti il ​​nostro bot vede solo i membri, il che è necessario per il collegamento, l'assegnazione dell'amministratore, l'aggiunta di ruoli, ecc.

## Posso usare Legion Killfeed con altri bot e strumenti DayZ?
Sì, [Legion Killfeed](https://killfeed.co) non può influenzare in alcun modo un altro bot.

## Legion Killfeed influenza le prestazioni del server? No, [Legion Killfeed](https://killfeed.co) impiega meno di 5 secondi per connettersi al tuo server quando scarica i log, tutto è gestito dal bot quando i log vengono recuperati, tranne i comandi di gestione del server Nitrado (che ovviamente devono connettersi al server).

## Con quale frequenza Legion Killfeed aggiorna le sue funzionalità?
[Legion Killfeed](https://killfeed.co) viene costantemente aggiornato con nuove funzionalità e miglioramenti. Il team di sviluppo rilascia regolarmente aggiornamenti in base al feedback della community per garantire che Killfeed rimanga la migliore opzione per i server DayZ, Soul lavora giorno e notte per aggiornare il codice e il sito web.

## Come posso contattare l'assistenza per Legion Killfeed?
Se hai bisogno di assistenza con [Legion Killfeed](https://killfeed.co), puoi contattare il team di assistenza tramite il [server Discord](https://discord.gg/LegionKillfeed). Il team di assistenza è reattivo e pronto ad aiutarti con qualsiasi domanda o problema tu possa avere.

## Posso provare Legion Killfeed prima di abbonarmi?
Attualmente, [Legion Killfeed](https://killfeed.co) offre servizi in abbonamento. Tuttavia, i prezzi accessibili e le funzionalità di prima qualità lo rendono un investimento utile per qualsiasi proprietario di server DayZ che desideri migliorare il proprio server con un killfeed professionale, il minimo è di $ 7USD.

## Quali sono i vantaggi dell'utilizzo di Legion Killfeed rispetto alle alternative gratuite?
Mentre i killfeed gratuiti possono offrire funzionalità di base, [Legion Killfeed](https://killfeed.co) fornisce un set completo di funzionalità, tra cui aggiornamenti semi-in tempo reale, elevata personalizzazione e supporto professionale. La sua affidabilità e la perfetta integrazione con Discord lo rendono la scelta preferita per gli amministratori di server DayZ seri, inoltre le alternative gratuite hanno un rischio maggiore di vendere i tuoi dati a terze parti e le altre preoccupazioni che le circondano.

## In che modo Legion Killfeed gestisce la privacy dei dati?
[Legion Killfeed](https://killfeed.co) dà priorità alla privacy e alla sicurezza dei dati. Non memorizza dati personali oltre a quanto necessario per il funzionamento del servizio. Inoltre, tutta la trasmissione dei dati è protetta con crittografia standard del settore.

## Posso usare Legion Killfeed su più server con un singolo abbonamento?

Sì, [Legion Killfeed](https://killfeed.co) offre piani di abbonamento flessibili che ti consentono di usare il killfeed su più server. Controlla i dettagli dell'abbonamento sul sito Web per maggiori informazioni sul supporto multi-server.

## Come si integra Legion Killfeed con Discord?

[Legion Killfeed](https://killfeed.co) si integra con Discord inviando notifiche semi-in tempo reale direttamente ai canali designati del tuo server. Ciò consente ai giocatori e agli amministratori di rimanere informati sugli eventi di gioco, anche quando non hanno effettuato l'accesso al gioco.

## Esiste una community attorno a Legion Killfeed?

Sì, [Legion Killfeed](https://killfeed.co) ha una community attiva di proprietari di server DayZ e giocatori. Puoi unirti alla community tramite il [server Discord](https://discord.gg/LegionKillfeed), dove puoi condividere suggerimenti, richiedere funzionalità e ricevere aiuto da altri utenti.

## Come faccio a iniziare con Legion Killfeed?
Per iniziare con [Legion Killfeed](https://killfeed.co), visita semplicemente il sito Web, scegli un piano di abbonamento e segui le istruzioni di installazione. Sarai operativo con il miglior killfeed di DayZ in pochissimo tempo!

## [Sito web Killfeed](https://killfeed.co/)
## [Comandi](https://killfeed.co/commands)
## [FAQ](https://killfeed.co/faqs)
## [Legale](https://killfeed.co/legal)
## [Strumento per economia e trader](https://killfeed.co/tools)
## [Tutorial video](https://killfeed.co/videos)

![Legion Killfeed is rated the best](https://i.ibb.co/VYG3WVvg/Legion-Best.png)