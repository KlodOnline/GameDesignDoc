
____
# Nouvelles Quêtes

> **Statut : DESIGN FUTUR, NON IMPLÉMENTÉ.** Ce fichier est un réservoir de brainstorm : aucune de ces quêtes n'existe dans `common/param/rules/quests.xml` (le seul système en jeu contient 22 quêtes : chaîne welcome = 11, best_army = 6, fallen_celestial = 5). Les checkers cités (`QuestManager::CHECKERS`, `combat_victories`, `has_crafters`, etc.) existent en partie dans le code mais aucun de ces déclencheurs ne leur est associé.

#### Idées en vrac

 - J'ai perdu un truc (sur le territoire d'un joueur de même puissance théorique)
 - Recueillez le livre divin + le ramener à la capitale ??
 - Observez le signe de ... 
 - Aidez un joueur débutant en lui apportant quelque chose ou en le laissant passer ?


#### Vielles quetes (pour l'inspi)

**Kael (20)**

- **23** Possédez 10 unités utilisant des armes primitives.
- **26** Contrôlez une source de chacune des ressources peu communes (vertes) : étain, cuivre, chevaux, bois dur et ardoise.
- **27** Avoir une Tour d'observation qui observe le territoire d'un autre joueur.
- **28** Remportez votre première bataille.
- **29** Possédez un territoire de 300 cases.
- **39** Possédez 5 unités utilisant des armes de bronze.
- **40** Possédez un territoire de 600 cases.
- **41** Étendez votre territoire jusqu'à toucher celui d'un autre joueur.
- **42** Remportez deux Victoires "Importante".
- **43** Ayez une Fortification 1 dans chacune de vos villes avec des bâtiments de rang 2 ou plus.
- **44** Possédez un territoire de 1200 cases.
- **45** Possédez 4 unités utilisant des armes de fer.
- **46** Possédez 3 unités utilisant des armes d'acier.
- **47** Déplacez une unité militaire sur le territoire d'un joueur hostile ou en guerre, barbares compris.
- **48** Contrôlez une source de chacune des ressources rares (bleues) : fer, argent, ébène et marbre.
- **69** Ayez cinq unités fortifiées au contact d'un territoire étranger.
- **70** Remportez une victoire légendaire avec une unité à cheval.
- **71** Remportez un combat sous l'Aura d'un Général.
- **72** Capturez une ville ennemie, puis faites-la disparaître.
- **73** Possédez cinq éléphants de guerre.

**Toran (19)**

- **24** Découvrez 800 cases du monde.
- **35** Obtenez auprès d'un autre joueur un accord commercial.
- **36** Disposez d'un réseau de pistes de 50 cases sur votre territoire.
- **37** Découvrez sur la carte au moins une source de chaque ressource peu commune (vertes) du jeu.
- **38** Réussissez à avoir une ville avec plus de +100 en croissance de population.
- **59** Découvrez 1200 cases de terrain.
- **60** Ayez un Entrepôt 1 dans chacune de vos villes de rang 2 ou plus.
- **61** Construisez une route qui entre directement en contact avec une route du territoire d'un autre joueur.
- **62** Espionnez la capitale d'un autre joueur.
- **63** Découvrez sur la carte au moins une source de chaque ressource rare (bleue) du jeu.
- **64** Découvrez les extrémités du monde, du Nord au Sud.
- **65** Reliez deux villes par une route continue longue d'au moins 50 cases, dont au moins une ville est à vous.
- **66** Repérez sur la carte au moins une source de chaque ressource très rare (violette) : or, éléphants, porphyre et bois de rose.
- **67** Achetez ou vendez quelque chose auprès d'un autre joueur.
- **68** Possédez sur votre territoire de la toundra et de la savane.
- **79** Possédez sur votre territoire au moins une case de chacun des terrains suivants (variante plat ou colline acceptée) : banquise, désert, jungle, montagne, marais, toundra, steppe et savane.
- **80** Fondez une ville de niveau 10 à au moins 150 cases de votre capitale.
- **81** Gardez toutes vos frontières en paix : chaque voisin doit être pacifique ou allié.
- **82** Faites le tour du monde, d'est en ouest.
- **83** Découvrez la moitié du monde (40000 cases).

**Erya (20)**

