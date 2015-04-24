# Modèle du Puissance 4

## Diagramme de classe

![Diagramme de classe](http://zupimages.net/up/15/17/yxpg.png)

## Algorithme/Modèle

### World
L'environnement global de notre jeu sera instancié par une classe World.
Celle-ci se composera de : 
- une hauteur "height" (par défaut 6)
- une largeur "width" (par défaut 7)
- un tableau d'objet "Space".
- un compteur "turn" qui sera notre compteur de tour

Cette classe aura pour rôle de vérifier sa grille afin de déterminer si un gagnant est présent.

Elle définit les méthodes :
- Une fonction checkVictory qui ne prend pas de paramètre en entrée et retourne un boolean
Cette vérification sera faite grâce à une méthode static 'checkVictory' qui prendra en  paramètre le dernier 'Space' occupé et renverra un boolean.
- Une fonction getNextSpaceAvailable qui prends en paramètre un entier x et qui retourne un objet Space.

### Space
Notre monde possède des Space. Un space est un espace qui peut être vide ou remplis d'un jeton jaune ou noir.
Cela se traduit pas la classe Space qui possède les attributs suivants :
- un attribut unique "id"
- une position en X "x", la largeur
- une position en Y "y", la hauteur
- un Token "content" initialisé à null lorsque la case est vide

- Elle possède également une méthode isAvailable() retournant un boolean qui permettra de check si une case est disponible ou non.

### Player
La classe Player représente un joueur. Elle possède :
- un attribut unique "id"
- un Enum Level comprenant ["No", "Beginner", "Intermediate", "Advanced"] 
- une liste de Token "tokens"

Dans le cas d'un Jeu en mode "Joueur vs Joueur" Ce niveau sera forcément mis à "No". En mode "Joueur vs IA" cet énumération nous permettra  de définir le niveau de profondeur que l'on utilisera dans l'algorithme MinMax.

- Egalement cette classe définit la procédure placeToken qui prends en paramètre un entier y qui représente la colonne ou le joueur veut placer son jeton.

### Token
La classe Token représente un jeton de puissance 4. il possède:
- un attribut unique "id"
- un Enum Color comprenant ["Jaune", "Rouge"]

###Diagramme d'instance
![](http://zupimages.net/up/15/17/yo5l.png)