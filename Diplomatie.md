# Game Design Document : Système de Diplomatie
_________
## 1. Vue d'ensemble
Le système de diplomatie régit les interactions politiques entre joueurs : déplacements des unités, contrôle territorial, accès aux ressources et coopération militaire ou économique.

Le monde est **non arbitré** :
- aucune protection automatique,
- aucune correction d'abus,
- la régulation est exclusivement sociale et stratégique.
- La **seule** protection est celle des débutants (newbie), de **14 jours = 2 semaines** (1 209 600 secondes = 4 032 tours, configurable)

La diplomatie repose sur **cinq états relationnels**, progressifs, allant de la destruction totale à la coopération maximale. Chaque paire de joueurs possède une relation stockée (état + droits + propositions) via `diplomacyTurn()`, exécutée en **première phase de chaque TIC** pour garantir que toute paire a une relation avant la résolution des mouvements.

## 2. États Diplomatiques

### A. GUERRE (War)

Conflit ouvert visant la destruction ou l'annexion de l'adversaire. **Déclaration unilatérale** (`DECLARE_WAR`, acceptée sur NEUTRAL/PAISIBLE/ALLIÉ/HOSTILE ; refusée si déjà en guerre).

- **Combat** : attaques automatiques à vue, conquête active des territoires (voir ZoC).
- **Zones de contrôle** : seules les relations **WAR et HOSTILE** font projeter une ZoC entre les deux camps ; blocage des déplacements et de l'exploitation ennemie.
- **Call to Arms** : la déclaration de guerre notifie les alliés directs des deux belligérants. Un allié pas encore en guerre reçoit un appel aux armes et un délai de **288 tours** pour déclarer la guerre à son tour ; à expiration du délai, l'alliance est **automatiquement dissoute** (retour en PAISIBLE + FRIENDSHIP).

### B. HOSTILE (Hostile)

État de tension extrême et de guerre froide active : incursion en territoire ennemi sans combat automatique, pillage interdit ?, pas de conquête. Atteint par déclaration (`DECLARE_HOSTILITY`), généré par le système (violation de territoire, armistice), ou post-armistice.

