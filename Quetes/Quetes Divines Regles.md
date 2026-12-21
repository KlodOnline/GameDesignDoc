# Quêtes Divines - Règles

> Règles communes du système de quêtes divines
> Dernière mise à jour: 2026-05-29

## Portée du document

Ce fichier décrit uniquement les règles transversales du système divin. Il ne détaille pas les chaînes de quêtes elles-mêmes.

- La chaîne débutant est décrite dans [Quêtes Initiation](Quetes%20Initiation.md).
- Les quêtes récurrentes (cycliques) sont prévues mais **non implémentées** : voir la section "Quêtes cycliques" du Pitch.
- La vision globale est décrite dans [Quêtes Divines Pitch](Quetes%20Divines%20Pitch.md).

## Principes

- Les quêtes d'initiation sont la première phase de jeu, pas un tutoriel séparé.
- Le joueur doit apprendre progressivement les délais du jeu: action immédiate, déplacement, construction, craft, recrutement, attente stratégique.
- Les quêtes divines prennent le relais après l'initiation et donnent une direction de long terme.
- Les récompenses doivent lisser la progression sans annuler les contraintes matérielles de Klod Online.
- Les quêtes doivent s'appuyer sur les systèmes existants: villes, unités, inventaires, ressources, bâtiments, territoires, combat, commerce.

## Dieux

| Dieu | Domaine | Objectifs typiques |
|------|---------|--------------------|
| **Kael** | Guerre | Recruter, défendre, attaquer, conquérir |
| **Erya** | Artisanat | Construire, produire, crafter, améliorer |
| **Toran** | Exploration / économie | Explorer, découvrir, exploiter, échanger |

## Types de quêtes

| Catégorie | Rôle | Document source |
|-----------|------|-----------------|
| `initiation` | Début de partie obligatoire et progressif | [Quêtes Initiation](Quetes%20Initiation.md) |
| `divine` | Objectifs liés aux dieux après l'initiation | Ce document, puis fichiers dédiés à créer |
| `cyclic` | Objectifs récurrents mensuels, trimestriels ou mondiaux | **Non implémenté** (aucun document ni catégorie `cyclic` en jeu) |

## Réputation

La réputation représente la relation durable du joueur avec les dieux.

- Elle augmente via les quêtes divines.
- Elle peut servir au classement et à l'accès à certaines récompenses.
- Elle peut décroître avec le temps si on veut forcer une activité régulière.
- Elle ne doit pas être dépensée comme une monnaie classique.

Réputation et faveur doivent rester séparées.

## Faveur

La faveur est une ressource temporaire gagnée surtout par les quêtes cycliques ou les épreuves de faveur.

- Elle peut servir à acheter des miracles, bonus temporaires ou unités spéciales.
- Elle peut fuir avec le temps.
- Elle est plus consommable que la réputation.

La réputation débloque. La faveur paie.

## Choix divin

Le choix divin doit arriver après une initiation suffisamment riche pour que le joueur comprenne les grands styles de jeu.

Le système peut commencer simplement avec une divinité tutélaire choisie à la fin de l'initiation. Les mécaniques plus avancées de sanctuaire, multi-dieux, changement de foi ou pénalités peuvent être ajoutées ensuite si elles servent vraiment le gameplay.

Règle de design: ne pas bloquer l'initiation derrière des prérequis trop avancés comme un bâtiment T2 si le but est d'amener le joueur progressivement vers le système divin.

## Récompenses

Les récompenses peuvent prendre plusieurs formes:

- ressources de base pour éviter un blocage;
- accélération ponctuelle d'un ordre ou bâtiment;
- petite quantité de réputation;
- faveur pour les quêtes cycliques;
- révélation ou signalement d'un objectif proche;
- accès à une nouvelle catégorie de quêtes.

Une récompense ne doit pas rendre inutile l'action que la quête vient d'apprendre. Par exemple, une quête de recrutement ne devrait pas donner gratuitement la même unité en double sauf si c'est explicitement voulu.

## Checkers disponibles (implémentés)

