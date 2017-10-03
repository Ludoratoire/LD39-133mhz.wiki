# Conventions de nommage
1. Tous les noms (dans le code, dans les noms des fichiers, ...) doivent être en anglais
2. Un nom doit toujours faire référence à la même entité et chaque entité devrait n'avoir qu'un seul nom quelque soit le contexte (code ou ressource)
3. Les fichiers et dossiers du projet ont des noms en minuscules
4. Si le nom est composé de plusieurs mots, ceux-ci doivent être séparés pars des `_` (ex : `mon_nom_de_fichier.txt`)
5. Dans la mesure du possible, si les éléments du nom caractérise l'entité référencée, ceux-ci doivent aller du plus générique au plus précis (ex : `personnage_ennemi_niveau1_piece1.png` )

# Conventions de codage
1. Tous les commentaires sont en anglais
2. Toutes les classes sont commentées avec `///`
3. Toutes les méthodes sont commentées avec `///` (y compris les méthodes utilitaires) et les commentaires explicitent le rôle de la méthode
4. Ajouter des commentaires au sein des méthodes pour décrire l'implémentation des algorithmes 
5. Séparer les blocs d'instructions par des lignes vides. Le bloc débute par un commentaire suivi des instructions correspondantes
6. Donner une explication au rôle de chaque paramètre sous forme de commentaire `///`, sans se contenter d'indiquer le nom du paramètre
7. Les classes sont partitionnées en régions qui suivent la logique fonctionnelle et non la logique technique (éviter le découpage suivant : constructeurs, données, événements, méthodes).
8. Les méthodes complexes sont partitionnées en régions
9. Pas de code mort archivé
10. Eviter le code dupliqué ; mais ne créer des méthodes génériques que si cela s'avère utile et fiable
11. Effacer les directives d'importation inutiles
12. La compilation ne doit pas générer d'avertissement
13. Toutes les chaînes/labels sont répertoriés dans des fichiers de ressources
14. Eviter les tautologies (si a est vrai = vrai alors)
15. Utiliser la convention d'écriture [Camel case](https://fr.wikipedia.org/wiki/Camel_case) : 
    * lower camel case pour les attributs, les variables locales et les paramètres (ex : `var maVariable;`)
    * upper camel case pour les méthodes, propriétés, classes et interfaces (ex : `void MaFonction() { ... }`)
    * préfixé par `_` pour les membres (attributs ou méthodes) privés (ex : `private void _MaFonctionPrivee() { ... }` , `protected int _maVariablePrivee;`)
    * upper camel case préfixé par `s` pour les membres statiques (ex : `public static void sMaFonctionStatique() { ... }` , `private static int _sMaVariablePriveeStatique;`)
    * préfixé par `I`pour les interfaces (ex : `interface IMonInterface`)