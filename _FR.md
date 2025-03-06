# Legion Killfeed Wiki


Bienvenue sur le **Legion Killfeed Wiki**, votre ressource de référence pour comprendre et utiliser toutes les fonctionnalités du bot. Vous y trouverez de la documentation sur les commandes, des guides de configuration, des FAQ et bien plus encore.


## 📜 Mise en route
- [Comment configurer le bot](#how-to-set-up-the-bot)
- [Problèmes courants et dépannage](#faqs)


## 🌍 Prise en charge multilingue
Legion Killfeed prend en charge plusieurs langues pour une meilleure accessibilité. Choisissez votre langue préférée :
🇬🇧 🇩🇪 🇮🇹 🇪🇸 🇫🇷 🇷🇺 🇦🇪


### Liens
- 🔗
- 🌐 [Site officiel](https://killfeed.co/)
- 📹 [Tutoriels vidéo](https://killfeed.co/videos)
- 💬 [Rejoignez notre Discord](https://discord.gg/LegionKillfeed)
- 🎮 [Toutes les commandes de bot](/Commands-🇬🇧)
- 🔨 [Outils économiques et commerciaux](https://killfeed.co/tools)
- **Mentions légales et conditions**
 - 🛡️[Politique de confidentialité](https://killfeed.co/legal#privacy-policy)
 - 📜[Conditions d'utilisation](https://killfeed.co/legal#terms-of-service)
- **FAQ et dépannage**
 - ❓[Foire aux questions](#faqs)
---


### Comment configurer le bot
- ➥ Devenez membre Discord de `Legion Killfeed`
- ➥ Allez sur [le site Web de Ko-Fi](https://Ko-Fi.com "Cliquez pour ouvrir le site Web de Ko-Fi") et créez un compte
- ➥ Associez votre compte `Ko-Fi` à votre compte `Discord` [Paramètres Discord](https://ko-fi.com/Discord/Settings "Cliquez pour ouvrir le site Web des paramètres de Ko-Fi")
- ➥ Abonnez-vous sur [Ko-Fi](https://ko-fi.com/LegionKillfeed/tiers "Cliquez pour ouvrir le site Web de Ko-Fi")


**Sur Nitrado:**
- Mon compte ⬎
- [Portail des développeurs](https://server.nitrado.net/eng/developer/tokens) ⬎
- Jetons longue durée ⬎
- Connexion ⬎
- Cochez le service UNIQUEMENT ⬎
- Nommer le jeton (n'importe quoi) ⬎
- Copier le jeton et utiliser `/setup token NITRADO_TOKEN`
- Si le jeton est réussi, faites `/setup channels` et le bot explique le reste.


### [`Invitation du bot`](https://discord.com/oauth2/authorize?client_id=1122337769008680971 "Cliquez pour ajouter un bot à votre serveur")


> [!WARNING]
>`Vous DEVEZ être abonné et KO-FI LIE A DISCORD pour activer la commande de jeton.`


> [!CAUTION]
>`Une fois que le bot rejoint, il crée un canal avec les instructions de configuration, s'il n'a pas les bonnes autorisations, il le quitte occasionnellement par mesure de sécurité.`
---


## FAQ


**Q: Comment configurer le bot?**  
**A: [#‼️ instructions ‼️](https://discord.com/channels/1122399232414990438/1296259339220287529) contient les étapes exactes décrites en 7 langues et des liens vers les endroits appropriés**


> [!NOTE]
> Veuillez ne pas ouvrir de ticket pour demander comment le configurer, sauf si vous rencontrez des problèmes


> [!CAUTION]
> Ouvrir un ticket et ne rien dire vous fera perdre une semaine.


> [!WARNING]
> Envoyer un ping au personnel dans les tickets sera accueilli avec colère, nous sommes déjà dans le ticket, nous répondrons quand nous le pourrons.
---


**Q: Y a-t-il un commerçant?**  
**A: Il y a un bug avec cette fonctionnalité qui provoque un échec, il est en cours de correction mais c'est une fonctionnalité codée de manière très complexe, donc cela prend un certain temps pour résoudre le problème, en attendant nous avons des solutions alternatives que les administrateurs peuvent faire :**


> [!NOTE]
> `/admin spawner add selection: xcoord: ycoord: zcoord: item: lifetime: eventname: nominal: maxamount: minamount: restock:` <sub>consiste à créer un événement via Discord directement dans vos fichiers</sub>
> `/admin spawer remove eventname:EXACT EVENT NAME` <sub>pour le supprimer de vos fichiers</sub>


> [!NOTE]
> `/webinterface upload file: folder:` <sub>pour télécharger un fichier json personnalisé sur votre serveur<sub>
>
> `/gameplay edit choice: option: filename:` ​​<sub>pour ajouter le nouveau fichier json dans ObjectSpawnerArr dans cfggameplay.json<sub>
---


**Q: Quelles sont les fonctionnalités de Legion Killfeed?**  
**A: Il n'existe pas encore de liste complète des fonctionnalités, mais la majorité d'entre elles sont répertoriées dans [#features](https://discord.com/channels/1122399232414990438/1130522659017465966)**
- Nous avons la plupart des fonctionnalités de tous les concurrents
- Nous avons plus de 150 commandes Discord


> [!NOTE]
> Notre tableau de bord est actuellement en cours de développement
---


**Q: Existe-t-il un planificateur?**  
**A: Il y en aura un qui aidera à résoudre le problème avec le commerçant**
> [!CAUTION]
> Actuellement, toutes les commandes du planificateur qui s'affichent dans Discord ne fonctionneront pas tant qu'elles ne seront pas terminées.
---


**Q: J'ai l'impression que le killfeed est lent?**  
**A: Le killfeed est seulement retardé par la lenteur de Nitrado à mettre à jour les logs. Nous vérifions les nouveaux logs toutes les 4 à 7 minutes, ce qui est indiqué dans [#killfeed-loop](https://discord.com/channels/1122399232414990438/1122435730271113258) (chaîne visible uniquement par les abonnés et leur personnel)**


> [!NOTE]
> Si cela fait plus de 15 minutes qu'un message n'a pas été publié sur cette chaîne, signalez-le-nous et les retards seront immédiatement étudiés si un développeur est en ligne.
---


**Q: Pourquoi Soul est-il un connard/impoli/un connard?**  
**A: Il y a de nombreuses raisons pour lesquelles vous pourriez « penser » que Soul est un connard, il n'a pas l'intention de passer pour un connard ou de paraître impoli (la plupart du temps).**
- Il est australien, c'est comme ça que parlent la plupart des Australiens
- Il est juste direct et brut/non filtré


> [!NOTE]
> S'il corrige un problème tout en vous répondant, il vérifie également :
> - le fichier journal du bot
> - l'utilisation des commandes
> - la base de données et
> - le code
> - tout à la fois, à cause de cela, sa vitesse de réponse est souvent considérée comme impolie


> [!WARNING]
> Il jure, c'est un adulte, surmontez-le, il n'insulte personne, il utilise des gros mots pour exprimer sa frustration ou son agacement


> [!CAUTION]
> Il a un TDAH, la plupart des personnes atteintes de TDAH ont des problèmes de communication correcte et ont souvent du mal à :
> - comprendre ce que disent les autres
> - se souvenir des détails
> - comprendre les nuances sociales
> - organiser ses pensées
> - rester concentré pendant les conversations
---


**Q : Mon serveur a manqué de temps, comment réactiver le killfeed pour**  
**A: Actuellement, vous devez exécuter `/setup token` puis `/setup activate` pour le réactiver**


> [!NOTE]
> La commande `/setup new` ne le rajoutera plus car elle a été utilisée de manière abusive pour contourner le paiement de l'abonnement.
---


**Q: Pourquoi l'un de mes membres est-il sur la liste noire du bot?**  
**A: Il peut y avoir plusieurs raisons, la plupart des personnes sur la liste noire ont l'une ou l'autre des raisons suivantes :**
- A proféré des menaces envers le personnel ici
- A proféré des menaces envers les membres de la famille des membres du personnel
- A été surpris en train d'utiliser des dispositifs de triche pour augmenter ses statistiques (comme un cronus)
- A utilisé le killfeed puis, à la fin de son abonnement, a demandé un remboursement via PayPal
- A violé nos [ToS](https://killfeed.co/legal#terms-of-service).


> [!WARNING]
> Ces personnes n'auront plus jamais accès à nos services, c'est leur faute et aucun compromis ne sera fait.
---


**Q: Pourquoi m'indique-t-on de m'abonner si je l'ai déjà fait?**  
**A: Il existe plusieurs raisons pour lesquelles vous pouvez recevoir ce message, vérifiez toutes les informations ci-dessous avant d'ouvrir un ticket.**
- Votre compte Discord est-il lié à votre compte ko-fi ?
- Si ce n'est pas le cas, liez-le [ici](https://ko-fi.com/Discord/Settings)
- Étiez-vous membre de Discord au moment de l'abonnement ou avant d'essayer d'utiliser le token ?
- Si ce n'est pas le cas, ouvrez un ticket [ici](https://discord.com/channels/1122399232414990438/1138583694517489764) et demandez à un développeur de vérifier votre activation


> [!NOTE]
> Si tout est actif mais que vous recevez toujours l'erreur, par exemple à partir d'une commande, il se peut que vous ne soyez pas dans le canal attribué à ces commandes, le message d'abonnement est une réponse de secours sur certaines commandes, nous les mettons à jour pour qu'ils soient précis par rapport à l'erreur.
---


**Q: Comment configurer le système de tickets?**  
**A: Le système de tickets se supprime automatiquement s'il n'est pas entièrement configuré correctement. Une fois que vous avez terminé :**
- `/tickets setup panel` & `/tickets setup welcome` & `/ticket setup style` vous faites `/tickets setup finish`
  - le bot créera:
    - catégorie
    - canal de ticket
    - canal d'archive


> [!NOTE]
> - Le panneau de ticket est le message que vous utilisez pour ouvrir des tickets
> - Le premier message du ticket est le panneau de bienvenue


![ticket-system.png](https://i.postimg.cc/tCvbTtQY/ticket-system.png)


> [!NOTE]
> Lorsqu'ils s'ouvrent, ce ne sont que des fils de discussion privés
> Le rôle du ticket est pingé, ce qui ajoute le personnel au fil de discussion privé
> Seuls les administrateurs et le propriétaire peuvent ajouter des personnes à un ticket, mais pour ce faire il suffit de pinguer quelqu'un et il est ajouté


> [!WARNING]
> Pinguer un rôle ajoutera tous les membres avec ce rôle au ticket


  <sub>[Aller en haut](#legion-killfeed-wiki) | [Aller en haut des FAQ](#faqs)</sub>