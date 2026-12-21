



















#### Systeme implemente (verifie contre common/includes/devotion_manager.php)

> Statut : sections 1 a 6 = systeme reellement en jeu (classe `DevotionManager`, evaluation via `devotion_manager.php`). Les sections "Deepseek", "Gemini" et "Jauge de Ferveur" plus bas sont des alternatives de conception non retenues.

## 1. Deux classements, deux finalités

|Classement|Portée|Public ?|Résultat|
|---|---|---|---|
|**Classement de compétition**|Un par déité (Kael, Erya, Toran)|Non, interne|Attribue les **titres** quotidiens|
|**Classement général de dévotion**|Un seul, tous les champions confondus|Oui, onglet Dévotion|Affiche les **points cumulés**|

Le premier sert à calculer le second. Ce n'est pas le même objet.

## 2. Le scoring brut : 6 métriques

Chaque déité est jugée sur deux objectifs, plus une métrique de départage :

|Déité|Objectif A|Objectif B|Départage|
|---|---|---|---|
|**Kael**|Unités de combat (`Unit::isMilitary()`, + bonus fortifications actives : fortification1/2 = +1, fortification3 = +2)|Territoire (cases possédées + cases de ZoC uniques des unités, `metricTerritory`)|Territoire|
|**Erya**|Prestige de l'empire (index géométrique total × moyenne, `metricPrestige`)|Développement = routes + irrigation + population (`metricDevelopment`)|Prestige|
|**Toran**|Richesse = bourses + inventaires valorisés au prix de vente NPC (`metricWealth`)|Territoire visible (union des disques de vision des acteurs possédés)|Richesse|

## 3. Classement de compétition par déité

Pour chaque déité, indépendamment :

1. On rassemble les champions éligibles.
2. On calcule les deux métriques une fois par champion.
3. On classe chaque objectif **par ordre décroissant** avec un classement competition : des valeurs égales partagent le même rang, et le groupe suivant saute d'autant de positions que la taille du groupe de égalité.
4. On additionne les deux rangs : **le combiné le plus bas gagne**.
5. On trie par combiné croissant, puis par métrique de domaine décroissante.
6. On assigne des **positions partagées** sur le couple `(combiné, domaine)` : à égalité, les joueurs sont **ex aequo** et prennent la même position.
7. On déduit les paliers de la position partagée.

Aucun identifiant joueur n'intervient dans l'ordre, contrairement au classement général.

**Exemple (Kael, 3 champions) :**

|Joueur|Unités|Territoire|Rang unités|Rang territoire|Combiné|Position|
|---|---|---|---|---|---|---|
|A|10|20|1|1|2|1|
|B|10|20|1|1|2|1 (ex aequo)|
|C|5|5|3|3|6|3 (le rang 2 est sauté)|

## 4. Des positions aux paliers, puis aux points

Les paliers sont **cumulatifs**. Pour un pool de `N` champions, le seuil d'un palier est `max(1, ceil(N * pourcentage / 100))`, plafonné à `N` :

|Palier|Seuil|Titre Kael|
|---|---|---|
|1|Position 1 uniquement|Le Fléau de Kael|
|2|Top 5 %|Grand Stratège de Kael|
|3|Top 10 %|Élite de Kael|
|4|Top 20 %|Vétéran de Kael|
|5|Top 40 %|Aspirant de Kael|

Un joueur détient **tous** les paliers dont le seuil inclut sa position. Chaque palier détenu donne **1 point par jour**. Le delta quotidien = nombre total de paliers détenus sur toutes les déités (max 5 par déité, 15 au total).

Points par position et taille de pool :

|Champions|Pos. 1|Pos. 2|Pos. 3-5|Pos. 6-10|Pos. 11-20|Pos. 21-40|Pos. 41+|
|---|---|---|---|---|---|---|---|
|1|5|-|-|-|-|-|-|
|2|5|0|-|-|-|-|-|
|3|5|1|0|-|-|-|-|
|10|5|2|1|0|-|-|-|
|100|5|4|3|2|1|0|0|

Conséquence assumée de l'ex aequo : un groupe à égalité qui franchit un seuil reçoit les mêmes paliers, donc les mêmes points, même si le nombre de détenteurs dépasse le pourcentage nominal.

## 5. Le classement général (ce que voit le joueur)

- Valeur affichée = `devotion_points`, cumulés et jamais remis à zéro en jeu.
- Le calculateur standard lit uniquement ce champ ; il ignore le bundle grounds/cities/units préchargé.
- **Tous** les joueurs rankables apparaissent, y compris ceux à 0 point (affiché `0.0`).
- Les égalités sont départagées par la clé du joueur (`meta_id`) dans le classement général, ce qui inverse la règle du classement par déité.
- Pipeline classique : une ligne de snapshot par tour dans `ranking_snapshots`, dernière valeur via `GET_RANKING`, historique via `GET_RANKING_HISTORY`.
- Table inchangée : Rang, Joueur, Points. Aucune colonne ni suffixe de déité.
- Visible dans l'**onglet Dévotion du panneau Classement** ; les titres et séries sont visibles dans l'**onglet Divinités du panneau Quêtes**.

