# Tour de jeu
____

## Cycles de Jeu
Le jeu fonctionne avec un **TIC** (Tour par Intervalle Constant) de **5 minutes** (300 secondes). Chaque tour, le serveur traite l'ensemble des ordres en attente et met à jour l'état du monde.

**Le concept de trêve nocturne n'est pas (encore) implémentée car les joueurs viennent "de trop de fuseaux horaires* ATM*

## Timing
- **1 TIC = 5 minutes IRL = 1 heure en jeu**
- **288 TICs par jour IRL**
- **1 jour IRL = 8 jours en jeu**
- **3 mois IRL = ~2 ans de vie en jeu**

## Principe
Le principe des tours de jeu est un classique des anciens MMORTS web, le **_TIC_**. Tout les joueurs jouent en même temps, donnent des ordres à leur unités ou leurs villes, et à chaque **_TIC_** le serveur calcule tout ou partie de ces ordres et modifie le monde de jeu. Pendant la durée de cette **_résolution_** le monde est verrouillé et aucun ordre nouveau n'est pris en compte (même si l'interface permet d'en ajouter de nouveau pour la suite).
**Pour faciliter tout le système de jeu, il faut trouver moyen de rendre toute action dans l'interface comme un "ordre" soumis au TIC.**. Même les actions "évidentes" comme renommer une ville ou décharger quelque chose de l'inventaire.

## Ordre d'action
Le pipeline de résolution d'un TIC suit l'ordre du `turn_manager` (`playTurn`) :

 0. **Verrouillage** : le serveur verrouille les connexions et stabilise l'état (les sauvegardes web en cours attendent la fin du tour)
 1. **Nettoyage et chargement** : les collections (joueurs, terrains, sources, villes, unités, loots, ordres, inventaires, diplomatie) sont purgées puis rechargées depuis la base
 2. **Diplomatie** (`diplomacyTurn`) : création des relations manquantes, application des propositions arrivées à terme
 3. **Usure des sources** (`sourceWear`) : une source exploitée perd 1 volume, une source vierge ne s'use pas
 4. **Tour des villes** (`cityTurn`) :
    - exploitation du terrain par les travailleurs (production)
    - fabrication d'objets (artisanat)
    - avancement des constructions (bâtiments en cours)
    - recrutement (file de recrutement)
    - consommation de nourriture (entretien de la population, famine)
    - croissance si ressources et nourriture disponibles
    - vérification du niveau et extension du territoire
    - contre-espionnage : détection passive des espions infiltrés
 5. **Tour des unités** (`unitTurn`) :
    - moral : les unités sur un terrain sans production de nourriture (désert, banquise…) perdent 1 pt (/100) ; 0 = destruction
    - les unités en garnison dans une ville amie récupèrent 1 pt de moral gratuitement
    - autres unités : 1 nourriture consommée = 1 pt de moral récupéré
 6. **Décrément des ordres** (`turnOrderDecrease`) : les délais des ordres en cours diminuent
 7. **Exécution des ordres** (`turnOrderExecute`) : les unités bougent, combattent, attaquent, ramassent, construisent. Les ordres bloqués (case occupée) sont repoussés en fin de pile et **réessayés** tant que la situation progresse. Si deux unités s'attaquent mutuellement, un seul combat a lieu : l'unité ayant le score "Moral (1 à 100) + 1D50" a l'initiative
 8. **Report** (`turnOrderPostponeFallback`) : les ordres encore bloqués sont reportés au tour suivant
 9. **Vérifications de sécurité** (`unitSafetyChecks`) : les unités en position invalide (territoire ennemi sans passage, espion infiltré hors ville étrangère…) sont corrigées ou annulées
 10. **Joueurs** (`playerTurn`) : gestion des joueurs inactifs (abandon/défaite)
 11. **Quêtes** (`questCheck`) : vérification des objectifs de quêtes
 12. **Barbares** (`npcTurn`) : les IA jouent leur tour (déplacement, attaque, conversion, recrutement)
 13. **Dégradation des loots** (`lootWear`) : -1 volume/tour par item donné au Marchand Magique ; le loot coulé en océan disparaît
 14. **Commerce** (`tradeTurn`) : échanges entre joueurs et marchés (Marchand Magique)
 15. **Sources** : nettoyage des sources devenues illégales, puis génération de nouvelles sources sur la map
 16. **Évolution du monde** (`worldEvolution`) : les terrains changent (drift naturel, usure des routes/irrigations, reconquête des territoires)
 17. **Purge des messages** : suppression des anciens logs et messages
 18. **Dévotion et rangs** : évaluation de la dévotion (fenêtres périodiques), mise à jour des rangs des voies et classements
 19. **Sauvegarde** (`saveAll`) : tout l'état du monde est persisté
 20. **Rang** : envoi des ultimatums diplomatiques arrivés à terme, écriture des snapshots de classement
 21. **Déverrouillage** : le serveur est déverrouillé, les nouveaux ordres sont acceptés pour le tour suivant
 22. **Finalisation** : publication des slots de départ libres, purge des vieux snapshots de classement

> **Note** : La pénalité pour unités loin de leur ville d'attache a été abandonnée pour le moment. La trêve nocturne (le concept n'est pas mis en œuvre car les joueurs viennent "de trop de fuseaux horaires *) n'est pas implémentée.

## Echelle de temps/distance
Après plusieurs calculs et recherches voici la base de l'échelle :
 - Avec **1 TIC / 5 min**, il y a **288** TICs par jour.
 - Bien noter que les joueurs on un empant de gameplay de plutôt **8h** = **96 TICs**
 - **1 TIC vaut 1 heure** pour le jeu
 - Donc, une journée IRL vaut **8 jours** dans le jeu (192 TICs/24)
 - **3 mois IRL** font **25.920** TICS, soit **2 ans de vie** dans le jeu.

| Durée d’un TIC  | 5 tours | 10 tours | 20 tours | 50 tours | 100 tours |
| --------------- | ------- | -------- | -------- | -------- | --------- |
| 60 sec (1 min)  | 5 min   | 10 min   | 20 min   | 50 min   | 1h40      |
| 120 sec (2 min) | 10 min  | 20 min   | 40 min   | 1h40     | 3h20      |
| 240 sec (4 min) | 20 min  | 40 min   | 1h20     | 3h20     | 6h40      |
| 300 sec (5 min) | 25 min  | 50 min   | 1h40     | 4h10     | 8h20      |

