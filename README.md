# Diagnostic du navigateur

Page autonome en HTML et JavaScript destinée à examiner les capacités d’un navigateur, notamment sur une télévision connectée. Le fichier fourni sous le nom `diagnostic.html` est conservé sans modification et nommé `index.html` dans ce dépôt.

## Utilisation

Ouvrir `index.html` dans le navigateur à diagnostiquer. La page affiche un rapport, propose de le copier et permet de relancer les vérifications. Un hébergement HTTPS peut être nécessaire pour que certaines API, notamment le presse-papiers et les fonctions en contexte sécurisé, soient disponibles.

Le rapport décrit l’identité du navigateur, l’écran, les capacités vidéo et codecs, les API web disponibles et certains indices de compatibilité TV. Les résultats indiquent la prise en charge déclarée des fonctions ; ils ne garantissent pas la lecture de tous les flux.

## Confidentialité et réseau

Le rapport est calculé et affiché dans le navigateur. Le code fourni ne contient pas de mécanisme d’envoi du rapport à un serveur.

Attention : contrairement à ce que peut laisser penser la phrase d’accueil du fichier original, la page n’est pas entièrement hors ligne. Elle effectue une requête HTTP HEAD vers un guide XMLTV sur `raw.githubusercontent.com` pour tester CORS et interroge les API DRM du navigateur. Cette requête réseau communique les informations habituelles d’une connexion au serveur distant. Éviter de partager un rapport contenant des informations que vous souhaitez garder privées.

Une page web ne peut pas dresser une liste fiable des extensions installées ni en installer. Les conclusions affichées sont indicatives.

## Sécurité

Aucun token GitHub ni autre secret n’est nécessaire pour utiliser cette page. Ne jamais en ajouter au fichier ou à un commit.
