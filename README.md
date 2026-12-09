# Cube’s Fight 3D

Jeu d’action 3D dans un monde de blocs : des slimes et des monstres, un boss géant par monde, des armes légendaires et des cinématiques. Tout le jeu tient dans un seul fichier `index.html` (Three.js chargé depuis un CDN).

## Jouer

Ouvre `index.html` dans un navigateur.

## Héros

Steve, Chevalier, Ninja, Archère, Barbare, Voleuse, Robot et Mage, chacun avec ses statistiques et son bonus.

## Aventure

Chaque monde est une suite de 10 salles de tailles variées ; chaque salle a deux portails qui mènent à deux salles différentes (le type de la destination est affiché au-dessus du portail) (clairières de monstres, embuscade, trésor, marchand ambulant, feu de camp, autel, repaire du champion), avec des formes variées (prairie, couloir, anneau autour d’un lac, croix, îles sur l’eau ou la lave, salle à piliers). L’entrée du donjon est dans la dernière salle. Chaque donjon a son propre plan et ses propres salles, parmi 16 types (pics, scies, rochers roulants, mines, pendules, geysers, gouffres, lance-flammes, labyrinthe, champion, éboulements, barre de feu, tourelles, dalles de lave ou de poison, salle qui se referme) ; une même salle n’apparaît jamais plus de deux fois. Le boss attend au bout et n’attaque que dans son arène. La vraie fin arrive en battant le Roi multicolore au cycle 2. Chaque boss vaincu donne une gemme ; avec quatre gemmes, une clé ouvre la porte du château sombre.

## Compagnons

Un loup (mord les monstres), un hibou (lance des plumes magiques et ramasse les pièces) ou un slime apprivoisé (soigne petit à petit) suit chaque joueur.

## Sauvegarde

L’Aventure se sauvegarde automatiquement dans le navigateur (à chaque monde, achat, butin et toutes les 20 secondes). Le bouton « Continuer la partie » du menu la reprend.

## Modes

Aventure, Hardcore, Défense du château, Survie, Contre-la-montre, Boss Rush, Entraînement, et multijoueur local de 2 à 4 joueurs (clavier et manettes).

Dans le menu principal, le bouton **🎮 Contrôles** permet de choisir le mode de jeu : Automatique, Clavier, Manette ou Écran tactile. Le choix est mémorisé, et les menus se pilotent aussi à la manette (stick pour choisir, A pour valider, B pour revenir).

## Nouveautés

- **Combat** : combos (plus de pièces), parade au bon moment (C, 🛡 ou roulade) qui renvoie les tirs et étourdit, coups critiques avec ralenti, monstres élites (rapide, explosif, bouclier, invisible).
- **Mondes** : 3 nouveaux mondes (banquise glissante, cité engloutie, îles flottantes) avec leurs boss, météo (pluie qui refroidit la lave, orage, brouillard, neige), cycle jour/nuit, musique propre à chaque monde.
- **Progression** : forge pour fondre 2 armes, compagnons qui évoluent, bestiaire, quêtes du vieux sage, montures (cheval, slime géant · G / 🐴).
- **Village** : pêche, tir à l'arc, course de slimes.
- **Modes** : défi du jour, versus en multijoueur, boss toutes les 5 vagues en survie, 11 boss en Boss Rush.

## Commandes (clavier)

- ZQSD / WASD : se déplacer · Espace : sauter · J / K : attaquer
- Maj / L : roulade · 1 / 2 / 3 : pouvoirs · X : furie
- R : arc · B : poser un bloc · E : village / boutique
- C : parade · G : monture
- V : caméra · M : son · Échap : pause

Sur téléphone : joystick à gauche, boutons à droite.
