# Système de Quêtes
______
## État actuel
Le Système est implémenté, avec panneau de suivi, popup de narration, et éditeur GM.
**22 quêtes** sont en place.

## Architecture

### Chaînes disponibles
- **welcome** (tutoriel) : 11 quêtes qui guident le nouveau joueur
- **best_army** (armée) : 6 quêtes liées au classement d'armée
- **fallen_celestial** (JcE) : 5 quêtes narrative

### Cycle de vie
Chaque quête traverse les états automatiquement :
- **locked** → **available** : conditions de déverrouillage remplies (`unlock`, ex. avoir une ville, quête précédente réclamée et délai écoulé, ou classement atteint)
- **available** → **active** : acceptation automatique (pas d'action joueur)
- **active** → **completed** : objectifs remplis (vérifié chaque TIC via `QuestManager::checkAllPlayers`)
- **completed** → **claimed** : joueur clique sur le bouton Réclamer

### Vérifications (12 classes de conditions)
Chaque quête utilise des classes de conditions (`has_city`, `has_building`, `has_unit`, `has_producing_unit`, `produces_resource`, `know_ground`, `know_ground_personal`, `unit_at_capital`, `workers_building`, `ranking`, `quest_claimed`, `deity_chosen`), un générateur (`pick_celestial_direction`), et on peut en coder un nouveau dans `quest_checkers.php`.

### Récompenses
- Ressources (bois, pierre, nourriture, etc.)
- Unités spéciales
- Pièces (cuivre, argent, or), barres (acier, or), time_catalyst
- Déverrouillage de quêtes suivantes

## À faire (évolutions futures)
- Points d'honneur et scoreboard
- Dégradation de l'honneur avec le temps
- (Le système de divinités est implémenté : choix d'une divinité au joueur via la quête `deity_chosen`, voir la dévotion.)