- **25** Produisez le bois, la pierre, les outils primitifs et les armes primitives dans une même ville simultanément, et stockez-y 3 piles d'outils et d'armes primitifs.
- **31** Avoir 10 bâtiments de rang 1 différents dans une ou plusieurs villes.
- **32** Recrutez 3 récolteurs et 1 manœuvre.
- **33** Avoir 15 artisans dans 3 productions différentes.
- **34** Placez un camp de récolteur à portée de 2 ressources vertes ou mieux.
- **49** Produisez toute la chaîne du bronze : lingots, armes et outils dans une même ville, et stockez-y 1000 outils et 1000 armes en bronze.
- **50** Ayez 25 artisans actifs dans 5 productions différentes.
- **51** Ayez 6 bâtiments de rang 2 différents dans une ou plusieurs villes.
- **52** Placez un camp de récolteur à portée de 3 ressources vertes ou mieux.
- **53** Formez ou promouvez 1 Compagnon récolteur et 1 Ouvrier qualifié.
- **54** Produisez toute la chaîne du fer dans une même ville, et stockez-y 1000 outils et 1000 armes en fer.
- **55** Constituez un stock de 3000 barres de fer et de 6000 charbons.
- **56** Disposez de deux villes équipées chacune d'une Fonderie 3.
- **57** Ayez 4 bâtiments de rang 3 différents dans une ou plusieurs villes.
- **58** Formez ou Promouvez 1 Prospecteur et 1 Maçon.
- **74** Constituez un stock de 3000 barres d'acier.
- **75** Ayez 2 bâtiments de rang 4 différents dans une ou plusieurs villes.
- **76** Dans une même ville, produisez de l'acier et stockez-y 1000 outils et 1000 armes en acier.
- **77** Ayez au moins 20 de prestige dans chacune de vos villes.
- **78** Ayez une ville de niveau 10 bordée d'au moins trois terrains difficiles.

#### Idées IA
KAEL - PUISSANCE ET EXPANSION
NIVEAU I - APPRENTISSAGE
- [PvE] Premières armes : créer 5 unités militaires actives (attaque > 0) et les maintenir opérationnelles.  
- [PvE] Marche forcée : Explorer 20 cases au-delà de votre territoire ou parcourir 20 cases cumulées avec des unités militaires.
- [PvE] Fer et charbon : Contrôler 1 source de fer ou de charbon et construire un bâtiment militaire de tier 1.
- [PvE] Première victoire PvE : Remporter 1 bataille contre des Barbares ou unités NPC, ou repousser une attaque barbare sur votre territoire.
- [PvE] Reconnaissance armée : Faire pénétrer une unité militaire dans une zone contrôlée par des Barbares.
- [PvP] Premier sang : Remporter 1 combat contre un joueur de force équivalente ou entrer dans le top 50% du classement army.
- [PvP] Provocation : Engager un combat contre un joueur plus puissant que vous.
- [PvP] Frontière et incursion : Avoir  territoire touchant un joueur étranger, placer une unité à moins de 5 cases d'une ville étrangère ou entrer en territoire hostile/en guerre.
- [PvP] Défense acharnée : Défendre votre territoire ou une ville lors d'un combat contre un autre joueur.

NIVEAU II - LA MEUTE GRANDIT
- [PvE] Armée de métier : Posséder 15 unités militaires actives, faire combattre ensemble plusieurs types d'unités ou posséder une unité améliorée (upgrade chain).
    
- [PvE] Fortification : Améliorer ou construire des fortifications dans 2 villes.
    
- [PvE] Conquête du sol : Posséder 40 cases de territoire ou parcourir 100 cases cumulées avec des unités militaires.
    
- [PvE] Chasse aux barbares : Remporter 3 à 5 victoires contre des NPC/Barbares, remporter une victoire importante ou maintenir une Tour d'observation active en zone barbare.
    
- [PvE] Armes du conquérant : Remporter une bataille avec une unité équipée d'armes de bronze ou supérieures, ou infliger davantage de pertes que vous n'en subissez.
    
- [PvP] Raid et duel : Remporter 2 à 3 victoires contre des joueurs de force équivalente, atteindre le top 3 du classement army ou remporter une victoire importante PvP.
    
- [PvP] Défi aux puissants : Remporter un combat contre un joueur plus puissant que vous ou dont l'armée est plus forte.
    
