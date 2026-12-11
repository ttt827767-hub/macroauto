# Macro Auto 2.4 : obtenir l'APK

## Important : choisir une seule méthode GitHub

**Méthode A — dépôt contenant les fichiers du projet (recommandée)**
1. Décompresse l'archive et envoie le contenu du dossier `MacroAuto` dans un dépôt GitHub (pas le ZIP lui-même).
2. Le fichier `.github/workflows/build.yml` est déjà présent : GitHub Actions peut donc le détecter.
3. Le workflow compile sur la branche `principal` ou après un lancement manuel depuis l'onglet Actions. L'APK est publié dans la release `apk-latest`.

**Méthode B — dépôt contenant uniquement le ZIP**
GitHub ne décompresse pas un ZIP pour détecter les workflows. Si tu téléverses uniquement `MacroAuto_9.zip`, le workflow placé à l'intérieur de cette archive ne sera pas exécuté. Il faut alors créer séparément un fichier `.github/workflows/build.yml` dans le dépôt et lui faire décompresser l'archive.

Dans les deux cas, ne mélange pas les deux workflows : celui inclus dans le projet compile les fichiers déjà extraits à la racine.

## Compatibilité Android

L'application s'installe à partir d'**Android 8 (API 26)**. La capture d'écran utilisée par les fonctions de détection nécessite **Android 11 (API 30) ou plus** ; sur Android 8 à 10, l'enregistrement et le rejeu de macros ainsi que l'auto-clic restent disponibles, mais pas la détection visuelle.

Après compilation, télécharge `MacroAuto.apk` depuis la release `MacroAuto - dernier APK`. Autorise l'installation depuis cette source si Android le demande.

