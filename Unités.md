# Unités
----
![Unit.png](media/Unit.png)

Les unités sont, avec les villes, le cœur du gameplay, puisqu'elles permettent au joueur d'explorer, de construire, de récolter, de faire la guerre.

## Informations
Pour accéder aux informations d'une unité, _sélectionnez-la_ puis cliquez sur l'icône ![infoicone.png](media/infoicone.png) ou bien utilisez l'un des raccourcis claviers pour accéder directement aux onglets suivants (**si** votre unité dispose d'un tel onglet !) :
 - "**G**" (pour informations **G**énérales)
 - "**I**" (pour **I**nventaire)
 - "**P**" (pour **P**roduction)

![unittab.png](media/unittab.png)

## Donner des ordres
Pour donner des ordres à une unité, _sélectionnez-la_ puis cliquez sur l'ordre de votre choix. 

![unitorder.png](media/unitorder.png)

Un panneau de confirmation s'affichera. Pour tous les ordres permettant le mouvement, cliquez sur la map directement avec votre _clic gauche_ pour ajouter une étape. Vous pouvez déplacer la map avec le _clic centre_ ou les flèches de votre clavier. Vous validez la dernière étape comme une destination en cliquant sur _OK_.

![move.png](media/move.png)

Certains ordres permettent d'**aménager le terrain** (Cf. [Monde](Monde.md))

**Important** : Les ordres de **déplacement** et d'**attaque** sont distincts. Un ordre de mouvement amène l'unité vers sa destination sans intention d'attaquer. Un ordre d'attaque cible explicitement une unité ou ville ennemie.

## Types d'unités
Il existe 4 catégories fonctionnelles d'unités, chacune avec sa propre logique de progression :

### Guerrières (militaire)
Unités de combat, défense et siège. Elles progressent via l'ordre **Amélioration** en ville, qui les fait monter en tier d'équipement.

 Chaîne principale (Infanterie) :
milice ──▶ brfighter ──▶ irfighter ──▶ legion

Branches latérales (progression via Amélioration) :
- **Archers** : archer ──▶ crossbowman
- **Cavalerie** : brfightercavalry ──▶ irfightercavalry ──▶ heavycavalry
- **Navale** : coastguard ──▶ mediumgalley ──▶ quadrireme
- **Engins de siège** : balista ──▶ catapult

Unités sans progression (recrutement direct) : phalanx, warelephant, catapult, espions, généraux, missidominici. Les forts sont uniquement des cibles de Transformation.

### Récolteuses (économie)
Les unités **reaper** récoltent **toutes** les ressources disponibles sur le terrain (nourriture, bois, minerais…). Il n'y a pas de spécialisation par type de ressource.

Le reaper progresse via **Amélioration** en 4 paliers, chaque palier ajoutant des travailleurs au camp.

reaper1 (1 worker) ──▶ reaper2 (2 workers) ──▶ reaper3 (2 workers) ──▶ reaper4 (3 workers)

Le reaper peut se transformer en **camp** fixe via l'ordre **Transformation** (ex: camp de récolte 1), ce qui conquiert le territoire adjacent.

### Transporteuses (économie)
Unités dédiées au transport de ressources. Progressent via **Amélioration** : plus grosse capacité d'inventaire et meilleure vitesse.

- **Terrestre** : cariole (inventaire:4, vitesse:3) ──▶ horsedrawncariole (inventaire:6, vitesse:3) ──▶ horsedrawnwagon (inventaire:8, vitesse:3)
- **Maritime** : chaland (inventaire:4, vitesse:2) ──▶ barge (inventaire:8, vitesse:3) ──▶ cabotin (inventaire:12, vitesse:4)

### Modificatrices de terrain (craft)
Unités qui aménagent le territoire. Progressent via **Amélioration** : chaque tier débloque de nouveaux ordres terrain.

laborer ──▶ drainer ──▶ masons ──▶ engineers
(pistes)   (+irriguer,   (+routes)  (+ponts)
            +assécher)

## Caractéristiques
Les unités ont des caractéristiques :
### Mouvement
#### Actuellement
Les unités ont un score de _déplacement_ de **1 à 5** (lent : espion, général, missi dominici = 1 ; rapide : balista, catapult = 5 ; les structures statiques = 0).
Les terrains ont un score de **1 à 5** (Easy=1 / Medium=2 / Medium-Hard=3 / Hard=4 / Very Hard=5).
L'addition du score de l'unité et du score de terrain donne le **nombre de tours** nécessaire au passage à la case suivante. Les **routes** réduisent ce coût de 1. Le score final est compris entre **1 et 12** tours (soit entre 5 minutes et 1 heure avec le TIC de 5 minutes).

#### Ordre "greffe" (à implémenter)
Permet de grouper plusieurs unités pour un déplacement simultané. Le groupe se déplace à la vitesse de l'unité la plus lente. Utile pour escorter des unités civiles avec des militaires.
#### À faire
 - Les unités navales ne peuvent aller sur la terre, sauf les villes qui sont considérées comme des ports dès qu'elles sont en bord d'océan ou de rivière.

### Vision
#### Actuellement
Couramment nommé **FOV** ("field of view"), c'est le nombre de cases (rayon) que voit une unité. Il y a un score d'unité, de **1 à 3**, et un bonus de terrain, de **0 à 2**.