- [PvP] Prise de guerre : Capturer ou détruire une unité étrangère sur votre territoire, ou repousser une attaque PvP sur votre territoire.
    
- [PvP] Guerre et tête de pont : Maintenir une relation WAR active pendant 3 TICs, stationner une unité sur territoire étranger pendant 2 TICs, attaquer un joueur ou engager plusieurs combats contre le même adversaire dans la semaine.
    

NIVEAU III - SEIGNEUR DE GUERRE

- [PvE] Légion : Posséder 30 unités militaires ou parcourir 300 cases cumulées avec des unités militaires.
    
- [PvE] Citadelle et bastion : Posséder 1 ville rang 3+ avec fortifications max, ou maintenir des fortifications dans 3 villes et remporter une bataille défensive contre des Barbares.
    
- [PvE] Empire de fer : Posséder 80 cases de territoire.
    
- [PvE] Arsenal et maîtrise des armes : Avoir 3 lignes de production d'équipements militaires actives ou engager/vaincre avec 3 catégories d'unités/armes différentes.
    
- [PvE] Extermination : Cumuler 10 victoires NPC/Barbares ou remporter des victoires importantes/légendaires contre les Barbares.
    
- [PvP] Campagne et domination : Cumuler 8 victoires PvP, atteindre le top 1 du classement army ou remporter plusieurs batailles contre des joueurs de force équivalente.
    
- [PvP] L'audace du faible : Remporter une bataille ou une victoire importante contre un joueur de puissance/catégorie supérieure.
    
- [PvP] Siège et territoire ennemi : Maintenir des unités adjacentes à une ville étrangère pendant 3 TICs, conquérir des cases d'un autre joueur, posséder plus de cases qu'un voisin direct ou combattre en territoire hostile/en guerre.
    
- [PvP] Double front et briseur de forteresses : Maintenir une relation WAR avec 2 joueurs simultanément, battre un joueur à fortifications supérieures ou repousser 2 attaques de joueurs différents.
    

NIVEAU IV - CONQUÉRANT

- [PvE] Horde : Posséder 50 unités militaires.
    
- [PvE] Marche des conquérants : Posséder 150 cases de territoire, explorer 100 cases en direction générée ou étendre son territoire tout en gardant une présence militaire aux nouvelles frontières.
    
- [PvE] Forteresse imprenable : Avoir 3 villes fortifiées au tier max ou défendre avec succès 3 villes contre des Barbares.
    
- [PvE] Élite et acier : Posséder 10 unités de tier supérieur (upgrade final), combattre avec armes de fer/acier, remporter une victoire légendaire avec unité montée ou engager 4 catégories d'unités.
    
- [PvE] Fléau des barbares : Cumuler 15 à 20 victoires NPC/Barbares ou plusieurs victoires importantes/éliminations de groupes barbares dans la semaine.
    
- [PvP] Fléau et puissance absolue : Cumuler 15 victoires PvP, tenir l'indice Puissance top 1 pendant 5 TICs ou remporter 5 batailles contre des joueurs de force équivalente ou supérieure.
    
- [PvP] Humiliation et défi aux puissants : Vaincre le joueur n°1 en army ou remporter 1 à 3 victoires contre des joueurs plus puissants.
    
- [PvP] Annexion et conquête de ville : Conquérir une case appartenant à un joueur, capturer une ville ennemie ou remporter un siège contre un joueur fortifié.
    
- [PvP] Blocus et front multiple : Placer 3 unités simultanément en territoire hostile, remporter des batailles sur le territoire de 3 joueurs différents ou repousser 3 attaques de joueurs différents.
    

NIVEAU V - CHAMPION DE KAEL

- [PvE] Armée de légende : Posséder 80 unités militaires et remporter des batailles avec plusieurs types d'unités (dont montées ou de haut rang).
    
- [PvE] Monde conquis : Posséder 250 cases de territoire ou étendre son territoire sur plusieurs fronts dans la semaine.
    
- [PvE] Muraille du monde : Avoir toutes ses villes fortifiées au max ou défendre 4 villes fortifiées contre des attaques barbares majeures.
    
- [PvE] Souffle de guerre : Avoir 5 chaînes de production militaires complètes.
    
- [PvE] Généralissime : Cumuler 25 à 30 victoires NPC/Barbares, remporter des victoires légendaires/importantes ou battre des groupes barbares de 3 catégories de puissance.
    
