# Le Monde


## Types de Terrains
- **Océan, plaines, forêts, montagnes, déserts, toundra, etc.** : Tous implémentés. Les types incluent : océan, côte, estran (foreshore), rivière, plaine, forêt, montagne, marais (swamp), désert, savane, jungle, steppe, toundra, banquise, brouillard (fog), et leurs variantes collines (plainHill, forestHill, jungleHill, savanaHill, steppeHill, toundraHill, desertHill, banquiseHill).
- **Système Climatique** : Zones de température et d'humidité générées procéduralement.
- **Rivières** : Générées automatiquement depuis les montagnes jusqu'à l'océan.
- **Côtes et Îles** : Zones littorales générées avec garantie d'accès aux îles.

## Grille de référence
Le monde se joue sur une carte **cylindrique** composée de cases **hexagonale**. Autrement dit, tout ce qui sort à gauche revient par la droite, et vice versa. Les hexagones présentent l'avantage d'équilibrer les vitesses et distances de déplacement dans toutes les directions (contrairement aux cases carrées ou les diagonales sont plus rapides que les autres déplacements).
## Dimensions
Techniquement, une ville devrait pouvoir avoir une zone d'influence de **_3_** ou **_4_** cases de rayons, et chaque joueur devrait piloter **_1_** à **_5_** villes.
Donc on peut compter 61 cases d'aire pour une ville, **_305_** pour un joueur. On voudrait au moins 200 **_joueurs_** par monde, donc un **_minimum_** de **_61.000_** cases. Il faudrait compter également les zones inexploitables, etc. 
C'est pourquoi j'ai choisi comme valeur par défaut un monde de **_320x250_**. Je pense qu'il pourrait passer à 450x300 si les joueurs sont trop à l'étroit, et en fonction des retour, si 200 joueurs est suffisant ou non, si 5 villes à jouer c'est trop peu ou non ...
## Génération procédurale
Je n'y peux rien, j'aime ça. De plus l'exploration me fait toujours plaisir. Donc la carte doit être générée de façon procédurale avec une cohérence réaliste. Voici comment cela devrait être fait :
### Températures
 - Soit H la distance pole nord/pole sud du monde (le nombre de rangées)
 - Le cercle polaire, c'est 1/14 de H
 - Les tropiques, sont à 1/8 de H de l'équateur
 - Les zones chaudes sont entre les deux tropiques
 - Les zones froides au delà des cercles polaire
 - Les zones gelées, pour éviter d'en prendre trop sur la carte, sont limitées à 4 cases des bords nord/sud

### Océans et montagnes
 Ensuite, les plaques tectoniques doivent simplement séparer des plaques continentales par des **montagnes** ou des **océans** (que l'on garde volontairement en forme de couloir pour maximiser les lieux de jeux des joueurs).
### Humidité
C'est simple, sur terre il existe un vent dominant Est-Ouest du fait de la rotation de la Terre à hauteur de l'équateur. Pour une raison que j'ignore, ils sont dominant Ouest-est prêt des pôles. et entre les deux ils se repoussent en altitude. Bref, l'humidité permet de calculer la pousse des **forêts**, qui est en fait là ou les nuages arrosent le plus. Les montagnes empêche le passage des nuages créant des zones "sans forêt".
### Rivières
Très simple, tirage aléatoire d'une montagne avec de la plaine adjacente, définie alors comme source, et la rivière courre "aléatoirement" jusqu'à trouver un océan.
### Déserts
 Facile, une plaine en zone chaude devient une savane. Une grande zone de savane créé un désert en son sein.
 
## Aménagement du territoire
Les unités peuvent modifier le territoire via des ordres dédiés :
 - Défricher la jungle ou la forêt pour obtenir de la plaine
 - Drainer les marais pour obtenir de la plaine
 - Créer des **irrigations** sur les cases adjacentes à une rivière, un océan ou une irrigation existante (bonus de production alimentaire). **Interdit sur les cases de ville.**
 - Construire des **pistes** (3600 points) ou des **routes** pavées (14400 points) pour réduire le coût de déplacement, ainsi que des **ponts** (28800 points) et des **irrigations** (2880 points)

Les **pistes/routes** et les **irrigations** s'usent si elles ne sont pas entretenues (cf. détails en section [Usure des aménagements](#usure-des-aménagements)).

## Vie du territoire (WIP)
Les calculs de zones chaude/tempérée/froide/humide sont en place. L'évolution naturelle du terrain est implémentée : passage `worldEvolution` exécuté chaque TIC (`NATURAL_DRIFT_PROBA = 0.025`, soit environ 1 événement tous les 4032 TIC = 2 semaines, par case éligible).

### Drift naturel
Une case a une chance de changer de type chaque TIC si elle est **éligible** :
 - elle n'est ni océan, ni montagne, ni rivière, ni forêt, ni jungle ; pas une côte hors zone polaire
 - elle n'a pas de **route active** (une piste ou route gèle le terrain)
 - elle n'est pas **exploitée**, ni sur une **ville**, ni sur une unité **statique**
 - elle n'est pas entourée de cases du même type qu'elle
 - son climat et son humidité sont complets

La probabilité de transition est `NATURAL_DRIFT_PROBA` pondérée par le nombre de voisins favorables (`chances / 6`). Les transitions possibles dépendent des familles de terrains (cf. `possibleNaturalTransitions` : plaine, savane, désert, forêt/jungle selon le climat, etc.).

### Usure des aménagements
 - **Pistes/routes** : usure de `ROAD_WEAR` (1) par TIC sur une case **vide** de toute unité ; gelée sur une case de ville (elle est entretenue par `processCityRoads`) ; remise à zéro si le terrain devient illégal.
 - **Irrigations** : +1 par TIC si la case est **exploitée en nourriture**, -1 sinon. À 0, l'irrigation se termine et le terrain se transforme (20 % de chance en forêt/jungle selon le climat, marais, variante colline si le terrain est en colline ; le désert est exclu).
 - Une case exploitée ou sur une ville ne dérive pas (gelée).

### Événements : Catastrophes naturelles
Tempêtes qui frappent aléatoirement le monde. Effets sur 1 rayon autour de l'impact :
 - Diminution de la production des villes (bois/pierre/nourriture)
 - Disband des unités civiles ?
 - Ralentissement des unités militaires ?
 - Les bâtiments perdent 1-5 HP par tour (sauf Tier 0) ? 
 - Création spontanée d'unités militaires sauvages et d'armement ?

### Génération spontanée de pistes
Des pistes peuvent apparaître spontanément sur la carte au fil du temps.

### Partout (obsolète, remplacé par le drift naturel)
Les anciennes règles d'évolution "hors contrôle des joueurs" (ci-dessous) sont **remplacées** par le drift décrit plus haut (NATURAL_DRIFT_PROBA par TIC, sans fenêtre "une fois par jour").

#### Anciennes règles (avant implémentation du drift)
 - une case plaine entourée de plaine ou de savane en zone chaude devient une savane
 - une case savane entourée de cases savane ou de désert sur 3 de rayon devient un désert
 - une fois par jour (tous les 288 tours) : une case entourée de 4 forêts ou de jungle a 1/6 chances de devenir elle-même une forêt ou une jungle ; une case forêt ou jungle entourée de 4 plaines a 1/6 chances de devenir une plaine

## A REVOIR
https://www.britannica.com/science/climate-meteorology/Upper-level-winds

![[G_nbakbXoAA0eRU.jpg]]