**Sur le téléphone après installation** : Réglages > Accessibilité > Macro Auto > activer (Android 13 : Infos de l'appli > ⋮ > Autoriser les paramètres restreints). Xiaomi : batterie « Aucune restriction » + démarrage automatique.

Le workflow fourni dans `.github/workflows/build.yml` installe Java et Gradle, compile le projet puis publie ou met à jour la release `apk-latest`. Il est configuré pour la branche `principal`.


Option PC : Android Studio > File > Open > dossier MacroAuto, puis Build > Build APK(s).

## Nouveauté v2.4 : fiabilité et sécurité renforcées
- La protection bloque maintenant les clics quand Android ne fournit pas assez d’informations pour vérifier la fenêtre cible.
- Les macros vérifient chaque point enregistré avant de rejouer un geste.
- Un geste interrompu par Android arrête proprement la lecture au lieu d’être compté comme réussi.
- Les données de macros et les listes d’applications sont lues de façon défensive pour éviter les plantages sur données endommagées.
- La capture d’écran d’accessibilité est déclarée explicitement. La détection visuelle nécessite Android 11 minimum ; les autres fonctions restent compatibles à partir d’Android 8.

## Nouveauté v2.3 : sécurité (notifications, appels, listes d'applis)
- **Jamais sur une notification ni un appel** (activé par défaut) : avant chaque clic, l'appli regarde ce qui est affiché à l'endroit exact du clic. Si c'est une notification, la barre du haut ou du bas, le volume, ou l'écran d'appel, le clic est évité et reprend tout seul quand c'est parti. Si le téléphone sonne, tout s'arrête : ça ne décroche jamais.
- **Applis interdites / autorisées** : écran d'accueil > Sécurité > « Choisir les applis… ». Deux modes : « Partout, sauf dans les applis interdites » ou « Seulement dans les applis autorisées » (le plus strict). Depuis le panneau (Avancé > ⚙ Réglages > 🛡 Sécurité), ouvre une appli puis touche 🚫 ou ✅ pour l'ajouter à la liste sans quitter l'appli.
- Limite : un clic déjà envoyé (au plus environ un dixième de seconde) ne peut pas être rattrapé si une notification apparaît pile à cet instant.
- Si Android demande de réactiver le service après la mise à jour (nouvelle autorisation : lire la liste des fenêtres), réactive Macro Auto dans Accessibilité. Si les clics sont tous évités à tort, décoche « Jamais sur les notifications et les appels ».

## Nouveauté v2.2 : mode Classique ultra simple + mode Avancé, tout réglable depuis ton jeu
Le panneau flottant a maintenant deux modes, choisis en haut du panneau (ou avec l'interrupteur « Mode avancé » de l'écran d'accueil) :
- **Classique** (par défaut) : un autoclicker en 3 gestes. ▶ Démarrer (si aucun endroit n'est choisi, il te demande de toucher l'écran, puis il démarre tout seul), vitesse avec **−** et **+** (ou 🐢 Lent, 🚶 Normal, 🏃 Rapide, 🚀 Max), ⏱ arrêt automatique en un seul bouton.
- **Avancé** : les 4 onglets ⏺ Rejouer, ⚡ Auto-clic, 🔍 Détecter et le nouvel onglet violet ⚙ **Réglages**.
- **Tout se règle sans quitter l'autre appli** (navigateur, Cookie Clicker, jeu…) : le panneau reste par-dessus et n'a pas besoin du clavier, chaque valeur se change avec − et +. L'onglet Réglages contient la vitesse, les répétitions, les pauses, les tolérances de détection, le compte à rebours, l'arrêt automatique, les variations au hasard, « un seul clic » et « adaptation écran ».
- L'écran d'accueil est plus court : en mode classique, il montre seulement la mise en route, 3 gestes, la vitesse et 3 questions. Le reste (macros, détection, réglages chiffrés, mode d'emploi complet) apparaît avec l'interrupteur « Mode avancé ».
- Les valeurs changées dans le panneau se retrouvent à l'identique dans l'appli, et inversement.

## Nouveauté v2.1 : design refait
- Nouvelle icône (boucle + point d'enregistrement).
- Panneau en 3 onglets colorés : ⏺ Rejouer (rouge), ⚡ Auto-clic (orange), 🔍 Détecter (turquoise). Une phrase explique toujours quoi faire.
- Bouton ? dans le panneau : aide de l'onglet ouvert. Bouton – pour le réduire.
- Détecter : choix Carte / Image / Couleur / Changement / Photo, puis bouton ① pour préparer et 🔍 Lancer.
- Écran d'accueil : mise en route guidée, 3 outils avec « Comment faire », mode d'emploi en questions-réponses.

## Nouveauté v2.0 : écran refait, panneau avec libellés
- Écran d'accueil en cartes : étapes guidées, état du service visible d'un coup d'œil, aide « À quoi servent les boutons ? ».
- Tous les réglages sont enregistrés automatiquement (plus de bouton « Enregistrer »). Les réglages rarement utiles sont rangés dans « Réglages avancés ».
- Chaque bouton du panneau flottant a maintenant son nom sous l'icône. 🔁 Boucle affiche ON quand elle est active.
- Nouvelle icône d'appli. Clé de signature fixe (voir ci-dessus).

## Nouveauté v1.1 : détection précise + clic automatique
Nouvelle ligne de boutons dans le panneau flottant : 🖼 🎨 🧭 🔍
- 🖼 **Logo / forme** : dessine un rectangle bien serré autour de ce qu'il faut reconnaître. Il sera cherché n'importe où dans la zone 🔲 (ou sur tout l'écran) et cliqué au centre dès qu'il apparaît.
- 🎨 **Couleur précise** : touche un pixel de la couleur voulue. Clic dès qu'un amas de cette couleur (assez de pixels) apparaît.
- 🧭 **Mode** : logo → couleur → changement dans la zone. En mode « changement », dessine d'abord la zone avec 🔲 : clic dès que ça change à cet endroit exact.
- 🔍 **Lancer / arrêter** la surveillance (arrêt d'urgence : volume bas).
Réglages dans l'appli : tolérance du logo (%), tolérance de la couleur, nombre minimal de pixels, seuil de changement, « tout l'écran », « cliquer une seule fois puis s'arrêter ».

## Nouveauté v1.2 : adaptation automatique à l'écran
Case « Adaptation automatique à l'écran » (cochée par défaut) : la détection ignore la luminosité automatique, le mode sombre/clair et la teinte de l'écran (filtre de lumière bleue, etc.).
- 🖼 Logo / forme : reconnu par ses **contours**, plus par ses couleurs exactes. Réglage « ressemblance minimale » (65 % par défaut ; plus haut = plus strict).
- 🎨 Couleur : reconnue par sa **teinte** (orange reste orange, même sombre ou délavé). Réglage « tolérance de teinte » (15° par défaut). Un gris, un blanc ou un noir n'ont pas de teinte : l'appli utilise alors la couleur exacte.
- 🧭 Changement dans la zone : compare la structure et la teinte moyenne, donc un écran qui s'assombrit tout seul ne déclenche plus de faux clic.
Décoche la case pour revenir à la comparaison des couleurs exactes.
L'analyse tourne maintenant en arrière-plan : le téléphone ne rame pas pendant la surveillance.

## Nouveauté v1.3 : mode « carte qui passe au vert » 🟩
Pour les listes de cartes (rectangles) qui passent de l'orange au vert :
- 🧭 jusqu'à « carte qui passe au vert », dessine la zone 🔲 autour de la liste des cartes (conseillé), puis 🔍.
- Chaque carte est cliquée **une seule fois**, dès qu'elle devient verte.
- Les cartes **oranges** (même nombreuses) et **grises** (déjà utilisées) ne sont jamais cliquées.
- Quand une carte n'est plus verte (grise ou disparue), l'appli l'oublie : la carte suivante sera cliquée à son tour, même au même endroit.
- Si une carte reste verte plus de 8 secondes (clic sans effet), l'appli réessaie (réglable, 0 = jamais).
- Fonctionne aussi avec un écran plus sombre ou plus clair (la luminosité est ignorée).
Réglages si besoin : teinte du vert (75° à 165° par défaut), surface minimale, remplissage minimal.

Cette appli est une appli **Android**. Elle ne peut pas fonctionner sur iPhone (iOS ne permet pas à une appli de lire l'écran d'une autre appli ni d'y toucher).
