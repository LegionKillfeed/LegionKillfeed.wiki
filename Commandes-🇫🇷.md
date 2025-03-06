# [Commandes Slash de Legion Killfeed](https://killfeed.co/commands)
![Legion Killfeed is rated the best](https://i.ibb.co/VYG3WVvg/Legion-Best.png)

### Propriétaire
| Commande | Description |
|---------|-------------|
| `/reset stats player` | Effacer les statistiques d'un joueur. [ATTENTION : cette opération ne peut pas être annulée !!!]|
| `/reset stats server` | Effacer les statistiques d'un serveur. [ATTENTION : ceci ne peut pas être annulé !!!]|

### Configuration
| Commande | Description |
|---------|-------------|
| `/setup token` | Ajouter un ou plusieurs serveurs à l'aide d'un jeton Nitrado (UTILISATEUR DE TOKEN UNIQUEMENT)|
| `/setup channels` | Configuration automatisée (création de canal + autorisations de canal) requise pour activer killfeed (UTILISATEUR DE TOKEN UNIQUEMENT)|
| `/setup activate` | Réactiver le processus killfeed si, pour une raison quelconque, il a été désactivé par le bot. (UTILISATEUR DE TOKEN UNIQUEMENT)|
| `/set discord` | Affecter un serveur Discord (UTILISATEUR DE TOKEN UNIQUEMENT)|

### Paramètres supplémentaires
| Commande | Description |
|---------|-------------|
| `/settings channels assign` | Affecter un flux au canal (Admin+)|
| `/settings channels create` | Ajouter un canal à partir de la liste des canaux pour votre serveur sélectionné (Admin+)|
| `/settings flag_logs` | Marquer les journaux de build sur un canal séparé (Admin)|
| `/legion autostart` | Redémarrer automatiquement votre serveur s'il est arrêté pendant 10 minutes|

### Admin
| Commande | Description |
|---------|-------------|
| `/admin tracker` | Suivre l'utilisation des commandes|

### Paramètres pour Killfeed (Admin)
| Commande | Description |
|---------|-------------|
| `/settings view` | Afficher les paramètres de votre serveur dans la base de données de Legion.|
| `/settings admin roles` | Ajouter l'autorisation killfeed à un rôle Discord à partir d'une liste d'autorisations (Admin)|
| `/settings linked role` | Rôle attribué aux membres lorsqu'ils lient leur compte|
| `/settings feeds clean` | Activer/désactiver les messages de purge pour le statut, les cartes thermiques, les classements|
| `/settings economy` | Tous les paramètres économiques sauf les primes|
| `/settings bounty` | Attribuer le montant de prime par défaut de vos serveurs (requis pour activer le canal de primes)|
| `/settings plon` | Activer/désactiver l'utilisation par les joueurs de `/plon` | commande|
| `/settings set_plon_prefix` | modifier le préfixe en fonction du nombre de canaux vocaux en ligne des joueurs|
| `/logs autofeed` | Attribuer un canal de téléchargement automatique des journaux|

### Style
| Commande | Description |
|---------|-------------|
| `/legion colours view` | Voir les couleurs disponibles pour les intégrations|
| `/legion colours assign` | Attribuer une couleur d'intégration à afficher sur les intégrations partout où il n'y a pas de couleur d'intégration prédéfinie|
| `/settings add logo` | Ajouter ou supprimer un logo via l'URL pour un serveur sélectionné à afficher sur les intégrations partout où il y a un emplacement d'image libre disponible|
| `/settings locations` | Paramètres d'emplacement pour plusieurs flux *beaucoup d'options* (Admin)|

### Options de renommage (Admin)
| Commande | Description |
|---------|-------------|
| `/settings rename` | Changer le nom du serveur dans le killfeed|
| `/server details edit` | Changer le nom/la description du serveur|
| `/server details view` | Afficher le nom et la description du serveur + autres détails|

### Planificateur (seuls les dégâts fonctionnent)
| Commande | Description |
|---------|-------------|
| `/schedule server restarts` | Planifier des redémarrages automatisés du serveur via un bot. (WIP)|
| `/schedule damage cancel` | Annuler le planificateur de dégâts de base automatisé (Admin)|
| `/schedule damage enabled` | Définir le jour, l'heure et le fuseau horaire pour l'activation des dégâts de base (Admin)|
| `/schedule damage disabled` | Définir le jour, l'heure et le fuseau horaire pour la désactivation des dégâts de base (Admin)|

### Interdiction automatique sur toute la carte
| Commande | Description |
|---------|-------------|
| `/settings mode autoban` | Interdiction automatique en cas de meurtre, interdiction automatique en cas de décès, pas d'interdiction automatique (Admin)|
| `/settings mode ignore` | Gamertags autorisés à tuer lorsque l'interdiction automatique est activée (Modérateur)|

### Commerçant/Shoppi (Commerçant + Modérateur + Administrateur + Fondateur + Propriétaire) (BUGGED RIGHT NOW)
| Commande | Description |
|---------|-------------|
| `/shoppi admin location` | Définir l'emplacement du commerçant pour que les objets apparaissent ou désactiver pour autoriser n'importe où|
| `/shoppi admin status` | Afficher le statut de Shoppi, les commandes en attente, etc.|
| `/shoppi config start` | Envoie les fichiers de configuration pour le trader qui arrive bientôt|
| `/shoppi config setup` | Configurer la configuration (nécessite un fichier) et attribuer des canaux au trader|
| `/shoppi config colour` | Définir la couleur des intégrations|
| `/shoppi config restarts` | Définir le temps entre les redémarrages et si le bot redémarre ou non|

### Modification du fichier Types.xml
| Commande | Description |
|---------|-------------|
| `/types local validate` | Valider le fichier XML local (fichier local, pas sur le serveur)|
| `/types local boost` | Augmenter en masse toutes les valeurs nominales et les valeurs minimales jusqu'à un montant « x », par exemple, augmenter de 100 à 1 000 (fichier local, pas sur le serveur)|
| `/types local edit` | Modifier en masse le fichier Types.XML local par catégorie, balise, utilisation ou valeur. (Fichier local, pas sur le serveur)|
| `/types server boost` | Augmenter en masse toutes les valeurs nominales et les valeurs minimales jusqu'à un montant « x », par exemple, augmenter de 100 à 1 000 (code du serveur en direct)|
| `/updates` | Comparez vos fichiers avec la dernière version de github et obtenez une liste des éléments manquants de vos fichiers (utile pour les mises à jour)|

### Staff
| Commande | Description |
|---------|-------------|
| `/admin getid` | Obtenir l'ID d'un membre (généralement utilisé pour les développeurs) |
| `/admin search` | Rechercher un gamertag ou un membre |
| `/admin plocs` | Emplacements actuels des joueurs en ligne |
| `/admin force link` | Forcer la liaison du discord de quelqu'un à son gamertag |
| `/admin force unlink` | Forcer la discorde d'un membre de son gamertag |
| `/base damage` | Activer/désactiver les dégâts de base et de conteneur sur votre serveur |
| `/car_wipe` | Cette commande efface la voiture, le serveur redémarre deux fois |
| `/last locations` | Les 20 derniers emplacements pour un gamertag |
| `/legion embed` | Envoyer un message dans un embed (doit contenir moins de 4000 caractères) |
| `/logs download current` | Télécharger le fichier journal actuel |
| `/logs download kills` | Télécharger le fichier journal actuel uniquement pour les kills |
| `/logs download all` | Télécharger tous les fichiers journaux |
| `/status` | Obtenir le dernier redémarrage et l'état de tous les serveurs |

### Économie
| Commande | Description |
|---------|-------------|
| `/economy amoney user` | Permet à un administrateur de donner ou de retirer de l'argent du compte d'un utilisateur. |
| `/economy amoney all` | Permet à un administrateur de donner ou de retirer de l'argent de tous les comptes liés. |
| `/economy amoney reset` | Permet à un administrateur d'effacer de l'argent. |
| `/economy amoney default` | Permet à un administrateur d'attribuer des soldes par défaut. |

### Édition de fichier
| Commande | Description |
|---------|-------------|
| `/gameplay edit` | Modifiez votre fichier cfggameplay.json pour votre serveur sélectionné (ajoutez ou supprimez) les fichiers de spawn gear/object spawner dans le fichier cfggameplay.json|
| `/admin spawner add` | Ajoutez des éléments pour le spawn via Events.xml & CfgEventSpawns.xml|
| `/admin spawner remove` | Supprimez des éléments du spawn via Events.xml & CfgEventSpawns.xml|
| `/generate teleports` | Placez 2 éléments distincts où vous souhaitez que l'emplacement de téléportation et l'emplacement sûr soient|
| `/generate qrcode` | Fournissez une URL, des coordonnées et sélectionnez l'orientation de votre boussole pour obtenir un code QR scannable dans le jeu|

### Interface Web de Nitrado
| Commande | Description |
|---------|-------------|
| `/webinterface update` | Options de mise à jour sur l'interface Web de Nitrado|
| `/webinterface tasks list` | Afficher les tâches automatisées gérées par Nitrado sur vos serveurs|
| `/webinterface tasks add` | Ajouter des tâches automatisées gérées par Nitrado|
| `/webinterface tasks delete` | Supprimer les tâches automatisées gérées par Nitrado de votre serveur|
| `/webinterface upload` | Télécharger un fichier dans un dossier sur votre serveur|
| `/webinterface download` | Télécharger un fichier depuis n'importe quel dossier sur votre serveur|
| `/legion restart` | Redémarrer votre serveur|
| `/legion stop` | Arrêter votre serveur|
| `/legion remove` | Supprimer le fichier d'arrêt/redémarrage|
| `/legion restartloop` | Rompre une boucle de redémarrage pour votre serveur|

### Radar de base
| Commande | Description |
|---------|-------------|
| `/base radar add` | Créer un radar de base pour votre serveur sélectionné|
| `/base radar edit` | Modifier un radar de base pour votre serveur sélectionné|
| `/base radar delete` | Supprimer un radar de base de votre serveur sélectionné|
| `/base radar list` | Lister les radars de base de votre serveur sélectionné|

### Commerçant/Shoppi
| Commande | Description |
|---------|-------------|
| `/shoppi mode` | Activer/désactiver l'utilisation de Shoppi Auto Trader|
| `/shoppi items` | Envoie les détails des articles, les pièces jointes, les munitions, les chargeurs|
| `/shoppi pricing` | Envoie les prix au canal du commerçant|

### Cartes thermiques
| Commande | Description |
|---------|-------------|
| `/heatmap Kills` | Carte thermique des éliminations PVP|
| `/heatmap Damage` | Carte thermique des dégâts PVP|
| `/heatmap Locations` | Carte thermique des emplacements des joueurs|
| `/heatmap Pinmap` | Carte précise des emplacements des joueurs|
| `/heatmap Nitrado Usage` | Utilisation du processeur/de la RAM|

### Gatekeeper (+ propriétaire + fondateur)
| Commande | Description |
|---------|-------------|
| `/add info_whitelist` | Aucune description fournie.|
| `/add upload_whitelist` | Télécharger un fichier pour ajouter des gamertags à la liste blanche|
| `/remove rebuild_whitelist` | Reconstruire la liste blanche|

### Bannissement
| Commande | Description |
|---------|-------------|
| `/add ban` | Bannissement du gamertag/des gamertags|
| `/remove ban` | Annulation du gamertag/des gamertags|
| `/view bans` | Afficher la liste d'interdiction|

### Liste blanche
| Commande | Description |
|---------|-------------|
| `/add whitelist` | Liste blanche des gamertags/gamertags|
| `/remove whitelist` | Supprimer la liste blanche des gamertags/gamertags|
| `/view whitelist` | Afficher la liste blanche|

### Priorité
| Commande | Description |
|---------|-------------|
| `/add priority` | Prioriser les gamertags/gamertags|
| `/remove priority` | Déprioriser les gamertags/gamertags|
| `/view priority` | Afficher la liste des priorités|

### Général (aucune autorisation requise)
| Commande | Description |
|---------|-------------|
| `/subscribe` | Prix de l'abonnement Legion Killfeed Premium|
| `/help` | Sélectionnez une catégorie pour afficher les commandes d'aide|
| `/info` | Informations sur le bot|
| `/killfeed advert` | Publicité Legion Killfeed|
| `/killfeed support` | Obtenir une invitation Discord pour le support Discord de Legion Killfeed|
| `/bug` | Soumettre un rapport de bug aux développeurs|
| `/fight` | Défier un utilisateur à un combat, le perdant sera mis hors jeu.|
| `/godmode` | Un faux Commande 'God Mode' pour les lols|
| `/plon` | Joueurs en ligne (la réponse est lente pour plus de précision)|
| `/locate` | DM a lié le joueur à son dernier emplacement connecté|
| `/last restart` | Obtenir le dernier redémarrage, le prochain redémarrage et les joueurs actuellement en ligne|

### Statistiques
| Commande | Description |
|---------|-------------|
| `/global` | Classements mondiaux|
| `/leaderboard` | Classement du serveur|
| `/link` | Liez votre discord à votre gamertag|
| `/unlink` | Dissociez votre discord de votre gamertag|
| `/stats` | Obtenez les statistiques de votre serveur sélectionné|
| `/mine` | Obtenez les statistiques de votre serveur sélectionné|

### Soumissions
| Commande | Description |
|---------|-------------|
| `/legion soumettre une suggestion` | Envoyer une suggestion/demande de fonctionnalité killfeed sur le discord de Legion|
| `/legion submit roast` | Soumettre `Death Roasts` | pour les insultes de victimes sur le discord de Legion|

### Shoppi/Trader (Commandes du joueur) BUGGED RIGHT NOW
| Commande | Description |
|---------|-------------|
| `/shoppi cart add` | Ajouter des articles au panier avant le paiement|
| `/shoppi cart clear` | Supprimer des articles/articles du panier avant le paiement|
| `/shoppi cart view` | Afficher les articles dans le panier avant le paiement|
| `/shoppi cart checkout` | Paiement avec le panier (Payer et télécharger json)|
| `/shoppi delivery` | Définir les coordonnées pour que les articles apparaissent|

### Base Ignore (Base Owner & Moderators+)
| Commande | Description |
|---------|-------------|
| `/base ignore add` | Ajouter un gamertag à la liste d'ignorés du radar de base|
| `/base ignore remove` | Supprimer un gamertag de la liste d'ignorés du radar de base|
| `/base ignore info` | Liste des infos du radar de base du radar de base de votre canal actuel.|

### Argent (Doit être dans le canal économique)
| Commande | Description |
|---------|-------------|
| `/economy help` | Afficher la liste des commandes et une brève description.|
| `/economy leaderboard` | Classement économique (membres liés uniquement)|

### Banque (membres liés)
| Commande | Description |
|---------|-------------|
| `/pay` | Payer quelqu'un (Doit avoir joué sur le serveur)|
| `/withdraw` | Retirer de l'argent de la banque de votre serveur associé|
| `/deposit` | Déposer de l'argent sur votre banque|
| `/bal` | Vérifier votre solde|

### Gains (membres liés)
| Commande | Description |
|---------|-------------|
| `/daily` | Réclamez votre récompense quotidienne|
| `/fish` | Allez pêcher pour gagner de l'argent|
| `/work` | Travaillez pour gagner de l'argent|
| `/rob` | Volez jusqu'à 50 % de l'argent d'un autre utilisateur|

### Jeux d'argent (membres liés)
| Commande | Description |
|---------|-------------|
| `/slots` | Jouez aux machines à sous|
| `/roulette` | Jouez à une partie de roulette|
| `/rps` | Jouez à une partie de pierre-papier-ciseaux|
| `/blackjack` | Jouez à une partie de blackjack|
| `/diceroll` | Jouez à un jeu de lancer de dés|

### Primes (doit être dans le canal économique)
| Commande | Description |
|---------|-------------|
| `/bounty add` | Ajouter une prime à quelqu'un|
| `/bounty view` | Afficher la liste des primes des serveurs|
| `/bounty pay` | Payer une prime, la vôtre ou celle de quelqu'un d'autre|

[![LegionKillfeed](https://killfeed.co/a/i/lkb.png)](https://killfeed.co) ![Logo Legion Killfeed](https://killfeed.co/a/i/LK.gif)

## [Site Web Killfeed](https://killfeed.co/)
## [Commandes](https://killfeed.co/commands)
## [FAQ](https://killfeed.co/faqs)
## [Légal](https://killfeed.co/legal)
## [Outil Économie et Trader](https://killfeed.co/tools)
## [Tutoriels vidéo](https://killfeed.co/videos)

# FAQ Foire aux questions - Legion Killfeed

## Qu'est-ce qu'un killfeed dans DayZ ?
Un killfeed est une fonctionnalité qui permet de suivre et d'afficher les kills, les morts et d'autres événements importants du jeu des joueurs en temps semi-réel. Les killfeeds sont couramment utilisés sur les serveurs DayZ pour fournir aux joueurs des informations sur les activités liées au combat.

## Pourquoi devrais-je utiliser un killfeed pour mon serveur DayZ ?
L'utilisation d'un killfeed comme [Legion Killfeed](https://killfeed.co) améliore l'expérience du joueur en offrant de la transparence et en améliorant la gestion du serveur. Il aide les administrateurs à surveiller les activités dans le jeu et permet aux joueurs de suivre leurs performances.

## En quoi Legion Killfeed diffère-t-il des autres killfeeds ?
Legion Killfeed, disponible sur [Killfeed.co](https://killfeed.co), est le killfeed le plus avancé et le plus fiable pour les serveurs DayZ. Il offre des mises à jour en temps semi-réel, des fonctionnalités personnalisables et une intégration transparente avec Discord, ce qui en fait le premier choix pour les communautés PS4/PS5 et Xbox DayZ.

## Puis-je personnaliser les événements suivis par Legion Killfeed ?
Oui, [Legion Killfeed](https://killfeed.co) est hautement personnalisable. Vous pouvez configurer les événements suivis, tels que les éliminations, les morts et les récupérations de butin. De plus, vous pouvez personnaliser les intégrations de killfeed avec le logo de votre serveur et votre couleur d'intégration.

## Comment configurer Legion Killfeed sur mon serveur DayZ ?
La configuration de [Legion Killfeed](https://killfeed.co) est simple. Après vous être abonné au service, un bot Discord vous ajoutera automatiquement un rôle qui sera détecté par Legion qui activera les commandes de votre compte et vous recevrez un DM avec un guide de configuration détaillé. Le processus de configuration est simple, deux commandes et le bot fait la plupart du travail.

## Est-ce que Legion supprime quelque chose ?
Absolument pas ! [Legion Killfeed](https://killfeed.co) est conçu uniquement pour créer des canaux, les seuls messages qu'il supprime sont les siens et c'est juste pour réduire le spam. Legion ne peut pas accéder aux messages car il n'a pas d'intentions de message activées, sans ces intentions, notre bot ne voit que les membres, ce qui est nécessaire pour la liaison, l'attribution d'administrateurs, l'ajout de rôles, etc.

## Puis-je utiliser Legion Killfeed avec d'autres bots et outils DayZ ?
Oui, [Legion Killfeed](https://killfeed.co) ne peut en aucun cas affecter un autre bot.

## Legion Killfeed affecte-t-il les performances du serveur ?
Non, [Legion Killfeed](https://killfeed.co) passe moins de 5 secondes connecté à votre serveur lors du téléchargement des logs, tout est géré par le bot une fois les logs récupérés, à l'exception des commandes de gestion du serveur Nitrado (elles doivent bien sûr se connecter au serveur).

## À quelle fréquence Legion Killfeed met-il à jour ses fonctionnalités ?
[Legion Killfeed](https://killfeed.co) est continuellement mis à jour avec de nouvelles fonctionnalités et améliorations. L'équipe de développement publie régulièrement des mises à jour basées sur les commentaires de la communauté pour garantir que le killfeed reste la meilleure option pour les serveurs DayZ, Soul travaille jour et nuit à la mise à jour du code et du site Web.

## Comment contacter le support pour Legion Killfeed ?
Si vous avez besoin d'aide avec [Legion Killfeed](https://killfeed.co), vous pouvez contacter l'équipe d'assistance via le [serveur Discord](https://discord.gg/LegionKillfeed). L'équipe d'assistance est réactive et prête à vous aider pour toutes vos questions ou problèmes.

## Puis-je essayer Legion Killfeed avant de m'abonner ?
Actuellement, [Legion Killfeed](https://killfeed.co) propose des services par abonnement. Cependant, le prix abordable et les fonctionnalités les mieux notées en font un investissement intéressant pour tout propriétaire de serveur DayZ cherchant à améliorer son serveur avec un killfeed professionnel, le prix minimum est de 7 USD.

## Quels sont les avantages de l'utilisation de Legion Killfeed par rapport aux alternatives gratuites ?
Bien que les killfeeds gratuits puissent offrir des fonctionnalités de base, [Legion Killfeed](https://killfeed.co) fournit un ensemble complet de fonctionnalités, notamment des mises à jour en temps semi-réel, une personnalisation élevée et une assistance professionnelle. Sa fiabilité et son intégration transparente de Discord en font le choix préféré des administrateurs de serveurs DayZ sérieux, de plus les alternatives gratuites présentent un risque plus élevé de vendre vos données à des tiers et les autres préoccupations qui les entourent.

## Comment Legion Killfeed gère-t-il la confidentialité des données ?
[Legion Killfeed](https://killfeed.co) accorde la priorité à la confidentialité et à la sécurité des données. Il ne stocke pas de données personnelles au-delà de ce qui est nécessaire au fonctionnement du service. De plus, toutes les transmissions de données sont sécurisées par un cryptage standard de l'industrie.

## Puis-je utiliser Legion Killfeed sur plusieurs serveurs avec un seul abonnement ?
Oui, [Legion Killfeed](https://killfeed.co) propose des formules d'abonnement flexibles qui vous permettent d'utiliser le killfeed sur plusieurs serveurs. Consultez les détails de l'abonnement sur le site Web pour plus d'informations sur la prise en charge multi-serveurs.

## Comment Legion Killfeed s'intègre-t-il à Discord ?
[Legion Killfeed](https://killfeed.co) s'intègre à Discord en envoyant des notifications en temps semi-réel directement aux canaux désignés de votre serveur. Cela permet aux joueurs et aux administrateurs de rester informés des événements en jeu, même lorsqu'ils ne sont pas connectés au jeu.

## Existe-t-il une communauté autour de Legion Killfeed ?
Oui, [Legion Killfeed](https://killfeed.co) dispose d'une communauté active de propriétaires de serveurs et de joueurs DayZ. Vous pouvez rejoindre la communauté via le [serveur Discord](https://discord.gg/LegionKillfeed), où vous pouvez partager des astuces, demander des fonctionnalités et obtenir de l'aide d'autres utilisateurs.

## Comment démarrer avec Legion Killfeed ?
Pour démarrer avec [Legion Killfeed](https://killfeed.co), visitez simplement le site Web, choisissez un plan d'abonnement et suivez les instructions de configuration. Vous serez opérationnel avec le meilleur killfeed DayZ en un rien de temps !

## [Site Web de Killfeed](https://killfeed.co/)
## [Commandes](https://killfeed.co/commands)
## [FAQ](https://killfeed.co/faqs)
## [Mentions légales](https://killfeed.co/legal)
## [Outil Économie et Trader](https://killfeed.co/tools)
## [Tutoriels vidéo](https://killfeed.co/videos)

![Legion Killfeed is rated the best](https://i.ibb.co/VYG3WVvg/Legion-Best.png)
