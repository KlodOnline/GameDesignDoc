# Commerce
_______
## État actuel
L'échange de ressources entre entités sur la **même case** est implémenté (unités ↔ unités, unités ↔ villes, unités ↔ loot). Le système de marché avec PNJ marchand (MagicTrader) est **implémenté** (achat à `/10`, vente à `x10`). Le commerce entre joueurs via les marchés est **implémenté** via l'ordre `TradeOrder` : il requiert une unité civile capable de commercer adjacent à la ville, le droit diplomatique **TRADE** si le joueur ne possède pas la ville, et utilise les slots PJ des bâtiments de marché (paiement en pièces via la purse CC/SC/GC ou en troc/barter).

## Échange local
Une unité peut transférer des objets avec une autre unité, une ville ou un loot présent sur la même case.  
L'échange vérifie uniquement :
- que la cible a de la place
- qu'elle appartient au même joueur ou à aucun joueur (loot)

**Note** : Si un échange est tenté avec un joueur non-allié/non-amical, le jeu doit afficher clairement que l'action est impossible.

## Principe
 - Le commerce ne doit pas casser le côté **logistique** de Klod Online. Il faut transporter des ressources !
 - La monnaie doit être très utile au commerce et devenir un outil de référence sans être excessivement rigide.
 - Les joueurs doivent être plus que **neutres** pour commercer : un **accord commercial** doit être signé. Concrètement, la relation diplomatique doit accorder le droit **TRADE** (ou le joueur doit posséder la ville) ; le commerce entre joueurs est implémenté via `TradeOrder` (marchés, slots PJ, purse et troc).

## Bâtiments
 - Marché (Marketplace) :
	 - 1 slot PNJ Magique
	 - 2 slots PJ d'achat ou de vente
 - Marché Moyen (Medium Market)
	 - 2 slots PNJ Magique
	 - 4 slots PJ d'achat ou de vente
 - Grand Marché (Big Market)
	 - 3 slots PNJ Magique
	 - 8 slots PJ d'achat ou de vente

Chaque slot est paramétrable en achat ou en vente, PNJ comme PJ.
Chaque slot PJ permet de programmer des échanges contre 1 ressource en troc ou un prix en argent, paramétrable pour ce slot.

Les slots "PNJ magique" (Marchand de la ville) ne sont connus que du joueur (et des espions). Il peut acheter ou vendre n'importe quelle ressource. Il convertit automatiquement une ressource en argent. 
Le PNJ "magique" propose des prix voleurs : il achète pour `/10` de la valeur de base et vend pour `x10` la valeur de base.

## Monnaie
 - Les joueurs peuvent créer des pièces de cuivre (CC), d'argent (SC), ou d'or (GC) via le bâtiment Hôtel de la Monnaie (Mint). Les coffres (purse) sont stockés directement dans les données JSON des entités (`purse_cc`).
 - Le ratio est :
 	 - 1 Pièce d'Or (PO/GC) = 10 Pièces d'Argent (PA/SC) = 2 500 Pièces de Cuivre (PC/CC).
 	 - 1 Pièce d'Argent (PA/SC) = 250 Pièces de Cuivre (PC/CC).

> **Confirmé** : ratio 1 GC = 2 500 CC, 1 SC = 250 CC.

## Valeur d'une ressource par rareté
La valeur de base d'une unité de ressource est ancrée sur la monnaie, selon sa rareté (`MagicTrader::rarityValue`) :
- Rareté 0 – communes : 0,1 CC (nourriture, bois, pierre)
- Rareté 1 – vert (peu communes) : 1 CC
- Rareté 2 – bleu (rares) : 1 SC = 250 CC
- Rareté 3 – violet (très rares) : 1 GC = 2 500 CC
- Rareté 4 – orange (légendaires) : 10 GC = 25 000 CC

Le PNJ magique applique sa marge sur cette valeur de base : il achète pour `/10` et vend pour `x10`.