- [PvP] Génocide tactique et triomphe : Cumuler 30 victoires PvP ou vaincre 3 joueurs différents en une semaine / multiplier les victoires dans la semaine.
    
- [PvP] Empereur et poing de Kael : Être top 1 army et top 3 territory simultanément, ou avoir une Puissance supérieure à la somme des 2 suivants du classement.
    
- [PvP] Terreur des empires : Capturer une ville d'un joueur plus puissant ou remporter des victoires contre des joueurs de force supérieure.
    
- [PvP] Occupation et maître du champ de bataille : Maintenir 5 unités sur territoires étrangers simultanément, remporter des batailles sur le territoire de 5 joueurs différents ou repousser 5 attaques de joueurs différents.
    

ERYA - PRESTIGE ET DÉVELOPPEMENT

NIVEAU I - LES FONDATIONS

- [PvE] Première pierre : Avoir 1 ville rang 2 et augmenter le prestige d'une ville pendant la semaine.
    
- [PvE] Artisans et labeur : Avoir 2 lignes d'artisanat actives (has_crafters), produire dans au moins 3 chaînes différentes ou faire travailler des artisans sur plusieurs productions.
    
- [PvE] Routes et greniers : Relier 5 cases par route, construire des infrastructures dans la semaine ou augmenter les stocks d'une ville.
    
- [PvE] Population et prestige naissant : Atteindre 500 de population totale et un prestige moyen supérieur ou égal au seuil bas.
    
- [PvP] Réputation et vitrine : Être dans le top 50% du classement prestige, top 50% population, ou avoir un prestige total supérieur au voisin le plus proche.
    
- [PvP] Commerce et diplomatie : Avoir 1 droit TRADE actif, conclure un accord diplomatique avec un joueur lié à un concurrent, ou faire un échange avec un joueur de force équivalente.
    
- [PvP] Concurrence économique : Dépasser un joueur de force équivalente en production commune ou en évolution de richesse.
    
- [PvP] Neutralité et protection : N'avoir aucune relation WAR pendant 5 TICs avec prestige croissant, ou défendre une ville contre un joueur sans la perdre.
    

NIVEAU II - L'ATELIER

- [PvE] Chaîne complète : Avoir 1 chaîne de production entière dans une même ville ou produire plusieurs étapes d'une chaîne dans une seule ville.
    
- [PvE] Infrastructures et routes : Construire/améliorer 15 routes, ponts ou irrigations.
    
- [PvE] Cité modèle : Avoir 1 ville rang 3 et faire progresser le prestige d'une ville avec une croissance démographique positive.
    
- [PvE] Démographie et bâtisseuse : Atteindre 1500 de population, construire 8 bâtiments distincts ou plusieurs catégories de bâtiments dans la semaine, et augmenter la population active.
    
- [PvP] Éclat et rivalité des cités : Être top 3 prestige, avoir un prestige moyen supérieur à tous les voisins directs, ou dépasser le prestige d'une ville d'un joueur de force équivalente.
    
- [PvP] Commerce équitable : Avoir 2 droits TRADE simultanés ou réaliser plusieurs transactions avec différents joueurs.
    
- [PvP] Supériorité et croissance : Dépasser un joueur de force équivalente en volume de production ou en infrastructures, ou croître plus vite qu'un rival désigné en population sur 5 TICs.
    
- [PvP] Sans conquête et défense : Gagner du prestige sans gagner de territoire pendant 5 TICs, ou repousser une attaque ennemie contre une ville à fort prestige.
    

NIVEAU III - PERFECTIONNISTE

- [PvE] Harmonie : Avoir toutes les villes au prestige minimum requis (checkAllCitiesMinPrestige) ou augmenter le prestige de plusieurs villes dans la semaine.
    
- [PvE] Réseau et terre cultivée : Avoir 30 infrastructures ou développer des infrastructures agricoles et d'irrigation sur plusieurs régions.
    
- [PvE] Métropole : Avoir 1 ville rang 4 et construire/améliorer plusieurs bâtiments de rang élevé.
    
- [PvE] Guildes et forges : Avoir 5 lignes d'artisanat distinctes ou produire des équipements de bronze et de fer dans la semaine.
    
- [PvE] Essor et abondance : Atteindre 3000 de population ou constituer un gros stock de plusieurs ressources transformées.
    
