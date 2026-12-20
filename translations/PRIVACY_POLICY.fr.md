# Politique de confidentialité

Version 11 — en vigueur à compter du 15 décembre 2026

> Ce document a été rédigé par le développeur en s'inspirant de politiques sous licence libre. Il n'a pas été relu par un avocat.

> Ce document est une traduction du texte original en anglais, fournie pour vous aider. Si cette traduction diffère du texte anglais, c'est le texte anglais qui s'applique.

## 1. En bref

ChoirNote n'utilise pas de comptes et ne constitue aucun profil personnel. Vos partitions restent sur votre appareil. Une photo, ou une page d'un PDF, ne quitte votre appareil que pour être lue ou vérifiée par le serveur de reconnaissance, qui la supprime dès qu'il a répondu. Pour vérifier si deux chants sont mélangés sur une même photo, la photo est envoyée au serveur juste après que vous l'avez ajoutée. Les photos ne sont pas conservées. Le serveur de reconnaissance est exploité par le développeur. L'application affiche de la publicité fournie par Google, et Google collecte pour cela certaines informations sur votre appareil (section 7). Si l'application rencontre une erreur, un court rapport d'erreur, sans vos partitions ni vos photos, est envoyé au développeur par l'intermédiaire de Google (section 5). Le développeur n'utilise aucun outil de mesure d'audience qui lui soit propre et ne vend pas vos données.

## 2. Qui est responsable

ChoirNote est créé et exploité par une seule personne, un développeur indépendant, et non par une entreprise. Le développeur est responsable des données décrites ici.

Contact : jay.lee.public@gmail.com

## 3. Ce qui est enregistré sur votre appareil