Les checkers existent réellement dans le code (`QuestManager::CHECKERS` dans `common/includes/quests/quest_service.php`). Le moteur de quêtes peut donc exprimer tous ces objectifs sans développement supplémentaire :

| Famille | Checkers (clé XML) |
|---------|--------------------|
| Ville / population | `has_city`, `has_population`, `all_cities_min_prestige`, `city_growth`, `city_chain_complete`, `city_near_difficult_terrain`, `distant_city` |
| Bâtiments / production | `has_building`, `has_building_in_all_ranked_cities`, `has_distinct_buildings`, `starts_building`, `workers_building`, `starts_recruitment`, `has_producing_unit`, `produces_resource`, `has_resource`, `has_crafters`, `harvest_camp_proximity` |
| Unités / armée | `has_unit`, `has_unit_family`, `has_combat_victory`, `has_combat_victory_with` |
| Exploration / terrain | `know_ground`, `know_ground_personal`, `know_coords`, `know_row_extremes`, `know_all_columns`, `knows_sources`, `has_territory`, `has_terrain_on_territory`, `has_terrain_families_on_territory`, `exploration_distance`, `reach_target_coords`, `unit_at_capital` |
| Commerce / diplomatie | `has_trade_agreement`, `has_trade_event`, `road_network`, `road_between_cities`, `road_touching_foreign_road`, `territory_touching_foreign`, `peaceful_borders`, `spy_in_foreign_capital`, `tower_watching_foreign`, `fortified_unit_touching_foreign`, `hostile_territory_incursion` |
| Combat avancé | `city_captured_then_abandoned`, `ranking` |
| Divin / récit | `deity_chosen`, `quest_done`, `quest_claimed`, `flavor_read`, `is_newbie` |

Vérifications relatives au récit : les récompenses (`quest_rewards.php`, y compris `addDevotionBonusPoints`) et les `GENERATORS` (`pick_celestial_direction`, `pick_target_coords`) existent aussi. Les checkers proposés plus bas (réputation, faveur, kills cumulés) ne sont **pas** en jeu.

## Compteurs utiles

Certains objectifs doivent être suivis de manière cumulative.

> **Non implémenté.** Aucun de ces compteurs n'existe. Le code ne conserve pas de totaux exploitables pour les quêtes : les états sont des snapshots (`status.json`), le combat par victoires (`has_combat_victory` avec niveaux `__COMBAT_*_VICTORY__`), l'exploration via `know_ground`, pas de total `kills_total`, `crafted_total`, `resources_traded`, etc.

| Compteur (proposé) | Usage prévu |
|----------|-------|
| `kills_total` | Quêtes de combat |
| `crafted_total` | Quêtes d'artisanat |
| `explored_total` | Quêtes d'exploration |
| `buildings_built` | Quêtes de développement |
| `cities_founded` | Quêtes d'expansion |
| `cities_captured` | Quêtes de conquête |
| `resources_traded` | Quêtes économiques |
| `territory_max` | Quêtes de domination territoriale |

## Questions ouvertes ou réponses

1. Seule la faveur décroît avec le temps. **Attention** : en pratique c'est l'usure des points de dévotion qui décroît (1 % par fenêtre, `WEAR_PERCENT`), pas une « faveur » ; la réputation/faveur telle que décrite ici n'existe pas en jeu.
2. Le choix de divinité de fin d'initiation est modifiable, mais à grand prix. **Implémenté et sans coût monétaire** (`set_deity.php`) : le changement est libre une fois la quête porte débloquée (Aerin a parlé), mais retirer une déité abandonne ses quêtes liées, purge ses titres et applique un malus de 30 % sur le stock de dévotion restant (`applyDevotionMalusPercent(30)`).
3. Les sanctuaires sont le lieu de communication avec les dieux. Quand le joueur a accumulé une certaine réputation, les dieux lui demandent de figurer dans sa ville sanctuaire, ou de faire construire un autel à leur gloire. Cela active ensuite la voix des dieux via les prêtres. **Non implémenté** : aucun système de sanctuaire/autel/prêtres dans le code.
