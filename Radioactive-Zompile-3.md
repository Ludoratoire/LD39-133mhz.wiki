# Sommaire
* [Résumé](#résumé)
* [Univers du jeu simulé](#univers-du-jeu-simulé)
    * [Personnage principal](#personnage-principal)
    * [Lieux](#lieux)
* [Mécaniques](#mécaniques)
    * [Batterie](#batterie)
    * [Contrôles du personnage principal](#contrôles-du-personnage-principal)
    * [Les niveaux](#les-niveaux)
* [Interactions avec la console](#interactions-avec-la-console)

# Résumé
RZ3 est un jeu de plateformes exigent, avec un personnage joueur aux capacités restreintes (saut, attaque) devant traverser des niveaux remplis d'ennemis et de pièges de tout genre.

# Univers du jeu simulé
RZ3 se situe dans un univers post-apocalyptique. Suite à une catastrophe, le monde s'enlise dans l'hiver nucléaire. Votre personnage, un des rares survivants, arpente des lieux ravagés par la tempête nucléaire et infestés de zompile, terribles résidus d'humains zombifiés par leur propre source d'énergie, à la recherche de son chien.

## Personnage principal
**@TODO : va falloir lui trouver une histoire.**
Trouver une raison pour laquelle il est le seul survivant... il était retenu prisonnier dans une cellule très spéciale et ironie du sort il est le seul rescapé et il va tenter de sauver le monde ?

## Lieux
### Le bunker
**@TODO Lore à écrire**
### L'extérieur
**@TODO Lore à écrire**
### La ville cyberpunk
**@TODO Lore à écrire**

## Ennemis et pièges
### Les Zompiles
**@TODO Ennemis rencontrés dans le bunker et à l'extérieur. Lore à écrire**
* Zompile : ennemi tuable en lui sautant dessus. Il se déplace selon un chemin de patrouille et attaque le joueur dès qu'il l’aperçoit. Le contact avec un Zompile fait perdre 5% de la jauge de batterie.
* Zompile casqué : Zompile qui ne peut être tué en lui sautant dessus.
* Zompile suicidaire : Zompile qui fonce sur le joueur et explose au premier obstacle rencontré (joueur inclut), fait perdre 20% de la jauge d'énergie si touche le joueur, demande d'être réactif.

### Les Pilleurs
**@TODO Ennemis rencontrés dans la ville et à l'extérieur. Lore à écrire**
* Pilleur : ennemi qui attaque à distance ou au corps à corps. Même comportement que le Zompile.
* Pilleur en armure : équivalent du Zompile casqué

Suggestion : Le pilleur draine progressivement l'énergie de la combinaison du joueur dans un certain périmètre ? Un genre de vampire nucléaire.. Demande au joueur d'aller le buter rapidement et de prendre des risques.

### Les pièges
* Trou : Zone de danger qui tue instantanément. Le personnage tombe dedans et meurt.
* Piège type lance-flamme : piège qui génère une zone de danger par intermittence
* Piège type lave : une zone de danger au sol
* Piège type pique : une zone de danger au sol par alternance
* Piège écraseur : une porte qui se ferme par alternance, tuant le joueur sur le coup
* Piège flottant : une zone de danger avec pattern de déplacement

# Mécaniques

## Batterie
* Le personnage est dans une combinaison alimentée par une batterie.
* Sa batterie diminue lentement au cours du temps.
* Chaque fois qu'il subit des dégâts la batterie diminue.
* Certaines capacités d'ennemi font perdre de la batterie.
* Certains mouvements / capacités du personnage consomme de la batterie.
* Battre un ennemi redonne de la batterie.
* Des recharges peuvent être trouvées et redonnent de la batterie.
* Si la batterie tombe à plat, le joueur meurt.

## Contrôles du personnage principal
### Actions standard
Comme tout plateformer qui se respecte notre personnage est capable de se déplacer horizontalement et de sauter, afin d'atteindre les différentes zones du niveau.
* Déplacement horizontal : 20 pixels / s, pas d'accélération (0 ou max speed)
* Saut : 40 pixels de haut, contrôle aérien, saut en cloche ?

### Capacités de la combinaison
La combinaison possède une réserve d'énergie nucléaire qui permet au joueur d'activer différentes capacités au prix d'une réduction de la jauge d'énergie.
* Double saut : 40 pixels de haut, contrôle aérien, saut en cloche. S'active automatiquement lorsque le joueur appuie une seconde fois sur le bouton saut avant d'avoir réceptionné le premier saut.
* Jetpack / Projection / Dash : Projette le personnage dans une direction guidée par le joueur, de façon continue tant que le joueur laisse le bouton saut appuyé une seconde fois après avoir effectué le saut. Coûte vite beaucoup d'énergie donc s'utilise avec parcimonie.
* Beam : Tirer un rayon d'énergie nucléaire vers un ennemi dans une direction choisie. Utile contre certains ennemis qu'on ne peut pas tuer avec le saut par exemple.
* Wave : Emettre une onde d'énergie nucléaire pour détruire tous les ennemis visible de l'écran. Consomme une grande quantité d'énergie mais pour en regagner potentiellement beaucoup. Prend un peu de temps à canaliser.
* Bottes magnétiques : possibilité de coller au mur (pas au plafond) et de déplacer dessus / de sauter.

### Attaques
* Attaque par saut : si le personnage saute sur certains ennemis il peut les tuer ainsi.
* Attaque par l'environnement : le personnage peut utiliser certains éléments du niveau contre ses ennemis.
* Attaque par capacité : Le personnage peut utiliser certaines capacités pour détruire les ennemis (beam, wave)

## La pause
Afin de permettre un équilibre entre un rythme de jeu dynamique et un retour a la console (theorycraft) fréquent, le jeu se met en pause automatiquement lorsque le joueur accède à la console. 

## Les niveaux

### Catégories d'élément de niveau
Chaque niveau est un ensemble de pièces ayant des propriétés différentes
* Sol : élément de base permettant de soutenir le personnage pour ne pas qu'il tombe. Le joueur ne peut pas se retrouver en dessous de cet élément.
* Mur : élément de base permettant de bloquer la progression horizontale du joueur
* Porte : mur qui peut s'ouvrir sous certaines conditions
* Plateforme : élément similaire au sol mais pouvant se trouver en l'air. Les plateformes ont les propriétés suivantes :
    * une plateforme peut être traversé depuis le bas, depuis le haut, les deux ou pas du tout
    * une plateforme peut avoir un pattern de déplacement ou pas
    * une plateforme peut disparaître selon certaines conditions (temps, rythme, contact avec le joueur)
* Zone de danger : une zone qui inflige des dégâts au joueur s'il entre en contact avec.
    * Zone de danger mobile : une zone de danger ayant un pattern de déplacement.
* Projecteur : un élément qui lance un projectile (potentiellement dangereux, mais peut lancer des plateformes aussi)
* Déclencheur : zone qui déclenche un script quand le joueur entre en contact avec
* Début : marqueur de la position de départ du joueur
* Fin : marqueur de fin de niveau

# Interactions avec la console
A tout moment, le joueur peut décider d'accéder à la console du LudOS pour modifier les paramètres de jeu dynamiquement contre de la puissance processeur disponible. (Mhz)

## Liste des commandes
### ANTIGRAVITY
Augmenter l'antigravité permet de faire des plus grands sauts / dashs et de franchir certains obstacles.
Une antigravité de 0 revient à avoir une gravité normale.
Une antigravité de 100 revient à diviser par (4) la force de gravité.
 * Echelle : 0 - 100
 * Défaut : 0
 * Unité : antinewton
 * Coût/unité : 1Mhz.

### ANTISCROLLING
Augmenter l'antiscrolling permet de réduire la vitesse de défilement de l'écran de jeu et de prendre plus le temps pour certains obstacles.
Un antiscrolling de 0 revient à aucun scrolling horizontal.
Un antiscrolling de 5 revient à un scrolling horizontal d'une vitesse de 5*(2)px / seconde
* Echelle : 0 - 5
* défaut : 5
* unité : pixel
* coût/unité : 10Mhz
 