- Les chants obtenus à partir de vos photos, et vos corrections.
- Les photos d'origine, pour que vous puissiez les comparer pendant vos corrections.
- Les chants de la Bibliothèque que vous avez copiés dans vos propres partitions, et les modifications que vous y avez apportées.
- Un nombre que l'application a créé au hasard et qui sert au serveur à compter vos photos (voir la section 5).
- Vos réglages (langue, couleurs, son, collections, vibration au toucher, verrouillage de la rotation de l'écran).
- Vos choix pour chaque chant, comme le tempo.
- Les fichiers audio et vidéo que vous choisissez d'enregistrer, dans le dossier Download (Téléchargements) de votre appareil.
- Le fait que vous avez accepté les conditions, ainsi que la date et la version de cet accord.

Ces données restent dans l'espace de stockage privé de l'application, sauf les fichiers que vous enregistrez dans le dossier Download. Le développeur ne peut en voir aucune. L'application ne les copie ni chez le développeur ni vers un service de stockage en ligne.

Les fichiers de sauvegarde ne sont créés que lorsque vous en demandez un, et ne vont que là où vous les envoyez. Un fichier de sauvegarde contient vos chants et vos photos.

## 4. Ce qui est envoyé au serveur de reconnaissance, et pourquoi

Lorsque vous ajoutez une partition, chaque photo, ou chaque page d'un PDF transformée en image, est envoyée au serveur de reconnaissance par une connexion chiffrée. Le but est de la transformer pour vous en notes et en paroles, et de vérifier si une photo contient un second chant (voir ci-dessous). Les grandes images sont d'abord réduites. Une image déjà petite est envoyée telle quelle, si bien que les détails que votre téléphone ou votre appareil photo a enregistrés dans le fichier, comme la date, le modèle de l'appareil ou, si votre appareil photo l'enregistre, le lieu, sont envoyés avec elle ; le serveur ne les lit pas et ne les conserve pas.

Pour vérifier si deux chants sont mélangés sur une même photo, chaque photo est envoyée au serveur juste après que vous l'avez ajoutée (quelques secondes plus tard), avant que vous demandiez sa lecture, et même si vous ne la demandez pas ensuite. Le serveur cherche seulement où se trouvent sur la page les titres des chants, comme le numéro du cantique et le titre, répond, puis supprime aussitôt la photo. Les photos ne sont pas conservées.

Pour un PDF, le texte imprimé sur ses pages, comme le titre, les paroles et les noms du compositeur et de l'auteur, est également envoyé, car il aide le serveur à lire correctement les paroles.

En dehors de cela et du code d'accès propre à l'application, rien n'est envoyé : ni nom, ni compte, ni coordonnées. Le serveur :

- ne conserve la photo que pendant sa lecture ou sa vérification, puis la supprime,
- renvoie à l'application les notes et les paroles reconnues,
- ne garde aucune copie de la photo ni du résultat,
- n'utilise pas vos photos pour entraîner des systèmes d'intelligence artificielle.

Les photos sont lues uniquement par un logiciel ; personne ne les regarde.

Une photo de partition ne contient normalement aucune information personnelle. Merci de ne pas envoyer de photos montrant des personnes, ni de pages comportant des notes manuscrites privées que vous ne voudriez pas voir quitter votre appareil.

La Bibliothèque est intégrée à l'application. Ouvrir, écouter, copier ou modifier des chants de la Bibliothèque n'envoie rien au serveur.

À son ouverture, l'application lit aussi un court avis public sur GitHub, un service d'hébergement de fichiers. Cet avis indique les chants de la Bibliothèque qui ont été retirés et la plus ancienne version de l'application qui peut encore être utilisée. Rien sur vous ni sur vos chants n'est envoyé pour le lire ; comme pour tout téléchargement, GitHub voit l'adresse IP de la demande.

## 5. Détails techniques des demandes

Comme pour tout service sur Internet, le serveur et le réseau placé devant lui voient les détails techniques de chaque demande, comme l'heure et l'adresse IP. Le serveur ne les enregistre pas. Il retient seulement, pendant environ une heure et dans sa mémoire de travail, combien de photos sont venues d'une même adresse, afin que personne ne puisse le surcharger. Les notes qu'il écrit pour trouver les pannes ne contiennent aucune adresse ni aucune partie de votre photo. Avec chaque photo, l'application envoie aussi un nombre qu'elle a créé au hasard sur votre appareil. Ce nombre ne dit rien sur vous ni sur votre appareil. Le serveur s'en sert uniquement pour compter séparément les photos de chaque appareil, afin que les personnes qui partagent une même connexion Internet n'épuisent pas la part des autres, et il oublie aussi ce nombre au bout d'environ une heure.

La connexion parvient au serveur en passant par Cloudflare, une entreprise de réseau qui protège le serveur contre les attaques et les surcharges. La connexion chiffrée partant de votre appareil se termine chez Cloudflare, qui transmet chaque demande, photo comprise, au serveur. Les systèmes de Cloudflare traitent donc la photo pendant son trajet et voient les détails techniques de la demande. Cloudflare le fait selon sa propre politique de confidentialité : https://www.cloudflare.com/privacypolicy/

Ces informations servent uniquement à assurer le fonctionnement du service et à empêcher les abus. Elles ne servent pas à vous identifier, ne sont pas combinées avec d'autres données et ne sont pas vendues. Les entreprises d'Internet qui acheminent la connexion peuvent conserver leurs propres journaux selon leurs propres règles.

### Rapports d'erreur

Si quelque chose ne va pas dans l'application, celle-ci envoie un court rapport d'erreur au développeur par l'intermédiaire de Firebase Crashlytics, un service de Google, afin que le problème puisse être trouvé et corrigé. Un rapport indique ce qui n'a pas marché et à quel endroit du code propre à l'application, la version de l'application et l'écran qui était ouvert. Il indique aussi certaines choses sur l'appareil : son modèle, la version du système, la langue, la mémoire et l'espace de stockage libres, et dans quel sens il était tourné. Crashlytics attribue à chaque installation de l'application un numéro au hasard, afin que les rapports venant du même téléphone puissent être comptés ensemble ; ce numéro n'est ni votre nom ni votre identifiant publicitaire.

Un rapport ne contient jamais vos partitions, vos photos, les titres de vos chants, les paroles, les noms de fichiers ni les réponses du serveur. Le texte cité dans un message d'erreur est retiré avant l'envoi.

Les rapports ne sont envoyés qu'après que vous avez accepté ces conditions. Vous pouvez les désactiver à tout moment dans les réglages de l'application, sous Rapports d'erreur ; les rapports pas encore envoyés sont alors supprimés. Google conserve les rapports pendant 90 jours et les traite selon sa propre politique de confidentialité : https://policies.google.com/privacy  Comment Firebase traite les données : https://firebase.google.com/support/privacy

## 6. Les e-mails que vous envoyez

Si vous écrivez au développeur, par exemple pour poser une question ou faire un signalement de droit d'auteur, le développeur reçoit votre adresse e-mail et tout ce que vous écrivez. Ces informations servent uniquement à vous répondre et à traiter votre demande. Les signalements de droit d'auteur sont conservés aussi longtemps qu'ils peuvent être nécessaires pour montrer ce qui a été signalé et ce qui a été fait. Les autres messages sont supprimés lorsqu'ils ne sont plus nécessaires. Vous pouvez demander la suppression de vos messages.

Le contenu d'un signalement de droit d'auteur peut être transmis à la source du contenu concerné, comme l'explique la Politique relative au droit d'auteur. Vos coordonnées ne sont transmises que si vous êtes d'accord.

## 7. Publicité

L'application affiche des publicités fournies par Google AdMob, un service de Google. Une publicité en plein écran peut apparaître à l'ouverture de l'application et de temps en temps lorsque vous revenez à votre liste de partitions, mais pas pendant que l'application lit une partition ni sur l'écran où vous lisez et écoutez une partition. Quand vous voulez plus de pages gratuites, vous pouvez choisir de regarder une publicité jusqu'au bout, en échange de quoi l'application lit gratuitement d'autres pages pour vous et certaines publicités n'apparaissent pas pendant quelques heures. L'application compte, sur votre appareil uniquement, le nombre de pages qu'elle a lues pour vous aujourd'hui, le nombre de pages qu'elle lira gratuitement et le moment où une publicité a été affichée pour la dernière fois ; ces décomptes ne sont envoyés nulle part. Vos partitions, vos photos et les titres de vos chants ne sont jamais communiqués à Google.

Pour afficher et compter les publicités, et pour prévenir la fraude, le logiciel de Google intégré à l'application peut collecter :

- l'identifiant publicitaire de votre appareil,
- votre adresse IP, à partir de laquelle on peut déduire une localisation approximative (pays ou ville),
- des informations sur votre appareil, comme le modèle, la version du système, la langue et la taille de l'écran,
- les publicités qui ont été affichées et si vous les avez touchées,
- des informations techniques sur le fonctionnement du logiciel publicitaire, y compris les plantages.

Google reçoit ces informations directement ; le développeur ne les voit pas et ne reçoit que des totaux, comme le nombre de publicités affichées et ce qu'elles ont rapporté. Google les utilise selon sa propre politique de confidentialité : https://policies.google.com/privacy  Comment Google utilise les informations des applications qui affichent ses publicités : https://policies.google.com/technologies/partner-sites

Vos choix :

- Lorsque la loi l'exige, l'application vous demande votre choix avant d'afficher des publicités, et vous pouvez le modifier plus tard dans les réglages de l'application.
- Dans les paramètres de votre appareil (Google, puis Annonces), vous pouvez réinitialiser ou supprimer votre identifiant publicitaire. Sans lui, les publicités ne sont pas basées sur vos centres d'intérêt.
- Selon votre choix et votre région, les publicités peuvent être basées sur vos centres d'intérêt ou seulement sur des éléments généraux, comme l'application que vous utilisez et votre localisation approximative.

Certaines lois qualifient de « vente » ou de « partage » le fait de transmettre des données à un service publicitaire. Le développeur ne reçoit pas d'argent pour vos données en tant que telles, seulement pour les publicités affichées. Si la loi qui vous concerne vous donne le droit de refuser ce partage, utilisez les choix ci-dessus ou écrivez au développeur.

## 8. Les autres intervenants

- **Hébergement et réseau.** Le serveur de reconnaissance fonctionne sur l'ordinateur personnel du développeur, et non chez un hébergeur. Les entreprises d'Internet qui le relient au réseau, dont Cloudflare, acheminent les demandes et voient les détails techniques décrits à la section 5.
- **E-mail.** L'adresse de contact est une adresse Gmail ; les messages que vous envoyez sont donc traités par Google en tant que fournisseur de messagerie.
- **Boutique d'applications.** La boutique depuis laquelle vous avez installé l'application conserve ses propres données sur les installations et les mises à jour, selon sa propre politique de confidentialité. Le développeur peut voir des totaux fournis par la boutique, comme le nombre d'installations et les rapports de plantage, mais pas qui vous êtes.
- **Autorités.** Des informations ne sont communiquées aux autorités que lorsque la loi l'exige. Le développeur détient très peu d'informations qui pourraient être communiquées.

- **Publicité.** Google, comme décrit à la section 7.
- **Rapports d'erreur.** Google, par l'intermédiaire de Firebase Crashlytics, comme décrit à la section 5.
- **L'avis.** GitHub, qui héberge le court avis public décrit à la section 4.

En dehors de cela, le développeur ne vend, ne loue et ne partage de données avec personne.

## 9. Où se trouve le serveur

Le serveur de reconnaissance peut se trouver dans un autre pays que le vôtre. Vous pouvez demander au développeur où il se trouve actuellement.

ChoirNote est utilisé dans le monde entier. Lorsque vous ajoutez une partition, votre photo est envoyée au serveur pour être vérifiée et lue, et elle y est supprimée juste après à chaque fois. Le pays où se trouve le serveur peut avoir des règles de protection des données différentes de celles de votre pays. Comme la photo n'est pas conservée et qu'aucun profil personnel n'est constitué, le développeur estime que le risque est faible. Si vous ne voulez pas qu'une photo quitte votre pays, n'ajoutez pas de partitions par photo ; la Bibliothèque et les chants déjà présents sur votre appareil fonctionnent sans le serveur.

## 10. Ce qui n'est pas collecté

L'application ne vous demande pas votre nom, votre adresse e-mail, vos contacts ni votre localisation. Le développeur n'utilise aucun outil de mesure d'audience qui lui soit propre. Le seul logiciel extérieur qui collecte des informations est le logiciel publicitaire décrit à la section 7 et les rapports d'erreur décrits à la section 5.

## 11. Autorisations et fonctions de l'appareil

- **Appareil photo et photos :** l'application utilise l'appareil photo ou le sélecteur d'images de votre appareil. Elle ne reçoit que les images de partition que vous choisissez.
- **Réseau :** pour joindre le serveur de reconnaissance, lire l'avis et charger les publicités.
- **Identifiant publicitaire :** utilisé par le logiciel publicitaire, comme l'explique la section 7.
- **Vibration :** pour la courte vibration au toucher. Vous pouvez la désactiver dans les réglages. Aucune donnée n'est collectée.
- **Poursuite du fonctionnement en arrière-plan :** pour que la lecture de vos photos ne soit pas interrompue lorsque vous quittez l'écran. Aucune donnée n'est collectée.
- **Verrouillage de la rotation de l'écran :** empêche l'écran de pivoter pendant que vous répétez. Aucune donnée n'est collectée.

## 12. Les fichiers que vous partagez

Les fichiers de chants, les fichiers audio, les vidéos et les fichiers de sauvegarde ne quittent l'application que lorsque vous les exportez ou les partagez, au moyen de la fonction de partage de votre appareil, vers la destination que vous choisissez. Ce qu'il en advient ensuite relève de ce service et de la personne qui les reçoit. Un fichier de chant que vous partagez ne contient que les notes et les paroles ; vos photos n'y sont pas incluses. Un fichier de sauvegarde contient vos chants et vos photos.

## 13. Durée de conservation

- **Sur votre appareil :** jusqu'à ce que vous supprimiez le chant, effaciez les données de l'application ou désinstalliez l'application. Les fichiers du dossier Download et les fichiers de sauvegarde restent jusqu'à ce que vous les supprimiez vous-même.
- **Photos sur le serveur :** uniquement pendant le moment où elles sont lues ou vérifiées.
- **Détails techniques d'une demande :** environ une heure, uniquement en mémoire de travail ; voir la section 5.
- **E-mail :** voir la section 6.
- **Rapports d'erreur :** conservés par Google pendant 90 jours ; voir la section 5.
- **Informations publicitaires :** conservées par Google selon ses propres règles ; voir la section 7.

## 14. Sécurité

- Les photos sont transmises par une connexion chiffrée jusqu'à Cloudflare, qui les transmet au serveur (section 5).
- Le serveur ne conserve ni photos ni résultats ; il n'existe donc aucune réserve de partitions d'utilisateurs qui pourrait fuiter.
- Les données présentes sur votre appareil se trouvent dans l'espace de stockage privé de l'application, protégé par votre appareil. Utilisez un verrouillage de l'écran pour les protéger.
- Les fichiers de sauvegarde et les fichiers exportés ne sont pas chiffrés par l'application. Conservez-les en lieu sûr.

Aucun système n'est parfaitement sûr. Si le développeur apprend l'existence d'un problème touchant les données des utilisateurs, il le corrigera et en informera les utilisateurs de manière appropriée, par exemple dans l'application ou sur la page du code source.

## 15. Vos choix et vos droits

La plupart de vos données sont entre vos mains :

- **Consulter et modifier :** vos chants, vos photos et vos réglages se trouvent dans l'application, où vous pouvez les consulter et les modifier.
- **Emporter :** créez un fichier de sauvegarde ou partagez un fichier de chant.
- **Supprimer :** supprimez un chant dans l'application, ou désinstallez l'application pour effacer tout ce qui y est enregistré.

Pour le peu d'informations que le développeur peut détenir (les e-mails que vous avez envoyés, et les rapports d'erreur), vous pouvez lui demander ce qui suit. Pour les informations détenues par Google à des fins publicitaires, utilisez les choix de la section 7 ou les outils propres à Google.

