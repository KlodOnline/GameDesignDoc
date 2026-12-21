# Quêtes pour Débutants (Onboarding)

## État actuel
Le système de quêtes d'introduction est **implémenté** : c'est la chaîne **welcome** du système de quêtes (11 quêtes dans `quests.xml`). Elle est disponible dès le début du jeu et guide le joueur de la fondation de sa première ville jusqu'au premier camp de récolte. Le choix de la divinité vient après, en fin de chaîne narrative (fallen_celestial).

## Concept
Les quêtes pour débutants servent à familiariser les nouveaux joueurs avec les mécaniques de base de Klod Online :
- Déplacement et utilisation des unités de départ (settler + scout)
- Fondation de la première ville via MOVE_FOUND_CITY
- Gestion de la ville (population, workers, production de ressources)
- Construction de bâtiments et arbre de points (requisitePoints)
- Craft dans les ateliers (primitiveworkshop)
- Recrutement et déploiement d'unités (reaper, militia)
- Collecte de ressources automatisée via les camps de récolteurs
- Exploration de la carte avec l'éclaireur (scout)
- Premiers combats contre les barbares
- Choix de la divinité tutélaire

Ces quêtes sont obligatoires et guident le joueur à travers les premières étapes essentielles du jeu. Chaque quête réussie récompense le joueur avec des ressources de base et prépare le terrain pour le choix de la divinité.

