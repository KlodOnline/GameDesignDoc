# Villes
___
![Ville.png](media/Ville.png)

Les villes sont, avec les unités, le cœur du gameplay. Elles permettent de créer des bâtiments, de recruter des unités, de gérer des inventaires importants, et d'exploiter beaucoup de ressources.

## Informations
Pour accéder aux informations d'une ville, _sélectionnez-la_ puis cliquez sur l'icône ![infoicone.png](media/infoicone.png) ou bien utilisez l'un des raccourcis claviers pour accéder directement aux onglets suivants :
 - "**G**" (pour informations **G**énérales)
 - "**I**" (pour **I**nventaire)
 - "**P**" (pour **P**roduction)
 - "**R**" (pour **R**ecrutement)
 - "**B**" (pour **B**âtiments)
 - "**C**" (pour **C**raft)

![citytab](media/citytab.png)

## Population
Le plus important pour une ville est sa **population**. Elle croît, décroît, et représente les bras disponibles pour réaliser des **bâtiments**, de l'**artisanat**, ou être recrutés dans des **unités**.
### Croissance
#### Actuellement
La population évolue en fonction de la **nourriture disponible** et de l'**équilibre des ressources**. 

La croissance est calculée chaque TIC selon un modèle à deux régimes (croissance/décroissance) basé sur une **limite dynamique** déterminée par la production alimentaire et les stocks.

Le calcul :
1. Une marge de production est mise de côté (au plus 5, soit un dixième si la production dépasse 50) ; la production nette est la production moins cette marge, jamais négative.
2. Le confort = production nette × 500 (ce que peuvent nourrir les tranches de 500 habitants).
3. La consommation = au moins 1, soit la population divisée par la tranche de 500 habitants.
4. Le stock en tours = stock alimentaire ÷ consommation.
5. La confiance = stock en tours ÷ 288, bornée entre 0 et 2.
6. La limite brute = au moins 1 000 ou le confort, multiplié par la confiance.
7. Le plafond absolu = production × 500 + stock : la population ne peut pas dépasser ce plafond matérialisé par la production et les stocks.
8. La limite dynamique = le minimum entre (le maximum de la limite brute et du confort) et le plafond absolu.
9. **Anti-yoyo** : si l'écart entre la population et la limite dynamique est inférieur à 1 et que la population reste sous le plafond absolu, la croissance est nulle (pas d'oscillation autour de la limite).

**Décroissance** (si pop > limite) : la population est réduite d'au moins 1 habitant, soit de 1 % de l'excédent (pop - limite) arrondi.

**Croissance** (si pop ≤ limite) :
- Ratio de remplissage = population ÷ limite.
- Frein = racine carrée de (1 - ratio de remplissage).
- Potentiel = stock alimentaire × 1 % × frein, arrondi.
- Plafond biologique = population × 5 %, arrondi au supérieur.
- Potentiel plafonné à ce maximum biologique.
- Atterrissage en douceur : la croissance ne dépasse jamais la limite dynamique moins la population.
- Croissance finale = ce potentiel.

En cas de famine (manque de nourriture en stock), la ville perd **250** habitants par unité de nourriture manquante. Si la population tombe à 499 habitants ou moins, la ville est **abandonnée** et se transforme en unité de **colons**.

#### À faire
À terme, lier certains bâtiments et le terrain au moral ou à la santé des habitants, pour influencer la croissance de la population.