- quelles informations sont détenues à votre sujet,
- une copie de ces informations,
- leur correction,
- leur suppression,
- l'arrêt ou la limitation de leur utilisation.

Écrivez à jay.lee.public@gmail.com. Le développeur répond dès que possible, généralement en quelques jours et dans tous les cas dans un délai d'un mois. Le serveur ne garde aucune trace des demandes ; il n'y a donc normalement rien concernant votre utilisation de l'application que le développeur pourrait consulter.

L'exercice de ces droits est gratuit, et vous ne serez pas traité différemment parce que vous les exercez. Selon l'endroit où vous vivez, vous pouvez aussi avoir le droit de déposer une réclamation auprès de l'autorité locale de protection des données.

## 16. Enfants

L'application est conçue pour les adultes et ne s'adresse pas aux enfants. La publicité est limitée à des contenus adaptés à tous les publics. Le développeur ne demande de données personnelles à personne. Les enfants doivent utiliser l'application avec l'accord d'un parent ou d'un tuteur, comme l'indiquent les Conditions d'utilisation. Si vous pensez qu'un enfant a envoyé des informations personnelles au développeur par e-mail, écrivez au développeur et elles seront supprimées.

## 17. Modifications

Cette politique peut être mise à jour. Le numéro de version et la date indiqués en haut montrent quelle version s'applique. Si des outils de mesure d'audience, des comptes, une sauvegarde en ligne, un serveur qui conserve des données ou un autre service publicitaire sont ajoutés, cette politique sera mise à jour avant la publication de ces versions, et l'application vous demandera à nouveau votre accord lorsque la modification est importante.

## 18. Contact

Questions, demandes et réclamations concernant la confidentialité : jay.lee.public@gmail.com

Adapté en partie des politiques open source de Basecamp (https://github.com/basecamp/policies) / CC BY 4.0
