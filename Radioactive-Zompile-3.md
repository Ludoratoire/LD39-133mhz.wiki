# Sommaire
* [Résumé](#résumé)
* [Univers du jeu simulé](#univers-du-jeu-simulé)
    * [Personnage principal](#personnage-principal)
    * [Lieux](#lieux)
* [Mécaniques](#mécaniques)
    * [Contrôles du personnage principal](#contrôles-du-personnage-principal)
    * [Les niveaux](#les-niveaux)
* [Interactions avec la console](#interactions-avec-la-console)

# Résumé
RZ3 est un jeu de plateformes exigent, avec un personnage joueur aux capacités restreintes (saut, attaque) devant traverser des niveaux remplis d'ennemis et de pièges de tout genre.

# Univers du jeu simulé
RZ3 se situe dans un univers post-apocalyptique. Suite à une catastrophe, le monde s'enlise dans l'hiver nucléaire. Votre personnage, un des rares survivants, arpente des lieux ravagés par la tempête nucléaire et infestés de zompile, terribles résidus d'humains zombifiés par leur propre source d'énergie, à la recherche de son chien.

## Personnage principal
**@TODO : va falloir lui trouver une histoire.**

## Lieux
### Le bunker
### L'extérieur
### La ville

## Ennemis et pièges
### Les Zompiles

# Mécaniques

## Contrôles du personnage principal
### Déplacements
Comme tout plateformer qui se respecte notre personnage est capable de se déplacer horizontalement et de sauter, afin d'atteindre les différentes zones du niveau.
* Déplacement horizontal : 20 pixels / s, pas d'accélération (0 ou max speed)
* Saut : 40 pixels de haut, contrôle aérien, saut en cloche ?
### Attaque
**@TODO à compléter**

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

**@TODO : Liste non exhaustive, à compléter**

# Interactions avec la console