- **Incursion** : franchissement des frontières autorisé, les unités peuvent entrer sur le territoire adverse.
- **Pas de capture de territoire**, pas de combat automatique sur rencontre (les deux camps doivent être en relation ouverte : voir droit d'accès).
- Hors ZoC pour la projection (WAR et HOSTILE projettent des ZoC entre eux).

### C. NEUTRE (Neutral) : État par défaut

- **Frontières verrouillées** : aucune entrée sur le territoire adverse sans droit (PASSAGE ou entrée accordée).
- **Transition** : nécessite une action diplomatique explicite (proposition ou déclaration).
- Chaque paire de joueurs reçoit sa relation NEUTRE à la création (première phase de TIC), et l'état peut évoluer via les propositions.

### D. PAISIBLE (Peaceful)

État de coopération négociée, basé sur des droits atomiques. Une relation PAISIBLE **détient toujours au moins un droit** ; révoquer le dernier droit la fait retomber en **NEUTRE**.

Les droits disponibles (sur NEUTRE/PAISIBLE ; TRADE, MAP_SHARE, VISION et ENTRY_ACCESS peuvent aussi être proposés sur ALLIÉ) :
- **FRIENDSHIP** : accord de principe sans conséquence de gameplay ; socle conservé quand l'alliance est rompue.
- **PASSAGE** : les unités du bénéficiaire entrent sur le territoire du concédant, traversent ses cases de terrain et peuvent partager une case avec ses unités. Les cases de ville requièrent en plus ENTRY_ACCESS.
- **TRADE** : les unités capables de commercer entrent sur le territoire pour atteindre une case adjacente à un marché et y échanger. Pas d'entrée sur les cases de ville.
- **ENTRY_ACCESS** : entrée sur les cases de ville (y compris occupées) du concédant ; droit de cohabitation hors ville ; négociable et révocable séparément.
- **MAP_SHARE** : partage de la carte découverte en lecture directe, tant que la relation dure.
- **VISION** : partage de la vision en direct (unités et villes du partenaire visibles). Les unités invisibles (espions infiltrés) ne sont pas propagées.

Une relation **PASSAGE ou TRADE seule** ne donne pas accès aux cases de ville ; le passage d'un droit sans droit d'entrée sur une case de ville est refusé (`BANNED_CITY`). PAISIBLE ne procure aucune protection militaire implicite.

### E. ALLIÉ (Ally)

Niveau maximal de coopération et seule protection structurelle. **Requiert d'abord PAISIBLE** ; les deux joueurs acceptent une proposition d'Alliance.

- **PASSAGE automatique** : l'Alliance accorde d'office le droit de passage entre alliés.
- **Guerre simultanée** : à la formation, **toutes les guerres** existantes d'A contre des joueurs (et réciproquement) sont **copiées** sur l'autre allié (guerre partagée, `copyExistingWarsOnAlliance`). Un conflit avec un ALLIÉ existant bloque l'alliance ; face à NEUTRE/PAISIBLE/HOSTILE la guerre écrase l'ancienne relation.
- **Call to Arms** : toute nouvelle guerre déclarée déclenche l'appel aux armes des alliés (288 tours) ; une alliance brisée manuellement annule les appels en attente.
- **Communication** : canal de chat privé commun (comme PAISIBLE), notification de tous les changements de statut des alliés.
- **Soutien logistique** : transferts de ressources et dons d'unités (voir commerce, droit TRADE).
- **Rupture** (`BREAK_ALLIANCE`) : retour en **PAISIBLE**, révocation de PASSAGE/TRADE/ENTRY_ACCESS/MAP_SHARE/VISION, conservation de **FRIENDSHIP** ; les guerres en cours ne sont jamais annulées.

## 3. Actions et Commandes Diplomatiques

### Actions Unilatérales

- **DECLARE_WAR** : déclarer la GUERRE (refusée si déjà en guerre, `__DIPLOMACY_CONFLICT__`). Notifie l'ennemi et ses alliés (Call to Arms).
- **DECLARE_HOSTILITY** : devenir HOSTILE (accepté sur NEUTRE/PAISIBLE/ALLIÉ).
- **BREAK_ALLIANCE** : rompre une ALLIANCE (retour PAISIBLE + FRIENDSHIP, révocation des droits).
- **END_AGREEMENTS** : mettre fin à un ou des droits ; si aucun droit ne reste, la relation retombe en **NEUTRE**.
- Offrir/Révoquer des droits :
  - FRIENDSHIP, PASSAGE, TRADE, ENTRY_ACCESS, MAP_SHARE, VISION (`END_AGREEMENTS`).

### Accords Mutuels (Propositions, validation requise)

Toute proposition passe par `pending_proposal` et ne prend effet qu'après **acceptation** (une seule proposition en attente par relation ; la paire doit être la même dans les deux sens pour consensus immédiat). Types supportés :

- **ARMISTICE** (armistice) :
  transition **GUERRE → HOSTILE**, arrêt instantané des combats, plus de conquête possible.
  Génère en plus un **ultimatum** pour les alliés des deux camps encore en guerre avec l'ennemi : **288 tours** pour quitter l'alliance, sinon l'armistice est signé pour eux (WAR → HOSTILE) automatiquement. L'ultimatum lie l'allié jusqu'à son départ, sa propre paix avec l'ennemi, ou le retour en guerre du principal. L'acceptation annule aussi les Call to Arms correspondants.
- **PEACE_TREATY** (traité de paix) :
  transition **HOSTILE → NEUTRE** ; les frontières redeviennent verrouillées. Strictement bilatéral, ne se propage jamais.
- **DEAL** (accord de droits) :
  accorde un droit (FRIENDSHIP, PASSAGE, TRADE, ENTRY_ACCESS, MAP_SHARE, VISION). Si la relation est NEUTRE et reçoit son premier droit, elle passe en **PAISIBLE**. Révoquer le dernier droit la fait retomber en NEUTRE.
- **ALLIANCE** :
  requiert une relation **PAISIBLE** ; l'accord passe en **ALLIÉ** (+ PASSAGE, copie des guerres en cours). Face à une incompatibilité (allié déjà en guerre avec l'autre camp), la proposition est refusée.

Chaque action vérifie une **empreinte diplomatique** (fingerprint) avant d'être appliquée : l'état client doit correspondre à l'état serveur au moment de l'action, sans quoi la mutation est refusée avec `__DIPLOMACY_CONFLICT__` (aucune sauvegarde, aucun mail).

