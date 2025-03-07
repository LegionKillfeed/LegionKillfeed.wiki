# [Legion Killfeed](https://killfeed.co) Wiki

Bienvenue sur le **Legion Killfeed Wiki**, votre ressource incontournable pour comprendre et utiliser toutes les fonctionnalités du bot. Vous y trouverez de la documentation sur les commandes, des guides de configuration, des FAQ, etc.

<a name="getting-started"></a>

## Mise en route

- [Comment configurer le bot](#how-pour-configurer-le-bot)
- [FAQ et conseils](#faqs)

---

<a name="how-to-setup-bot"></a>

### Comment configurer le bot

- ➥ Être un membre Discord de `Legion Killfeed`
- ➥ Allez sur [Le site Web de Ko-Fi](https://Ko-Fi.com "Cliquez pour ouvrir le site Web de Ko-Fi") et créez un compte
- ➥ Associez votre  compte `Ko-Fi` à votre  compte `discord`  [Paramètres Discord](https://ko-fi.com/Discord/Settings " Cliquez pour ouvrir le site Web des paramètres Ko-Fi ")
- ➥ Abonnez-vous sur [Ko-Fi](https://ko-fi.com/LegionKillfeed/tiers " Cliquez pour ouvrir le site Web de Ko-Fi ")

**Sur Nitrado :**

- Mon compte ⬎
- [Portail des développeurs](https://server.nitrado.net/eng/developer/tokens) ⬎
- Jetons de longue durée ⬎
- Connexion ⬎
- Service de tique UNIQUEMENT ⬎
- Jeton de nom (n'importe quoi) ⬎
- Copiez le jeton et utilisez `/setup token NITRADO_TOKEN`
- Si le jeton réussit, faites `/setup channels` et le bot vous explique le reste.

<a name="bot-invite"></a>

### [`Bot Invite`](https://discord.com/oauth2/authorize?client_id=1122337769008680971 " Cliquez pour ajouter un bot à votre serveur ")

---

<a name="commands"></a>

## Commandes

<a name="subscriber-only"></a>

### Réservé aux abonnés

| Commande | Descriptif |
|---------|-------------|
| `/reset stats player` | Effacer les statistiques d'un joueur. [AVERTISSEMENT : cela ne peut pas être annulé !!]|
| `/reset stats server` | Effacer les statistiques d'un serveur. [AVERTISSEMENT : cela ne peut pas être annulé !!]|

<a name="subscriber-setup"></a>

### Mise en place

| Commande | Descriptif |
|---------|-------------|
| `/setup token` |  Ajouter un ou plusieurs serveurs à l'aide d'un jeton Nitrado (UTILISATEUR DE JETON UNIQUEMENT)|
| `/setup channels` |  Configuration automatisée (création de canal + perms de canal) requise pour activer killfeed (TOKEN USER ONLY)|
| `/setup activate` |  Réactivez le processus killfeed si, pour une raison quelconque, il a été désactivé par le bot. (UTILISATEUR DE JETON UNIQUEMENT)|
| `/set discord` |  Attribuer un serveur discord (UTILISATEUR TOKEN UNIQUEMENT)|

<a name="subscriber-additional"></a>

### Paramètres supplémentaires

| Commande | Descriptif |
|---------|-------------|
| `/settings channels assign` |  Attribuer un flux à un canal (Admin+)|
| `/settings channels create` |  Ajouter un canal à partir de la liste des canaux de votre serveur sélectionné (Admin+)|
| `/settings flag_logs` |  Marquer les journaux de compilation sur un canal séparé (Admin)|
| `/legion autostart` |  Redémarrez automatiquement votre serveur si vous êtes arrêté pendant 10 minutes |

---

<a name="admin"></a>

### Administrateur

| Commande | Descriptif |
|---------|-------------|
| `/admin tracker` | Suivre l'utilisation des commandes|

<a name="killfeed-settings"></a>

### Paramètres pour Killfeed (Admin)

| Commande | Descriptif |
|---------|-------------|
| `/settings view` |  Consultez les paramètres de votre serveur dans la base de données de Legion.|
| `/settings admin roles` |  Ajouter l'autorisation killfeed à un rôle discord à partir d'une liste d'autorisations (Admin)|
| `/settings linked role` |  Rôle attribué aux membres lorsqu'ils associent leur compte|
| `/settings feeds clean` |  Activer/désactiver les messages de purge pour les statuts, les cartes thermiques, les classements|
| `/settings economy` |  Tous les paramètres économiques sauf les primes|
| `/settings bounty` |  Attribuer le montant de la prime par défaut de votre serveur (requis pour activer le canal de prime)|
| `/settings plon` |  Activer/désactiver l'utilisation de la  commande `/plon` |
| `/settings set_plon_prefix` |  Remplacez le préfixe par le nombre de canaux vocaux en ligne des lecteurs|
| `/logs autofeed` |  Attribuer un canal de journaux de téléchargement automatique|

<a name="server-styling"></a>

### Coiffage

| Commande | Descriptif |
|---------|-------------|
| `/legion colours view` | Découvrez les couleurs que nous avons disponibles pour les embeds|
| `/legion colours assign`  | Attribuez une couleur d'intégration à afficher sur les intégrations lorsqu'il n'y a pas de couleur d'intégration prédéfinie|
| `/settings add logo` | Ajouter ou supprimer un logo via l'URL d'un serveur sélectionné à afficher sur les intégrations chaque fois qu'il y a un emplacement d'image disponible |
| `/settings locations` | Paramètres de localisation pour plusieurs flux *beaucoup d'options* (Admin)|

<a name="server-naming"></a>

### Options de renommage (Admin)

| Commande | Descriptif |
|---------|-------------|
| `/settings rename` | Changer le nom du serveur dans le killfeed|
| `/server details edit` | Changer le nom/la description du serveur|
| `/server details view` | Voir le nom et la description du serveur + d'autres détails|

<a name="scheduler"></a>

### Planificateur (uniquement en cas de dommages)

| Commande | Descriptif |
|---------|-------------|
| `/schedule server restarts` | Planifiez des redémarrages automatiques du serveur via un bot. (WIP)|
| `/schedule damage cancel` | Annuler le planificateur automatique de dommages de base (Admin)|
| `/schedule damage enabled` | Définir le jour, l'heure et le fuseau horaire pour activer les dégâts de base (Admin)|
| `/schedule damage disabled` | Définir le jour, l'heure et le fuseau horaire pour désactiver les dégâts de base (Admin)|

<a name="pve-autoban"></a>

### Interdiction automatique de la carte complète

| Commande | Descriptif |
|---------|-------------|
| `/settings mode autoban` | Interdiction automatique en cas d'élimination, interdiction automatique en cas de mort, pas d'interdiction automatique (admin)|
| `/settings mode ignore` | Gamertags autorisés à tuer lorsque le bannissement automatique est activé (Modérateur)|

<a name="shoppi-config"></a>

### Trader/Shoppi (Trader + Modérateur + Admin + Fondateur + Propriétaire) (BUGGED EN CE MOMENT)

| Commande | Descriptif |
|---------|-------------|
| `/shoppi admin location` | Définir l'emplacement du commerçant pour que les objets apparaissent ou désactiver pour autoriser n'importe où|
| `/shoppi admin status` | Voir l'état Shoppi, les commandes en attente, etc.|
| `/shoppi config start` | Envoie des fichiers de configuration pour le trader qui arrive bientôt|
| `/shoppi config setup` | Configurer la configuration (nécessite un fichier) et attribuer des canaux pour le trader|
| `/shoppi config colour` | Définir la couleur des encastrements|
| `/shoppi config restarts` | Définir le temps entre les redémarrages et si le bot redémarre ou non|

<a name="types-editing"></a>

### Édition de fichiers Types.xml

| Commande | Descriptif |
|---------|-------------|
| `/types local validate` | Valider le fichier XML local (fichier local, pas sur le serveur)|
| `/types local boost` | Amplifier en masse tous les nominaux et minutes jusqu'à la quantité 'x', par exemple, augmenter de 100 à 1000 (fichier local, pas sur le serveur)|
| `/types local edit` | Modifiez en bloc le fichier Types.XML local par catégorie, balise, utilisation ou valeur. (Fichier local, pas sur le serveur)|
| `/types server boost` | Amplifiez en masse tous les nominaux et minutes jusqu'à 'x', par exemple, boostez de 100 à 1000 (code du serveur en direct)|
| `/updates` | Comparez vos fichiers avec la dernière version de github et obtenez une liste des éléments manquants de vos fichiers (utile pour les mises à jour)|

---

<a name="staff"></a>

### Personnel

| Commande | Descriptif |
|---------|-------------|
| `/admin getid` | Obtenir l'ID d'un membre (Généralement utilisé pour les développeurs)|
| `/admin search` | Rechercher un gamertag ou un membre|
| `/admin plocs` | Emplacements actuels des joueurs en ligne|
| `/admin force link` | Forcer le lien entre le discord d'une personne et son gamertag|
| `/admin force unlink` | Forcer le dissoci d'un membre Discord de son gamertag|
| `/base damage` | Activer/désactiver les dommages à la base et au conteneur sur votre serveur|
| `/car_wipe` | Cette commande effectue un effacement de la voiture, le serveur redémarre deux fois|
| `/last locations` | 20 derniers emplacements pour un gamertag|
| `/legion embed` | Envoyer un message dans un embed (doit comporter moins de 4000 caractères)|
| `/logs download current` | Télécharger le fichier journal actuel|
| `/logs download kills` | Télécharger le fichier journal Current Kills Only|
| `/logs download all` | Télécharger tous les fichiers journaux|
| `/status` | Obtenir le dernier redémarrage et l'état de tous les serveurs|

<a name="economy"></a>

### Économie

| Commande | Descriptif |
|---------|-------------|
| `/economy amoney user` | Permet à un administrateur de donner ou de retirer de l'argent du compte d'un utilisateur.|
| `/economy amoney all` | Permet à un administrateur de donner ou de retirer de l'argent de tous les comptes liés.|
| `/economy amoney reset` | Permet à un administrateur d'effacer de l'argent.|
| `/economy amoney default` | Permet à un administrateur d'attribuer des soldes par défaut.|

<a name="file-editing"></a>

### Édition de fichiers

| Commande | Descriptif |
|---------|-------------|
| `/gameplay edit` | Modifiez votre fichier cfggameplay.json pour votre serveur sélectionné (Ajouter ou Supprimer) Spawn Gear/Object Spawner files dans le fichier cfggameplay.json|
| `/admin spawner add` | Ajouter des objets à réapparaître via Events.xml & CfgEventSpawns.xml|
| `/admin spawner remove` | Supprimer des objets du point d'apparition via Events.xml & CfgEventSpawns.xml|
| `/generate teleports` | Placez 2 objets distincts là où vous voulez que l'emplacement de téléportation soit et l'emplacement sûr |
| `/generate qrcode` | Fournissez une URL, des coordonnées et sélectionnez l'orientation de votre boussole pour obtenir un code QR scannable dans le jeu Sign|

<a name="nitrado-interface"></a>

### L'interface Web de Nitrado

| Commande | Descriptif |
|---------|-------------|
| `/webinterface update` | Options de mise à jour sur l'interface web de Nitrado|
| `/webinterface tasks list` | Affichage de vos serveurs Tâches automatisées gérées par Nitrado|
| `/webinterface tasks add` | Ajouter des tâches automatisées gérées par Nitrado|
| `/webinterface tasks delete` | Supprimer les tâches automatisées gérées par Nitrado de votre serveur|
| `/webinterface upload` | Télécharger le fichier dans un dossier sur votre serveur|
| `/webinterface download` | Télécharger le fichier à partir de n'importe quel dossier de votre serveur|
| `/legion restart` | Redémarrez votre serveur|
| `/legion stop` | Arrêtez votre serveur|
| `/legion remove` | Supprimer le fichier d'arrêt/redémarrage|
| `/legion restartloop` | Rompre une boucle de redémarrage pour votre serveur|

<a name="base-radar-admin"></a>

### Radar de base

| Commande | Descriptif |
|---------|-------------|
| `/base radar add` | Créer un radar de base pour le serveur sélectionné|
| `/base radar edit` | Modifier un radar de base pour le serveur sélectionné|
| `/base radar delete` | Supprimer un radar de base du serveur sélectionné|
| `/base radar list` | Liste des radars de base pour le serveur sélectionné|

<a name="shoppi"></a>

### Commerçant/Shoppi

| Commande | Descriptif |
|---------|-------------|
| `/shoppi mode` | Activer/désactiver l'utilisation de Shoppi Auto Trader|
| `/shoppi items` | Envoie des détails sur les objets, des pièces jointes, des munitions, des chargeurs|
| `/shoppi pricing` | Envoie les prix au canal des traders|

<a name="heatmaps"></a>

### Cartes thermiques

| Commande | Descriptif |
|---------|-------------|
| `/heatmap Kills` |  Heatmap des tues PVP|
| `/heatmap Damage` |  Carte thermique des dégâts JcJ|
| `/heatmap Locations` |  Carte thermique des emplacements des joueurs|
| `/heatmap Pinmap` |  Carte précise des emplacements des joueurs|
| `/heatmap Nitrado Usage` |  Utilisation du processeur/de la RAM|

---

### Gardien (+Modérateur + Propriétaire + Fondateur)

<a name="gatekeeper"></a>

### Divers

| Commande | Descriptif |
|---------|-------------|
| `/add info_whitelist` | Aucune description fournie.|
| `/add upload_whitelist` | Télécharger un fichier pour ajouter des gamertags à la liste blanche|
| `/remove rebuild_whitelist` | Reconstruire la liste blanche|

<a name="banning"></a>

### Bannissement

| Commande | Descriptif |
|---------|-------------|
| `/add ban` | Bannir les gamertags|
| `/remove ban` | Débloquer le gamertag/gamertags|
| `/view bans` | Voir la liste de bannissement|

<a name="whitelisting"></a>

### Liste blanche

| Commande | Descriptif |
|---------|-------------|
| `/add whitelist` | Liste blanche gamertag/gamertags|
| `/remove whitelist` | Annuler la liste blanche des gamertags|
| `/view whitelist` | Voir la liste blanche|

<a name="priority"></a>

### Priorité

| Commande | Descriptif |
|---------|-------------|
| `/add priority` | Prioriser les gamertags|
| `/remove priority` | Gamertag(s) non prioritaire(s)|
| `/view priority` | Voir la liste des priorités|

---

<a name="general"></a>

### Général (aucune permanente nécessaire)

| Commande | Descriptif |
|---------|-------------|
| `/subscribe` | Prix de l'abonnement Premium à Legion Killfeed|
| `/help` | Sélectionnez une catégorie pour afficher les commandes d'aide|
| `/info` | Informations sur le bot|
| `/killfeed advert` | Publicité Legion Killfeed|
| `/killfeed support` | Obtenez une invitation discord sur le discord d'assistance de Legion Killfeed |
| `/bug` | Soumettre un rapport de bug aux développeurs|
| `/fight` | Défiez un utilisateur dans un combat, le perdant sera mis à l'arrêt.|
| `/godmode` | Une fausse commande 'God Mode' pour les lols|
| `/plon` | Joueurs en ligne (La réponse est lente pour plus de précision)|
| `/locate` | Joueur lié au MD son dernier emplacement enregistré|
| `/last restart` | Obtenez le dernier redémarrage, le prochain redémarrage et les joueurs actuels en ligne |

<a name="stats"></a>

### Statistiques

| Commande | Descriptif |
|---------|-------------|
| `/global` | Classements mondiaux|
| `/leaderboard` | Classement du serveur|
| `/link` | Lier votre discord à votre gamertag|
| `/unlink` | Dissocier votre discord de votre gamertag|
| `/stats` | Obtenir les statistiques du serveur sélectionné|
| `/mine` | Obtenir les statistiques du serveur sélectionné|

<a name="submit"></a>

### Soumissions

| Commande | Descriptif |
|---------|-------------|
| `/legion submit suggestion` | Envoyez une suggestion/demande de fonctionnalité sur le discord de Legion|
| `/legion submit roast` | Soumettez `Death Roasts` pour insultes de victime sur le discord de Legion|

<a name="trader"></a>

### Shoppi/Trader (commandes du joueur) BUGGED EN CE MOMENT

| Commande | Descriptif |
|---------|-------------|
| `/shoppi cart add` | Ajouter des articles au panier avant de passer à la caisse|
| `/shoppi cart clear` | Retirer des articles/articles du panier avant de passer à la caisse|
| `/shoppi cart view` | Voir les articles dans le panier avant de passer à la caisse|
| `/shoppi cart checkout` | Paiement avec panier (Pay & Upload json)|
| `/shoppi delivery` | Définir les coordonnées des objets à apparaître|

<a name="base-ignore"></a>

### Ignorer la base (propriétaire de la base et modérateurs+)

| Commande | Descriptif |
|---------|-------------|
| `/base ignore add` | Ajouter un gamertag à la liste d'ignorés du radar de base|
| `/base ignore remove` | Supprimer un gamertag de la liste d'ignorés du radar de base|
| `/base ignore info` | Répertoriez les informations sur le radar de base de votre canal actuel.|

<a name="money"></a>

### Argent (doit être dans le canal économique)

| Commande | Descriptif |
|---------|-------------|
| `/economy help` | Consultez la liste des commandes et une brève description.|
| `/economy leaderboard` | Classement économique (réservé aux membres liés)|

<a name="banking"></a>

### Banque (membres liés)

| Commande | Descriptif |
|---------|-------------|
| `/pay` | Payer quelqu'un (Doit avoir joué au serveur)|
| `/withdraw` | Retirer de l'argent de la banque de votre serveur associé|
| `/deposit` | Déposez de l'argent à votre banque|
| `/bal` | Vérifier votre solde|

<a name="earning"></a>

### Gain (membres liés)

| Commande | Descriptif |
|---------|-------------|
| `/daily` | Réclamez votre récompense quotidienne|
| `/fish` | Aller à la pêche pour gagner de l'argent|
| `/work` | Travailler pour gagner de l'argent|
| `/rob` | Voler jusqu'à 50 % de l'argent d'un autre utilisateur|

<a name="gambling"></a>

### Jeux d'argent et d'argent (membres liés)

| Commande | Descriptif |
|---------|-------------|
| `/slots` | Jouer aux machines à sous|
| `/roulette` | Jouer à la roulette|
| `/rps` | Jouez à une partie de pierre-papier-ciseaux|
| `/blackjack` | Jouer une partie de blackjack|
| `/diceroll` | Jouez à un jeu de lancer de dés|

<a name="bounties"></a>

### Primes (Doit être dans le canal économique)

| Commande | Descriptif |
|---------|-------------|
| `/bounty add` | Ajouter une prime à quelqu'un|
| `/bounty view` | Voir la liste des primes des serveurs|
| `/bounty pay` | Verser une prime, la vôtre ou celle de quelqu'un d'autre|

---

### <a name="faqs">FAQ Foire aux questions</a>

---

**Q: Comment puis-je configurer le bot ?**<br>
**A : [# ! !️ instructions !!️](https://discord.com/channels/1122399232414990438/1296259339220287529) a les étapes exactes décrites en 7 langues et des liens vers les endroits appropriés**

> [!NOTE]
> Veuillez ne pas ouvrir un ticket pour demander comment le configurer, sauf si vous rencontrez des problèmes

> [!CAUTION]
> Ouvrir un ticket et ne rien dire vous donnera une pause d'une semaine.

> [!WARNING]
> le personnel qui envoie un ping dans les tickets sera accueilli avec colère, nous sommes déjà dans le ticket, nous répondrons quand nous le pourrons.
---

**Q: Y a-t><-il un commerçant?**
**A:** Il y a un bug avec cette fonctionnalité provoquant un échec, il est en cours de correction mais c'est une fonctionnalité codée de manière très complexe, donc il faut un certain temps pour résoudre le problème, en attendant nous avons des solutions alternatives que les admins peuvent faire:

> [!NOTE]
> `/admin spawner add selection: xcoord: ycoord: zcoord: item: lifetime: eventname: nominal: maxamount: minamount: restock:` <sub>est de créer un événement via discord directement dans vos fichiers</sub>
> `/admin spawer remove eventname:EXACT EVENT NAME`  <sub>pour le supprimer de vos fichiers</sub>

> [!NOTE]
> `/webinterface upload file: folder:` <sub>pour télécharger un fichier json personnalisé sur votre serveur<sub>
>
> `/gameplay edit choice: option: filename:` <sub>pour ajouter le nouveau fichier json à l'ObjectSpawnerArr dans cfggameplay.json<sub>
---

**Q: Quelles sont les fonctionnalités de Legion Killfeed ?**<br>
**A:** Il n'existe pas encore de liste complète des fonctionnalités, mais la majorité d'entre elles sont répertoriées dans [#features](https://discord.com/channels/1122399232414990438/1130522659017465966)

- Nous avons la plupart des fonctionnalités de tous les concurrents
- Nous avons plus de 150 commandes discord

> [!NOTE]
> Notre tableau de bord est en cours de développement
---

**Q: Y a-t-il un planificateur ?**<br>
**A : Il y en aura un qui aidera à résoudre le problème avec le trader**
> [!CAUTION]
> Actuellement, toutes les commandes du planificateur qui s'affichent dans discord ne fonctionneront pas tant qu'elles ne seront pas terminées.
---

**Q: J'ai l'impression que le killfeed est lent ?**<br>
**A:** Le killfeed n'est retardé que par la lenteur de Nitrado à mettre à jour les journaux, nous vérifions les nouveaux journaux toutes les 4 à 7 minutes, ce qui est affiché en [#killfeed-loop](https://discord.com/channels/1122399232414990438/1122435730271113258) (canal visible uniquement par les abonnés et leur personnel)

> [!NOTE]
> Si cela fait  plus de 15 minutes qu'un message n'a pas été publié sur ce canal, portez-le à notre attention et les retards seront immédiatement examinés si un développeur est en ligne.
---

**Q: Pourquoi Soul est-il un trou du cul/grossier/un connard ?**<br>
**A:** Il y a de nombreuses raisons pour lesquelles vous pourriez « penser » que Soul est un trou du cul, il n'a pas l'intention de passer pour un connard ou de paraître grossier (la plupart du temps).

- Il est australien, c'est comme ça que la plupart des Australiens parlent
- Il est juste direct et brut/non filtré

> [!NOTE]
> S'il débogue un problème pendant qu'il vous répond, il vérifie également :
>
> - le fichier journal du bot
> - l'utilisation de la commande
> - la base de données et
> - le code
> - tout à la fois, à cause de cela, sa rapidité de réponse est souvent considérée comme impolie

> [!WARNING]
> Il jure, c'est un adulte, surmonte-toi, il n'insulte personne, il utilise des jurons pour exprimer sa frustration ou son agacement

> [!CAUTION]
> Il souffre de TDAH, la plupart des personnes atteintes de TDAH ont des problèmes de communication et ont souvent des problèmes :
>
> - Comprendre ce que les autres disent
> - Se souvenir des détails
> - Comprendre les nuances sociales
> - Organiser les pensées
> - rester concentré sur la tâche pendant les conversations
>
---

**Q: Mon serveur n'a plus de temps, comment puis-je réactiver le killfeed pour celui-ci ?**<br>
**A:** Actuellement, vous devez faire `think` puis `think` pour le réactiver

> [!NOTE]
> La  commande `/setup token` ne le rajoutera plus car il a été abusé pour contourner le paiement de l'abonnement.
---

**Q: Pourquoi l'un de mes membres est-il blacklisté du bot ?**<br>
**A:** Il pourrait y avoir un certain nombre de raisons, la plupart des personnes figurant sur la liste noire ont soit ;

- Menaces à l'endroit du personnel
- Menaces à l'encontre de membres du personnel, de membres de la famille
- Ont été pris en train d'utiliser des appareils de triche pour améliorer leurs statistiques (comme un cronos)
- Utilisé le killfeed puis à la fin de leur abonnement a demandé un remboursement via PayPal
- Enfreint nos [ToS](https://killfeed.co/legal#terms-of-service).

> [!WARNING]
> Ces personnes n'auront plus jamais accès à nos services, c'est de leur faute et aucun compromis ne sera fait.
---

**Q: Pourquoi me dit-il de m'abonner si je l'ai déjà fait ?**<br>
**A:** Il y a plusieurs raisons pour lesquelles vous pourriez recevoir ce message, vérifiez toutes les informations ci-dessous avant d'ouvrir un ticket.

- Votre compte Discord est-il lié à votre compte ko-fi ?
  - Sinon, liez-le [ici](https://ko-fi.com/Discord/Settings)
- Étiez-vous membre du discord au moment de votre inscription ou avant d'essayer d'utiliser le jeton ?
  - Si ce n'était pas le cas, ouvrez un ticket [ici](https://discord.com/channels/1122399232414990438/1138583694517489764) et demandez à un développeur de vérifier votre activation.

> [!NOTE]
> Si tout est actif mais que vous obtenez toujours l'erreur, comme par exemple, à partir d'une commande, il se peut que vous ne soyez pas dans le canal attribué à ces commandes, le message d'abonnement est une réponse de secours sur certaines commandes, nous les mettons à jour pour être précis à l'erreur.
---

**Q: Comment puis-je configurer le système de tickets ?**<br>
**A : Le système de tickets s'efface automatiquement s'il n'est pas entièrement configuré correctement, une fois que vous avez terminé :**

- `/setup activate` & `/setup activate` & `/setup activate` vous faites `/setup activate`
>
> - le bot va créer un :
> - catégorie
> - Chaîne de billets
> - Chaîne d'archivage

> [!NOTE]
>
> - Panneau de tickets est le message que vous utilisez pour ouvrir des tickets
> - Le premier message du ticket est le panneau de bienvenue

![ticket-system.png](https://i.postimg.cc/tCvbTtQY/ticket-system.png)

> [!NOTE]
> Lorsqu'ils s'ouvrent, ce ne sont que des fils privés
> Le rôle du ticket est pingé, ce qui ajoute le personnel au fil privé.
> Seuls les administrateurs et le propriétaire peuvent ajouter des personnes à un ticket, mais pour ce faire, il vous suffit d'envoyer un ping à quelqu'un et il est ajouté

> [!WARNING]
> L'envoi d'un ping à un rôle ajoutera tous les membres ayant le rôle au ticket.

---

**Q: Qu'est-ce qu'un killfeed dans DayZ ?**<br>
**A:** Killfeed est une fonctionnalité qui suit et affiche les éliminations de joueurs, les morts et d'autres événements importants dans le jeu en temps semi-réel. Les killfeeds sont couramment utilisés sur les serveurs DayZ pour fournir aux joueurs des informations sur les activités liées au combat.

---

**Q: Pourquoi devrais-je utiliser un killfeed pour mon serveur DayZ ?**<br>
**A:** L'utilisation d'un killfeed comme [Legion Killfeed](https://killfeed.co) présente de nombreux avantages tels que :

> - Améliore l'expérience du joueur
> - Améliorer la gestion des serveurs
> - Il aide les administrateurs à surveiller les activités dans le jeu
> - Permet aux joueurs de suivre leurs performances

---

**Q: En quoi Legion Killfeed diffère-t-il des autres killfeeds ?**<br>
 **A:** Legion Killfeed, disponible à l'adresse [Killfeed.co](https://killfeed.co), est le killfeed le plus avancé et le plus fiable pour les serveurs DayZ. Certaines de ses principales caractéristiques incluent :

- Mises à jour en temps quasi réel
- Style d'intégration personnalisable
- Caractéristiques uniques et géniales
- Intégration transparente avec Discord
- Système de tickets intégré
- Assistance d'experts
- Des tas plus

Ce qui en fait le premier choix pour les communautés PS4/PS5 et Xbox DayZ, comme en témoignent les [Trustpilot Reviews](https://www.trustpilot.com/review/killfeed.co).

---

**Q: Puis-je personnaliser les événements suivis par Legion Killfeed ?**<br>
**A:** Oui, [Legion Killfeed](https://killfeed.co) est hautement personnalisable. Vous pouvez configurer les événements qui font l'objet d'un suivi, par exemple :

- tue
- décès
- téléportations
- inconscient/conscient
- connexion
- et tas plus de flux

De plus, vous pouvez personnaliser les intégrations de killfeed avec le logo de votre serveur et votre couleur d'intégration.

---

**Q: Comment puis-je configurer Legion Killfeed sur mon serveur DayZ ?**<br>
**A:** La configuration de [Legion Killfeed](https://killfeed.co) est programmée à l'avance pour être extrêmement simple tant que les étapes sont suivies. Après vous être abonné au service et avoir lié votre compte discord à votre [compte Ko-Fi](https://ko-fi.com/Discord/Settings), le bot discord de Ko-Fi vous ajoutera un rôle dans [Discord de Legion](https://discord.gg/LegionKillfeed) qui sera détecté par **Legion** qui activera le `/setup new` pour votre compte et vous recevrez un DM avec un guide de configuration détaillé. Le processus d'installation est simple, il n'y a que deux commandes et le bot fait la plupart du travail.

> [!WARNING]
> Vous devez vous assurer que vous liez absolument, à 100 % votre [compte discord à votre compte Ko-Fi](https://ko-fi.com/Discord/Settings), cette étape est souvent manquée.
> <sub>Si vous avez besoin d'aide, ouvrez un ticket !</sub>

---

**Q: Est-ce que Legion supprime quelque chose ?**<br>
**A:** Absolument pas ! [Legion Killfeed](https://killfeed.co) est conçu uniquement pour créer des canaux, les seuls messages qu'il supprime sont les siens et c'est juste pour réduire le spam. Legion n'est pas en mesure d'accéder aux messages car il n'a pas [intentions de message](https://support-dev.discord.com/hc/en-us/articles/4404772028055-Message-Content-Privileged-Intent-FAQ) activées, sans ces intentions, notre bot ne voit que les membres de notre bot, ce qui est nécessaire pour lier, attribuer un administrateur, ajouter des rôles, etc.

---

**Q: Puis-je utiliser Legion Killfeed avec d'autres bots et outils DayZ ?**<br>
**A:** Oui , [Legion Killfeed](https://killfeed.co) ne peut en aucun cas affecter un autre bot.

---

**Q: Legion Killfeed affecte-t-il les performances du serveur ?**<br>
Non , [Legion Killfeed](https://killfeed.co) passe moins de 5 secondes connecté à votre serveur lors du téléchargement des logs, tout est géré par le bot une fois les logs récupérés, sauf les commandes de gestion du serveur Nitrado (ils doivent bien sûr se connecter au serveur).

---

**Q: À quelle fréquence Legion Killfeed met-il à jour ses fonctionnalités ?**<br>
**A :** [Legion Killfeed](https://killfeed.co) est continuellement mis à jour avec de nouvelles fonctionnalités et améliorations. L'équipe de développement publie régulièrement des mises à jour basées sur les commentaires de la communauté pour s'assurer que le killfeed reste la meilleure option pour les serveurs DayZ, Soul travaille jour et nuit à la mise à jour du code et du site Web.

---

**Q: Comment puis-je contacter l'assistance pour Legion Killfeed ?**<br>
**A:** Si vous avez besoin d'aide avec [Legion Killfeed](https://killfeed.co), vous pouvez contacter l'équipe d'assistance via le [serveur Discord](https://discord.gg/LegionKillfeed). L'équipe d'assistance est réactive et prête à répondre à toutes vos questions ou problèmes.

---

**Q: Puis-je essayer Legion Killfeed avant de m'abonner ?**<br>
**A :** <sub>'Il ne coûte que 7 USD/mois pour un maximum de 10 serveurs par compte Nitrado</abonné>

Actuellement, [Legion Killfeed](https://killfeed.co) propose des services par abonnement. Cependant, le prix abordable et les fonctionnalités les mieux notées en font un investissement rentable pour tout propriétaire de serveur DayZ cherchant à améliorer son serveur avec le killfeed le plus fiable et le plus utile, pour le prix modique d'un café.

---

**Q: Quels sont les avantages d'utiliser Legion Killfeed par rapport aux alternatives gratuites ?**<br>
**A:** Les killfeeds gratuits peuvent offrir des fonctionnalités de base, mais les killfeeds gratuits présentent un risque (et un historique) plus élevé de vendre vos données à des tiers.
Attendu que [Legion Killfeed](https://killfeed.co) fournit un ensemble complet de fonctionnalités, notamment:

- mises à jour en temps semi-réel
- haute personnalisation
- un soutien transparent et honnête

combiné avec :

- sa fiabilité
- Intégration experte de Nitrado
- l'abordabilité
- Suivi mondial des serveurs
- et bien plus encore

En fin de compte, Legion est le choix préféré des communautés de serveurs DayZ sérieuses.

---

**Q: Comment Legion Killfeed gère-t-il la confidentialité des données ?**<br>
**A :** [Legion Killfeed](https://killfeed.co) donne la priorité à la confidentialité et à la sécurité des données. Legion ne stocke pas de données personnelles au-delà de ce qui est nécessaire au fonctionnement du service. De plus, toute la transmission de données est sécurisée par un cryptage conforme aux normes de l'industrie, apprenez-en plus en lisant notre [Politique de confidentialité](https://killfeed.co/legal#privacy-policy).

---

**Q: Puis-je utiliser Legion Killfeed sur plusieurs serveurs avec un seul abonnement ?**<br>
**A:** Oui , [Legion Killfeed](https://killfeed.co) offre jusqu'à 10 serveurs par compte Nitrado (la taille de l'emplacement n'a pas d'importance), pas de plans d'abonnement contraignants, nous vous permettons toujours d'utiliser le killfeed sur plusieurs serveurs.

---

**Q: Y a-t-il une communauté autour de Legion Killfeed ?**<br>
**A:** Oui , [Legion Killfeed](https://killfeed.co) a une communauté active de propriétaires de serveurs DayZ et des joueurs dévoués au classement mondial. Vous pouvez rejoindre la communauté via le [serveur Discord](https://discord.gg/LegionKillfeed), où vous pouvez partager des conseils, demander des fonctionnalités, trouver des serveurs et obtenir de l'aide d'autres utilisateurs.

---

![Logo de Legion Killfeed](https://killfeed.co/a/i/LK.gif) [![ LegionKillfeed](https://killfeed.co/a/i/lkb.png)](https://killfeed.co)