### Moral
C'est l'équivalent de la vie des unités, sur une échelle de 0 à 100. Lorsque l'unité tombe à 0, elle disparaît.
#### Actuellement
 - Sur un terrain sans production de nourriture (désert, banquise, montagne…) : -1pt par tour
 - 0 moral = destruction de l'unité
 - Les unités en garnison dans une ville amie récupèrent **1 pt de moral gratuitement** par tour. Hors d'une ville, elles récupèrent **1 pt de moral en consommant 1 unité de nourriture** (1 nourriture = 1 moral)
> **Note** : La trêve nocturne et le bonus de première victoire ont été abandonnés.

## Zone de contrôle (ZoC)
Cf. [Zone de contrôle](Zone%20de%20Controle.md)

## Conquête de territoires
Cf. [Conquête de territoires](Conquete%20de%20Territoires.md)

## Combat
### Actuellement
Le combat utilise les scores d'attaque et de défense des unités, combinés aux bonus du terrain et au moral. Le calcul prend en compte :
 - Bonus de terrain (défensif ou offensif)
 - Score d'attaque ou de défense de l'unité
 - Aléatoire (-50% à +50%)
 - Moral de l'unité (multiplicateur)
 - Bonus de fortification (si combat depuis une ville ou un fort)

Les combats génèrent des rapports détaillés envoyés aux deux joueurs. Les unités perdantes peuvent tenter de battre en retraite. Une ville n'est capturée que lorsque **tous ses défenseurs ont été éliminés** : une ville sans défenseur militaire est conquise dès qu'une unité militaire ennemie s'y déplace.

**Règle importante** : Les unités civiles ont un score d'attaque de **0**. Elles ne peuvent pas attaquer.

## Inventaire
Les unités disposent d'un **inventaire** avec un nombre de slots qui va de **0 à 12** selon le type (le cabotin est la plus grande, avec 12 slots). Lorsqu'elles meurent, elles laissent sur place un **loot** qui se dégrade avec le temps : **-1 unité de volume par item, par tour**, l'item étant vendu au fur et à mesure au Marchand Magique. Le loot coulé en océan disparaît instantanément.

Le loot d'une unité morte contient les ressources qui ont servi à la construire, avec une part d'aléatoire.

## Transformation vs Amélioration
Deux ordres permettent de transformer une unité : ils sont distincts et ne se substituent pas :

- **Transformation** : transformation *bidirectionnelle* (A ↔ B), gratuite et rapide. Exemple : reaper ↔ camp de récolte, milice ↔ fort en bois. Peut se faire n'importe où sur le terrain. L'identité de l'unité est conservée.
- **Amélioration** : progression *unidirectionnelle* (A → B, sans retour) vers une unité plus puissante. Se fait **en ville uniquement**, coûte du temps, requiert les bâtiments appropriés (ex: la cabane de récolteurs pour recruter et améliorer un reaper). L'identité de l'unité est conservée.

## Campement
Les unités récolteuses et militaires peuvent se transformer en **structures statiques** via l'ordre **Transformation** : le reaper devient un camp de récolte, la milice devient un fort en bois, etc.

Ce faisant (sauf pour les tours d'observation), l'unité **conquiert le territoire** immédiatement adjacent.

## Espionnage
Le système d'espionnage permet d'infiltrer une ville ennemie pour obtenir des informations secrètes sur celle-ci.

#### Espion
L'unité **espion** est une unité spéciale qui se déplace secrètement sur la carte. Elle est invisible aux autres joueurs et peut se déplacer librement dans les territoires ennemis.

L'infiltration se fait via l'ordre **Transformation** lorsque l'espion est physiquement présent dans une ville ennemie. Il devient alors un **espion infiltré**.

#### Contre-mesures
 - Le propriétaire de la ville ne peut pas voir l'espion infiltré directement
 - Chaque tour, la ville a une chance de détecter **chacun** des espions infiltrés présents sur sa case (pas de limite d'un espion par ville : tous les espions infiltrés ennemis sont traités en liste)
 - Le taux de détection (probabilité par espion, par tour) vaut :
   0,01 + (civils × 0,01) + (militaires × 0,05) + (espions propres × 0,1) + 0,01 × (50 000 - population) / 10 000, ce dernier terme étant nul dès que la ville atteint 50 000 habitants.
   (civils, militaires et espions du propriétaire présents sur la case de la ville ; les villes PNJ et sans joueur n'ont pas de détection)
 - Si détecté, l'espion infiltré est détruit (événement de détection pour la ville, notification pour le joueur espion)
 - Avant le tirage de détection, le champ de vue de la ville hôte est révélé en permanence au propriétaire de chaque espion infiltré : l'espion livre donc son dernier rapport même s'il est détruit ce tour
 - L'espion peut se dés-infiltrer à tout moment avec l'ordre **Transformation** (retour à l'état espion normal)
 - Si la ville est capturée ou détruite, l'espion infiltré redevient un espion normal
 - Les espions invisibles ne comptent pas dans le calcul de "case occupée" (crowded) pour les joueurs qui ne les possèdent pas

### À faire
 - **Missions d'espionnage** (sabotage, assassinat, vol de ressources)
 - **Réseaux d'espions** (un espion peut gérer plusieurs villes)
 - **Espionnage économique** (voir les ressources, les échanges commerciaux)