## 4. Sortie de Guerre : Le Traité de Paix

La guerre ne se termine jamais unilatéralement  
(sauf destruction totale).

### 4.1. Demande d'Armistice (`ARMISTICE`)
Accord mutuel (proposition sur une relation **WAR**).
- **Transition immédiate** : GUERRE → HOSTILE.
- **Conséquence** :
  arrêt instantané des combats et des conquêtes.
- **Évacuation** :
  les troupes peuvent se retirer, ou rester en incursion pour maintenir la pression (HOSTILE autorise l'incursion).
- **Ultimatum aux alliés** : chaque allié encore en guerre avec l'ennemi a **288 tours** pour quitter l'alliance, sinon l'armistice est signé pour lui (WAR → HOSTILE). L'ultimatum se résout pendant `diplomacyTurn()`, il survit aux changements de statut ultérieurs des deux signataires (y compris un traité de paix).

### 4.2. Traité de Paix Définitif (`PEACE_TREATY`)
Accord mutuel (proposition sur une relation **HOSTILE**).
- **Transition** : HOSTILE → NEUTRE.
- **Nettoyage territorial** :
  les unités qui occupaient le territoire adverse perdent leur droit d'incursion : une unité présente sur un terrain ennemi sans droit de passage valide est corrigée ou renvoyée (checks de sécurité de fin de tour).
  Les frontières redeviennent strictement verrouillées.

### 4.3. Reddition (Capitulation)
**CECI N'EST PAS CLAIR ET PAS ENCORE IMPLEMENTE, A REVOIR !!**
Action unilatérale (non implémentée).
- Le joueur cède tous ses territoires contestés
  (ceux sans troupes ni villes).
- **Transition immédiate** : GUERRE → HOSTILE.
- Permet la réorganisation des frontières et des forces.

## 5. Diplomatie PNJ
Le joueur système (id `0`, barbares) a une diplomatie automatique, gérée par `diplomacyTurn()` :
- **NEUTRE** avec les joueurs sous protection débutant (newbie)
- **GUERRE** avec les joueurs établis (protection expirée)

La perte de la protection débutant applique la transition **WAR** immédiatement (expiration naturelle, ou déclaration volontaire de guerre/hostilité). Les relations PNJ sont ignorées par la compatibilité d'alliances, la copie de guerres, le Call to Arms, les ultimatums d'armistice et les notifications.

## 6. Missi Dominici (implémenté)
Unités diplomatiques spéciales (unité `missidominici`, vitesse 1) capables d'**acheter des unités adverses contre de l'or**. Implémenté via l'ordre **PURSUEBRIBE** : le missi dominici **poursuit une unité adverse** (même case), dans une relation **WAR ou HOSTILE**.

Le coût se calcule à partir des coûts de fabrication de l'unité cible :
`total = Σ (coût / stack) × 500 × facteur[rareté]`, où les facteurs de rareté (ressources r0→r4) valent **30 / 75 / 150 / 300 / 50000**.
Une **réduction** s'applique selon la morale dégradée de la cible : `min(25, (100 - moral) / 4)` %.
Les structures (forts, tours, camps) n'ont pas de coût d'unité : la facture est portée par l'unité qui les a construites. Mécanisme de corruption militaire par la diplomatie plutôt que par la force.

## 7. Scénarios de Référence

### Scénario : Désescalade

- **Guerre** :
  le joueur A envahit le joueur B, les villes tombent.
- **Armistice** :
  B demande un cessez-le-feu (proposition **ARMISTICE**), A accepte → **HOSTILE**.
  Les alliés des deux camps encore en guerre ont 288 tours pour quitter l'alliance (ultimatum), sinon l'armistice est signé pour eux.
- **Hostile** :
  les combats cessent,
  les unités de A restent en incursion,
  plus aucune conquête possible.
- **Paix** :
  B offre une ressource rare contre un accord de droits (**DEAL**, ex. TRADE ou VISION). Si A cède et que la relation passe PAISIBLE quand un droit est accordé, puis les deux signent un traité de paix (**PEACE_TREATY**) pour repasser **NEUTRE**.
- **Neutre** :
  A accepte,
  ses unités perdent leur droit d'incursion : les unités encore sur le territoire de B sans droit de passage sont corrigées en fin de tour,
  les frontières se verrouillent.