- [PvP] Phare et capitale culturelle : Être top 1 prestige ou avoir une capitale avec un prestige supérieur à toute ville étrangère / dépasser une ville concurrente.
    
- [PvP] Îlot de paix : N'avoir aucune unité militaire hors territoire pendant 7 TICs avec prestige en hausse.
    
- [PvP] Raffinage et échanges : Avoir plus de crafts rares (vert+) complétés qu'un rival, dépasser un joueur plus puissant en production commune, ou réaliser plus d'échanges qu'un joueur de force équivalente.
    
- [PvP] Développement discret et défense : Être top 3 population sans être top 3 territory, développer plus d'infrastructures qu'un joueur de force équivalente, ou empêcher un joueur de force équivalente ou supérieure de prendre une ville.
    

NIVEAU IV - MAÎTRESSE DES FORMES

- [PvE] Perfection et symétrie : Avoir 2 villes rang 4+ ou toutes les villes de rang 3 minimum, et construire des bâtiments de haut rang dans plusieurs villes.
    
- [PvE] Toile : Avoir 50 infrastructures.
    
- [PvE] Millénaire : Atteindre 6000 de population et augmenter simultanément le prestige et la population de plusieurs villes.
    
- [PvE] Chef-d'œuvre et industrie : Compléter une chaîne de production rare (bleu+), faire tourner plusieurs chaînes avancées simultanément, ou produire de l'acier et développer son stockage.
    
- [PvE] Cités monumentales : Faire progresser plusieurs villes jusqu'à un prestige élevé.
    
- [PvP] Apogée et rayonnement : Être top 1 prestige pendant 5 TICs consécutifs, ou avoir un prestige total supérieur à 2 rivaux combinés.
    
- [PvP] Sans armée : Être top 3 prestige tout en étant dans la moitié basse (bottom 50%) du classement army.
    
- [PvP] Jardin d'Erya : Ne conquérir aucune case sur un joueur pendant 10 TICs tout en gagnant du prestige.
    
- [PvP] Atelier du monde et rivalités : Avoir plus de bâtiments distincts que tout autre joueur, dépasser un joueur plus puissant en progression de prestige, échanger avec des joueurs plus puissants, surpasser un rival en infrastructures/richesse+prestige, ou défendre plusieurs villes contre des joueurs.
    

NIVEAU V - CHAMPIONNE D'ERYA

- [PvE] Utopie et héritage : Avoir toutes les villes rang 4+ avec un prestige minimum élevé, ou maintenir plusieurs villes à fort prestige et croissance pendant la semaine.
    
- [PvE] Civilisation et prospérité absolue : Atteindre 10000 de population ou faire progresser simultanément prestige, population et infrastructures de l'empire.
    
- [PvE] Cathédrale et architecte : Avoir 1 ville rang 5 ou construire/améliorer plusieurs bâtiments de rang maximal.
    
- [PvE] Mécanique parfaite et empire industriel : Avoir 3 chaînes complètes simultanées ou produire plusieurs ressources avancées dans plusieurs villes simultanément.
    
- [PvE] Réseau vivant et œuvre d'une vie : Atteindre 80 infrastructures ou faire progresser nettement le prestige de tout l'empire.
    
- [PvP] Divinité incarnée et éclipse : Être top 1 prestige + top 1 population, ou avoir un prestige supérieur à la somme des 2 suivants du classement.
    
- [PvP] Pacifique et triomphante : Être top 1 prestige sans aucune victoire PvP sur la période.
    
- [PvP] Modèle imité : Avoir 3 joueurs avec un droit TRADE vers vous simultanément ou commercer avec des joueurs plus puissants avec un fort volume d'échanges.
    
- [PvP] Main d'Erya et excellence : Avoir un prestige moyen par ville supérieur au prestige total du n°2, ou dépasser un joueur plus puissant/équivalent en prestige, développement et richesse.
    

TORAN - INFLUENCE ET RICHESSE

NIVEAU I - LA MAIN TENDUE

- [PvE] Bourse pleine et grenier : Stocker 1000 d'or et posséder 3 ressources distinctes en inventaire.
    
- [PvE] Comptoir et caravane : Construire 1 bâtiment commercial et contrôler 1 source de ressource commune.
    
