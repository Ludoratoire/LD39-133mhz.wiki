# Conventions de nommage

# Conventions de codage
1. Toutes les classes sont commentées avec `///`
2. Toutes les méthodes sont commentées avec `///` (y compris les méthodes utilitaires) et les commentaires explicitent le rôle de la méthode
3. Ajouter des commentaires au sein des méthodes pour décrire l'implémentation des algorithmes 
4. Séparer les blocs d'instructions par des lignes vides. Le bloc débute par un commentaire suivi des instructions correspondantes
5. Donner une explication au rôle de chaque paramètre sous forme de commentaire `///`, sans se contenter d'indiquer le nom du paramètre
6. Les classes sont partitionnées en régions qui suivent la logique fonctionnelle et non la logique technique (éviter le découpage suivant : constructeurs, données, événements, méthodes).
7. Les méthodes complexes sont partitionnées en régions
8. Pas de code mort archivé
9. Eviter le code dupliqué ; mais ne créer des méthodes génériques que si cela s'avère utile et fiable
10. Effacer les directives d'importation inutiles
11. La compilation ne doit pas générer d'avertissement
12. Toutes les chaînes/labels sont répertoriés dans des fichiers de ressources
13. Eviter les tautologies (si a est vrai = vrai alors)
14. Utiliser la convention d'écriture [Camel case](https://fr.wikipedia.org/wiki/Camel_case) : 
    * lower camel case pour les attributs, les variables locales et les paramètres (ex : `var maVariable;`)
    * upper camel case pour les méthodes, propriétés, classes et interfaces (ex : `void MaFonction() { ... }`)
    * préfixé par `_` pour les membres (attributs ou méthodes) privés (ex : `private void _MaFonctionPrivee() { ... }` , `protected int _maVariablePrivee;`)
    * upper camel case préfixé par `s` pour les membres statiques (ex : `public static void sMaFonctionStatique() { ... }` , `private static int _sMaVariablePriveeStatique;`)
    * préfixé par `I`pour les interfaces (ex : `interface IMonInterface`)