## Structure
Les quêtes pour débutants suivent la chaîne **welcome** du système de quêtes (`quests.xml`, catégorie `welcome`). Ce n'est pas une ligne stricte de 26 étapes : c'est un arbre de déblocages (chaque quête s'ouvre quand la précédente est réclamée). Le parcours pédagogique complet s'appuie sur les mécaniques réelles du jeu accessibles dès le début.

### Mécaniques de départ (vérifiées via le code)
- Le joueur commence avec **1 settler (id=0, 3000 food en inventaire)** + **1 scout_cavalry** (fov=2)
- Ordres settler : MOVE, EXCHANGE, **MOVE_FOUND_CITY**, EMBARK, DISBAND : **ne peut PAS collecter de ressources**
- Ordres scout_cavalry : MOVE, EXCHANGE, EMBARK, DISBAND : **ne peut PAS collecter de ressources** (pas de MOVE_MORPH)
- Le scout_cavalry a fov=2 et move=1 ; le scout classique (id=3, recruté au rangershall) a fov=2, move=2 et peut MOVE_MORPH en tower (fov=3, def=1, statique)
- Aucune ville au démarrage : le settler doit utiliser MOVE_FOUND_CITY
- Fondation de la première ville : consomme le settler, transfère son inventaire (3000 food) à la ville
- Après fondation : ville pop=1000, 2 workers auto-affectés à la nourriture via `cityGetJoblessToWork($city, 2)`
- Garantie terrain : ≥3 cases food≥2, ≥1 case bois>0, ≥1 case pierre>0
- Pour obtenir bois/pierre : réaffecter manuellement les workers de la ville (food → wood → stone via `assignWorkerToGround`)
- La ville n'a aucune ressource en inventaire au démarrage (hormis food transférée du settler)

### Liste des quêtes de la chaîne welcome (implémentée, quests.xml)

#### Fondation et exploration

- **first_city** (id 0) : Fondation de la première ville
  - Objectif : avoir **1 ville** (`has_city`)
  - Récompense : +200 bois, +200 pierre, +500 troupes
  - Débloque : `resource_production`, `explore_around_1`

- **resource_production** (id 14) : Produire du bois et de la pierre
  - Objectif : produire **bois** et **pierre** simultanément (`produces_resource`)
  - Récompense : +500 troupes, +200 bois, +200 pierre
  - Débloque : `primitive_workshop`

- **explore_around_1** (id 4) : Première exploration (! long !)
  - Objectif : révéler **42 cases** (`know_ground`), débloquée 2 tours après `first_city`
  - Récompense : +3000 nourriture, +500 troupes

#### Atelier et craft

- **primitive_workshop** (id 1) : Construire l'atelier primitif
  - Objectif : des workers construisent un **primitiveworkshop** (`workers_building`)
  - Récompense : +500 troupes, 3 **time catalysts** (objets divins)
  - Débloque : `use_time_catalyst`

- **use_time_catalyst** (id 15) : Utiliser un time catalyst
  - Objectif : avoir un **primitiveworkshop** (`has_building`)
  - Récompense : +500 troupes, +200 pierre, +200 bois
  - Débloque : `craft_tools_weapons`

- **craft_tools_weapons** (id 16) : Forger outils et armes primitifs
  - Objectif : produire **primitive_tools** et **primitive_weapons** (`produces_resource`)
  - Récompense : +500 armes primitives, +500 outils primitifs, +500 troupes
  - Débloque : `build_harvest_hut`, `build_guard_post`

#### Bâtiments militaires et civils

- **build_harvest_hut** (id 2) : Construire une cabane de récolteurs
  - Objectif : avoir une **cabane_recolte** (`has_building`)
  - Récompense : +200 bois, +200 pierre, +500 troupes
  - Débloque : `first_unit_reaper`

- **first_unit_reaper** (id 12) : Recruter votre premier récolteur
  - Objectif : avoir **1 reaper1** (`has_unit`)
  - Récompense : +100 ardoise
  - Débloque : `first_reaper_camp`

- **first_reaper_camp** (id 17) : Déployer votre camp de récolte
  - Objectif : avoir **1 camp_reaper1** en production (`has_producing_unit`)
  - Récompense : +500 troupes

- **build_guard_post** (id 3) : Construire un poste de garde
  - Objectif : avoir un **guardhouse** (`has_building`)
  - Récompense : +200 bois, +200 pierre, +500 troupes
  - Débloque : `first_unit_militia`

- **first_unit_militia** (id 13) : Recruter votre première milice
  - Objectif : avoir **1 militia** (`has_unit`)
  - Récompense : +100 bois dur

Toutes ces quêtes sont vérifiées automatiquement chaque TIC via `QuestManager::checkAllPlayers`, sans action joueur au-delà de cliquer "Réclamer".

#### Après la chaîne welcome : divinités
La chaîne narrative **fallen_celestial** prend le relais (débloquée 2 tours après `first_reaper_camp`) et introduit le récit Aerin : `celestial_arrival` (récompensée par l'unité aerin) puis `talk_to_aerin` (qui vérifie `deity_chosen`) :

- Pour Kael (guerre) : quêtes orientées vers le renforcement militaire et la conquête territoriale
- Pour Erya (artisanat) : quêtes orientées vers l'amélioration du craft et la production de ressources
- Pour Toran (exploration/économie) : quêtes orientées vers l'exploration avancée et l'établissement de premiers contacts

Le choix de la divinité (`deity_chosen`) est la dernière étape de cette chaîne narrative : il déclenche la dévotion (évaluation périodique par `devotion_manager.php`, classement par déité et classement général de dévotion). Les quêtes cycliques et les quêtes divines générées dynamiquement par gameplay ne sont pas encore implémentées (voir Roadmaps).

## Intégration avec le système de dévotion
- Le choix de la divinité (`deity_chosen`) se fait dans la chaîne narrative fallen_celestial (quête `talk_to_aerin`)
- La dévotion évalue périodiquement (toutes les 288 tours en production) les métriques de chaque déité (Kael : unités de combat et territoire ; Erya : prestige et développement ; Toran : richesse et territoire visible)
- Les quêtes cycliques et les récompenses de faveur divine ne sont pas encore implémentées

## Récompenses et progression
- Chaque quête d'initiation fournit des ressources de base essentielles pour bien démarrer
- Aucune perte de réputation ou de ressources en cas d'échec (elles peuvent être répétées)
- Compléter toute la chaîne d'initiation générale donne un bon départ dans toutes les ressources de base
- Les quêtes spécifiques à chaque divinité offrent une première poussée dans le domaine de spécialité choisi

## Notes de conception
- Les quêtes d'initiation doivent être simples mais gratifiantes
- Elles doivent enseigner une mécanique spécifique sans surcharger le joueur
- L'enchaînement doit paraître naturel et fluide (unités de départ → exploration → fondation de ville → workers → atelier → craft → poste de garde → cabane → récolteurs → camps → rangershall → recrutement → exploration → combat → spécialisation)
- Le choix de la divinité doit être présenté comme une étape importante mais pas intimidante
- Les récompenses doivent être suffisamment substantielles pour avoir un impact réel sur le début de partie
- Les quêtes spécifiques à chaque divinité doivent clairement illustrer le style de jeu associé à chacune