### Zone d'influence et de production
Les villes définissent l'influence et le territoire des joueurs. Une ville commence avec un territoire d'un rayon de **1** case et peut croître jusqu'à un rayon de **3**.
Le joueur "voit" tout ce qui est dans son territoire **+1 case** (zone claire sur l'image). Elle peut également recevoir les bonus de vue de terrain (**1 à 2**).
Le rayon augmente par paliers de population, définis par une progression quadratique : paliers à 6, 18, 36, 60, 90, 126, 168, 216 tranches de 500 habitants (formule : 3 × 500 × n × (n+1)).
- Rayon 1 : jusqu'à 3 000 hab. (500 × 6)
- Rayon 2 : jusqu'à 9 000 hab. (500 × 18)
- Rayon 3 : jusqu'à 18 000 hab. (500 × 36)
- (au-delà, toujours définis mais inatteignables : ×60, ×90, ×126, ×168, ×216)

Le rayon maximum d'une ville est fixé à **3** (paramètre de la règle du jeu).

### Ohé partisans, ouvriers et paysans…
La population représente une force de travail, par tranche de 500 habitants. Par défaut, ils sont affectés à l'**exploitation du terrain**. Lorsqu'on les retire de l'exploitation du terrain, ils deviennent disponibles pour autre chose, soit :
 - être **recrutés** dans une unité
 - être **affectés aux terrains**, comme par défaut
 - être **affectés à un bâtiment d'artisanat**, pour produire des ressources secondaires
 - être **affectés aux travaux du bâtiment**, pour créer des bâtiments
 - être **affectés à rien du tout**, et vivre leur meilleure vie au frais de la société

## Production
En général un terrain produit entre **1 et 3** unités de ressources d'un ou de plusieurs types. 
1 unité de nourriture nourrit 500 hab. sur 1 TIC. (soit la population divisée par 500, arrondie à l'inférieur, plus la consommation des recrues en cours de fabrication)

L'exploitation des cases se fait par **tranches** de 500 habitants : 1 travailleur par tranche (population ÷ 500, arrondi à l'inférieur).

Si le terrain a une _Source_ spéciale, il produit **en plus** de sa production normale, la production spéciale. Ces _Sources_ ont un stock de ressource qui s'épuise à la production (Cf. [Ressources](Ressources.md)).

## Recrutement
Le recrutement se fait via une file d'attente. Chaque unité a un coût en ressources et en population. La ville produit les unités dans l'ordre de la file, automatiquement, tant que les ressources sont disponibles. Si les ressources manquent pour l'unité en tête de file, elle passe à la suivante et remet celle-ci en fin de file.

**Règle de spawn des colons** : Le jeu ne génère un colon automatiquement que si le joueur n'a **aucune ville ET aucun colon** sur la carte.

**Temps de création des colons** : La durée de fabrication d'un colon augmente avec la population totale du royaume du joueur.

### Colon en ville (à implémenter)
Permettre à un colon de s'installer dans une ville existante, ajoutant sa population à celle de la ville au lieu de fonder une nouvelle ville.

## Bâtiments
Un bâtiment est créé dans une ville, à l'aide de ressources plus ou moins importantes et pendant plus ou moins de temps. 
Le calcul de base est "total des ressources additionnées = NB de TIC".
Chaque bâtiment construit apporte des points de "progression" qui débloquent des bâtiments plus avancés.
La ville a une **capacité de travail** limitée : 1 travailleur par tranche de 500 habitants (population ÷ 500, arrondi à l'inférieur). La construction d'un bâtiment emploie des **bâtisseurs** (builders) ; on ne peut pas affecter plus de travailleurs que la capacité totale, ce qui bride le nombre de constructions simultanées. Le niveau de la ville (population ÷ 1 000, arrondi à l'inférieur) débloque des bâtiments avancés.
Donc une ville peut à la fois tout faire, et en même temps non, car elle ne peut pas faire n'importe quel bâtiment : cela dépend de ce qui a été fait par le passé.
Les arbres de bâtiments sont définissables dans les règles du jeu et peuvent donc être différents d'un serveur à l'autre.

### Points de Culture (à implémenter)
Les habitants sans affectation (oisifs) génèrent des **points de culture**. Tous les 100 points, un point de culture est gagné, permettant de débloquer des progrès avancés.

## Inventaire
Au départ, il est de **16** slots (taille de base de l'inventaire de ville), et il s'agrandit avec les bâtiments d'entrepôts : **32** (entrepôt 1), **48** (entrepôt 2), **64** (entrepôt 3).

## Garnison
Les unités militaires présentes dans une ville la défendent automatiquement en cas d'attaque. Les bâtiments de fortification ajoutent un bonus défensif cumulé aux combats de défense : +1 (fortification 1), +1 (fortification 2), +2 (fortification 3), soit au maximum **+4**.

## Bâtiments d'espionnage
- **Maison des Murmures** : Permet de recruter des espions (unité espion)

## Mécaniques particulières
- Une ville placée sur un terrain aquatique meurt
- Lorsqu'une ville est capturée, elle change de propriétaire et transfère tous les territoires de sa zone d'influence
- Le compteur de renommage de la ville est réinitialisé après une conquête




