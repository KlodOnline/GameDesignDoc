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
- **locked** → **available** : conditions de déverrouillage remplies (avoir une ville, quête précédente réclamée et délai écoulé, ou classement atteint)
- **available** → **active** : acceptation automatique (pas d'action joueur)
- **active** → **completed** : objectifs remplis (vérifié chaque TIC par le moteur de quêtes)
- **completed** → **claimed** : joueur clique sur le bouton Réclamer

### Vérifications (12 classes de conditions)
Chaque quête repose sur des classes de conditions vérifiables (ville fondée, bâtiment construit, unité possédée, unité en production, ressource produite, cases révélées, unité proche de la capitale, workers sur un chantier, position au classement, quête réclamée, divinité choisie), un générateur de paramètres à l'activation (direction céleste), et le moteur peut être étendu avec une nouvelle condition.

### Récompenses
- Ressources (bois, pierre, nourriture, etc.)
- Unités spéciales
- Pièces (cuivre, argent, or), barres (acier, or), Time Catalyst
- Déverrouillage de quêtes suivantes

## À faire (évolutions futures)
- Points d'honneur et scoreboard
- Dégradation de l'honneur avec le temps
- (Le système de divinités est implémenté : choix d'une divinité au joueur via la quête de fin d'initiation, voir la dévotion.)