## 6. Cadence, idempotence, permanence

- Évaluation **une fois par date UTC**, en fin de tour.
- Deux garde-fous : marqueur global `status.json.last_devotion_date` et date par joueur `devotion_last_evaluation_date`. Un joueur déjà évalué aujourd'hui est ignoré entièrement, même si la board a changé.
- Les jours manqués ne sont pas rattrapés.
- **Usure par fenêtre** : une fois par fenêtre d'évaluation, le stock positif de chaque joueur rankable perd `floor(1 %)` (`WEAR_PERCENT = 1`). Sous 100 points, `floor(1 %) = 0` : les petits stocks sont épargnés. La perte de titre ou un delta négatif ne retirent rien d'autre. Toute l'usure est journalisée (`Devotion wear: N players, X points worn`).
- **Malus d'abandon de déité** : retirer une déité (request `set_deity.php`) purge ses titres, abandonne ses quêtes et applique un malus de 30 % sur le stock de dévotion restant (`applyDevotionMalusPercent(30)`).
- Seul un script admin `reset_devotion.php` est prévu pour effacer l'état (cité dans `docs/plans/PLAN-JSONDATA-OPTIMIZE.md` et `PLAN-FINAL-PVP-QUESTS.md`) : il n'existe pas encore dans le code.
- La série de jours est un affichage, pas un bonus de points. Aucun token faveur, aucune notification, aucun cycle.
- En complément du titre quotidien, la file de récompenses de quêtes peut ajouter des points bonus au stock (`addDevotionBonusPoints`).

**En une ligne** : métriques de board → rangs par déité → combiné + départage → positions partagées → paliers cumulatifs → 1 point par palier et par jour → total cumulé affiché dans le classement Dévotion.




______________________

#### Deepseek
activité(j)  = min( métrique_jour(j) / médiane_jour(divinité) , 2.0 )
difficulté(j) = min( métrique_jour(j) / médiane_jour(divinité) , 2.0 )   // ou médiane du décile en V1
points(j)    = Base × (1 + activité(j)) × (1 + difficulté(j))

#### Gemini
$$\text{Points du jour} = \text{Base de Rang} \times \text{Multiplicateur d'Activité}$$

**Comment gagner des points de dévotion ?**
- **+10 automatiques** si tu as joué aujourd'hui (participation).  
- **+0 à +45** selon ton effort par rapport aux autres joueurs de ta divinité (tu es récompensé si tu fais plus qu'eux).
- **+0 à +45** selon ta progression par rapport à ton niveau (tu es récompensé si tu progresses plus vite que les joueurs de ton niveau).
- **Ton rang ne te donne aucun point passif.** Être 1er ne te rapporte rien si tu ne joues pas.

**Ton score de dévotion : 73** (▲ +5 par rapport à hier)
- Tu as fait **plus d'efforts** que hier → +3
- Ton **niveau a augmenté**, donc l'effort relatif compte plus → +2

- Clic 1 : je vois ma note sur 100 + mon delta.
- Clic 2 : je vois la décomposition en 3 lignes (participation / effort vs autres / effort vs niveau).
- Clic 3 : je vois la carte de référence ("comment gagner des points").

**Concrètement, pour Kael (unités de combat) :**
- Tu as entraîné 600 unités aujourd'hui.
- La **médiane** des disciples de Kael a entraîné 300 unités aujourd'hui.
- Ton ratio = 600 / 300 = **2.0** → plafonné à 2.0.
- Tu es **au-dessus de la médiane** → tu touches le maximum de la brique : **+45**.

Si tu avais entraîné 150 unités (ratio 0.5) → tu touches **+22** (la moitié).  
Si tu n'as rien entraîné (ratio 0) → **+0**.

→ **La brique Effort mesure "as-tu fait plus que les autres disciples de ton dieu aujourd'hui ?"** C'est ça, le "+0 à +45".

 - Brique 1 — Participation : +10 automatique
 - Brique 2 — Effort : +0 à +45 selon ton activité vs les autres disciples du dieu
 - Brique 3 — Progression : +0 à +45 selon ta progression vs ton propre niveau











********

### 1. Remplace les maths par une **Jauge de Ferveur** à 3 états

Au lieu d'un multiplicateur de 0.0 à 2.0, le joueur voit simplement son **Gain du jour** (ex. `50 pts` parce qu'il est 1er) et un statut visuel sur sa jauge quotidienne :

- **Dieu indifférent (0 % — Gris) :** Tu n'as pas progressé aujourd'hui. Récompense du jour : **0 pt**. _(Tooltip : « Kael attend une conquête ou un recrutement aujourd'hui pour bénir votre rang. »)_
    
- **Dieu satisfait (100 % — Doré) :** Tu as atteint ton objectif d'activité du jour. Récompense du jour : **100 % de ta prime de rang (50 pts)**.
    
- **Dieu exalté (150 % — Enflammé) :** Tu as explosé ton quota aujourd'hui. Récompense du jour : **150 % de ta prime (75 pts)**.