- [PvE] Curiosité et exploration : Explorer 30 cases ou découvrir de nouvelles cases dans la semaine, repérer une nouvelle source ou une ressource peu commune/supérieure, parcourir une distance avec une unité d'exploration, ou explorer plusieurs biomes.
    
- [PvP] Poignée de main et cartographie : Avoir 1 droit TRADE actif ou 1 droit MAP_SHARE actif, ou effectuer un échange avec un autre joueur / deux joueurs différents.
    
- [PvP] Diplomatie et passage : Avoir un territoire touchant un étranger sans WAR, conclure un accord diplomatique avec un joueur de force équivalente, améliorer une relation diplomatique, ou obtenir un accord de passage.
    
- [PvP] Pacifiste et visibilité : Faire 0 victoire PvP et 0 WAR pendant 5 TICs, ou être dans le top 50% territory (emprise visible).
    

NIVEAU II - LE NÉGOCIANT

- [PvE] Coffres et abondance : Cumuler 5000 d'or (bourses + inventaires) et stocker 6 ressources distinctes.
    
- [PvE] Sources et marchés : Contrôler 3 sources, construire 2 bâtiments commerciaux, ou repérer plusieurs sources peu communes/supérieures.
    
- [PvE] Horizons et routes : Découvrir 80 cases (know_ground_personal), découvrir une région éloignée de la capitale ou plusieurs biomes, ou construire/améliorer une route reliant 2 villes et transporter des ressources entre villes.
    
- [PvP] Réseau et hub : Avoir 2 droits diplomatiques actifs (TRADE/MAP_SHARE), être lié à 2 joueurs différents, conclure plusieurs accords ou obtenir plusieurs droits de passage, ou conclure une amitié/alliance.
    
- [PvP] Richesse relative et commerce : Être top 3 richesse (or total) ou réaliser plusieurs transactions avec un joueur de force équivalente ou supérieure.
    
- [PvP] Diplomate et tour de guet : Transformer une relation HOSTILE en neutre/paix, construire 1 tour observant un territoire étranger, ou espionner une ville d'un autre joueur.
    

NIVEAU III - L'INFLUENT

- [PvE] Trésor et monopole : Cumuler 15000 d'or et contrôler 5 sources dont 1 rare, ou repérer des sources rares dans plusieurs régions.
    
- [PvE] Comptoirs et caravansérail : Avoir 3 villes avec bâtiments commerciaux et une chaîne de production commerciale complète.
    
- [PvE] Explorateur et routes : Découvrir 150 cases (direction générée ou dans la semaine), relier plusieurs villes par un réseau routier continu, faire un long voyage ininterrompu, ou découvrir des biomes difficiles/inhabituels.
    
- [PvP] Toile d'alliances et courtisan : Avoir 3 droits diplomatiques simultanés ou des droits actifs avec un joueur top 3 dans n'importe quelle voie, ou entretenir des accords/augmenter son influence diplomatique auprès de plusieurs joueurs.
    
- [PvP] Influence et riche et aimé : Être top 1 Influence (visible_territory), ou cumuler top 3 richesse + 2 TRADE actifs / échanges avec des joueurs de force équivalente ou supérieure.
    
- [PvP] Médiateur et espionnage : Maintenir la paix entre 2 joueurs en guerre entre eux ou établir des liens entre groupes différents, et espionner plusieurs villes de joueurs différents.
    

NIVEAU IV - LE TISSERAND

- [PvE] Fortune et consortium : Cumuler 40000 d'or et contrôler 8 sources, ou découvrir des sources rares et très rares.
    
- [PvE] Grand marché et entrepôts : Avoir 5 bâtiments commerciaux et 10 ressources distinctes avec seuils de quantité.
    
- [PvE] Bout du monde et réseau : Découvrir une case à distance générée de la capitale ou des régions éloignées sur plusieurs axes, fonder une ville loin de la capitale, découvrir des biomes difficiles, ou bâtir un grand réseau routier vers des régions éloignées.
    
- [PvP] Centre du monde et influence durable : Avoir des droits diplomatiques avec 4 joueurs ou être top 1 Influence pendant 5 TICs, ou maintenir des relations positives / commercer avec des joueurs de force équivalente ou supérieure.
    
- [PvP] Sans épée et banquier : Être top 3 Influence avec bottom 50% army, ou avoir une richesse supérieure à la somme des 2 voisins directs.
    
