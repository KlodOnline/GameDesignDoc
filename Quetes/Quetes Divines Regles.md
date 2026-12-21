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
| Initiation | Début de partie obligatoire et progressif | [Quêtes Initiation](Quetes%20Initiation.md) |
| Divine | Objectifs liés aux dieux après l'initiation | Ce document, puis fichiers dédiés à créer |
| Cyclique | Objectifs récurrents mensuels, trimestriels ou mondiaux | **Non implémenté** (aucun document ni catégorie cyclique en jeu) |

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

Le moteur de quêtes peut exprimer tous les objectifs ci-dessous sans développement supplémentaire :

| Famille | Capacités disponibles |
|---------|--------------------|
| Ville / population | ville fondée, population, prestige minimum sur toutes les villes, croissance, chaîne de production complète, ville près d'un terrain difficile, ville éloignée |
| Bâtiments / production | bâtiment construit, bâtiment dans toutes les villes d'un rang donné, nombre de bâtiments distincts, construction lancée, workers sur un chantier, recrutement lancé, unité en production, ressource produite, ressource possédée, artisans au travail, camp de récolte à proximité de ressources rares |
| Unités / armée | unité d'un type possédée, unité d'une famille d'armes, victoires de combat (par niveau), victoires avec conditions (monté, général...) |
| Exploration / terrain | cases révélées (personnelles ou sur la carte), coordonnées atteintes, extrémités de carte reconnues, sources connues, territoire possédé, terrains possédés (types ou familles), distance d'exploration, cible désignée atteinte, unité proche de la capitale |
| Commerce / diplomatie | accords commerciaux (TRADE), événements d'échange, réseau de routes, route entre deux villes, route touchant une route étrangère, frontière touchant un territoire étranger, frontières pacifiques, espion dans la capitale étrangère, tour observant un territoire étranger, unité fortifiée au contact étranger, incursion en territoire hostile |
| Combat avancé | ville capturée puis abandonnée, position au classement |
| Divin / récit | divinité choisie, quête accomplie, quête réclamée, texte narratif lu, joueur débutant |

Les récompenses de quêtes (y compris les points de dévotion bonus) et les générateurs de paramètres à l'activation (direction céleste, coordonnées cibles) existent aussi. Les conditions évoquées plus bas (réputation, faveur, kills cumulés) ne sont **pas** en jeu.

## Compteurs utiles

Certains objectifs doivent être suivis de manière cumulative.

> **Non implémenté.** Aucun de ces compteurs n'existe. Le jeu conserve des états à un instant donné, les victoires de combat par échelons, et les cases révélées, mais pas de totaux cumulés (kill total, production cumulée, ressources échangées, etc.).

| Compteur (proposé) | Usage prévu |
|----------|-------|
| Kill total | Quêtes de combat |
| Production cumulée | Quêtes d'artisanat |
| Exploration cumulée | Quêtes d'exploration |
| Bâtiments construits | Quêtes de développement |
| Villes fondées | Quêtes d'expansion |
| Villes capturées | Quêtes de conquête |
| Ressources échangées | Quêtes économiques |
| Territoire maximum | Quêtes de domination territoriale |

## Questions ouvertes ou réponses

1. Seule la faveur décroît avec le temps. **Attention** : en pratique c'est l'usure des points de dévotion qui décroît (1 % par fenêtre), pas une « faveur » ; la réputation/faveur telle que décrite ici n'existe pas en jeu.
2. Le choix de divinité de fin d'initiation est modifiable, mais à grand prix. **Implémenté et sans coût monétaire** : le changement est libre une fois la quête porte débloquée (Aerin a parlé), mais retirer une déité abandonne ses quêtes liées, purge ses titres et applique un malus de 30 % sur le stock de dévotion restant.
3. Les sanctuaires sont le lieu de communication avec les dieux. Quand le joueur a accumulé une certaine réputation, les dieux lui demandent de figurer dans sa ville sanctuaire, ou de faire construire un autel à leur gloire. Cela active ensuite la voix des dieux via les prêtres. **Non implémenté** : aucun système de sanctuaire/autel/prêtres en jeu.
