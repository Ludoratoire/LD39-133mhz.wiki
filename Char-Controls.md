ID : #1
# Titre : Saut sur place

### Résumé : 

En tant que personnage principal du jeu, je souhaite pouvoir effectuer un saut surplace.

### Notes : 
* Gravité : 100 / Antigravite : 0

### Tests d’acceptances : 
* Appuyer sur le bouton saut faut sauter le joueur sur place : OK

ID : #2
# Titre : Saut en avançant

### Résumé : 

En tant que personnage principal du jeu, je souhaite pouvoir effectuer un saut en avançant

### Notes : 
* Gravité : 100 / Antigravite : 0

### Tests d’acceptances : 
* Saut en avançant : OK

ID : #3
# Titre : Saut sur une plateforme surélevée

### Résumé : 

En tant que personnage principal du jeu, je souhaite pouvoir effectuer un saut sur une plateforme surélevée.

### Notes : 
* Hauteur plateforme basse : 16px
* Hauteur plateforme moyenne : 32px
* Hauteur plateforme haute : 48px

### Tests d’acceptances : 
* Saut en avançant sur une plateforme basse (gravité 100) : OK
* Saut en avançant sur une plateforme moyenne (gravité 100) : OK
* Saut en avançant sur une plateforme haute (gravité 100) : KO
* Saut en avançant sur une plateforme haute (gravité 50) : OK
* ...


ID : #4
# Titre : Saut sur un ennemi

### Résumé : 

En tant que personnage principal du jeu, je souhaite pouvoir effectuer un saut sur un ennemi et le tuer.

### Notes : 
* Ennemi : zompile de base

### Tests d’acceptances : 
* Saut sur la tête d'un zompile : Le zompile meurt
* Saut sur la tête d'un zompile : L'énergie est récupérée