- [PvP] Espion bienveillant et diplomatie : Avoir 3 tours observant 3 territoires étrangers distincts, espionner la capitale d'un joueur plus puissant, ou conclure accords/échanges avec des joueurs plus puissants ou de catégories variées.
    

NIVEAU V - CHAMPION DE TORAN

- [PvE] Trésor légendaire et toutes les sources : Cumuler 100000 d'or et contrôler 12 sources (toutes familles) ou découvrir toutes les raretés de ressources.
    
- [PvE] Cartographe suprême et empire marchand : Découvrir 300 cases, couvrir une large part inexplorée, explorer des régions très éloignées/bouts de carte/biomes difficiles dans la semaine, avoir un bâtiment commercial dans chaque ville, et relier des villes éloignées par un réseau continu.
    
- [PvE] Corne d'abondance : Posséder toutes les ressources du jeu en inventaire.
    
- [PvP] Omniprésent et cœur du réseau : Avoir des droits avec tous les joueurs vivants (min 4) ou cumuler top 1 Influence + top 1 richesse.
    
- [PvP] Paix universelle et bienveillant : N'avoir aucune relation WAR sur le board vous concernant pendant 10 TICs, ou avoir 5 droits diplomatiques actifs avec 0 victoire PvP cumulée / relations pacifiques avec des joueurs plus puissants.
    
- [PvP] Main de Toran et diplomatie mondiale : Avoir une Influence supérieure à la somme des 2 suivants, ou entretenir des accords variés, de gros échanges, une influence étendue et l'espionnage de capitales adverses puissantes.
    

NOTES DE DESIGN

- Draft hebdomadaire : utiliser draft=true + repeatable + cooldown pour le cycle hebdomadaire, avec tirage dans le pool correspondant au niveau I-V du rating joueur.
    
- Anti-farming PvP : exiger des cibles avec rating supérieur ou égal à 80% du rating du joueur pour les victoires PvP ; étendre combat_victories pour filtrer par force adverse.
    
- Cohérence divine : Kael exclut Richesse/Développement pur ; Erya récompense la croissance sans expansion ; Toran interdit la Puissance (exigence d'un classement army bas).
    
- Checkers : ~8 nouvelles conditions à ajouter (victoires PvP filtrées par rating, prestige supérieur au voisin, droits avec N joueurs, paix maintenue X TICs, case conquise sur joueur, etc.) ; les autres s'appuient sur QuestManager::CHECKERS.

_______
# Archives
### Principes
 - **Aerin** doit proposer des quetes deverrouillées mais random dans la divinité de tutelle
 - si la quete est échouées elle est remise au deck, sinon elle est validée

_Peut être mettre des actions permanentes qui font grimper la réputation ?_

**Une quête a une fin.**  
**Une réputation a une progression.**  
**Un Champion a une position.**  
**Une compétition cyclique a une échéance.**  
**La Faveur est dépensée.**

### Faveurs Divines
Les Dieux veulent "trier" leurs propre champions !!! Et donc les quetes PvP opposent les champions de la même catégorie !!!




### Faveurs Divines
Avec les faveurs, viennent les unités et pouvoir spéciaux.

288 faveurs, c'est une journée de réussite.

Toutes les quetes "Le plus" 
donnent :
	-> autant de point que le (nombre de joueur) - (le rang)

Donc si on a 200 joueurs, et qu'on est premier, on gagne 199 points de faveurs.

Pour chaque joueur, il reçoit le badge du plus haut ranking qu'il a jamais atteind.

**Badge de "base"** : **Champion de XXX**
#### Rehabiliter Aerin
Et on achète sa libération pour 2000 faveurs
#### Unités spéciales 
 - Qui vole
 - Qui est tres forte
 - Qui porte beaucoup
 - Qui peux changer des terrains fous (montagnes, collines, etc.)
 - Qui peut faire apparaitre des terres dans l'océan ou des océans dans les terres (5 charges)
 - Qui extermine les ennemis autour instantanément (1 fois)
#### Object spéciaux
 - Qui donne temporairement un booste à une ville en croissance
 - Qui permet de faire un bâtiment instantané
 - Qui fait comme une fortification 5 temporairement
 - Qui leve l'invisibilité des hautes joueurs pour vous
 - Et voir changer le climat

#### Object à cooldown ?
 - Volable ?
 - --> Challenge de Psychopathe ?