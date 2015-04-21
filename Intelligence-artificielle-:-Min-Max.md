# Intelligence artificielle
Mr Urunuela : "La difficulté du puissance 4, viens surtout de l'IA"
![Fred-MinMax](https://38.media.tumblr.com/3341b68306cd7640173cb8ae1d64dc0b/tumblr_mozxejqUTN1swqz22o1_500.gif)

## Définition
L'intelligence artificielle est l'intelligence des machines et des logiciels. C'est une discipline scientifique qui recherche des méthodes de création ou simulation de l'intelligence.

Dans le cadre de notre projet de puissance 4, il va nous être nécessaire de mettre en place une intelligence artificielle, capable de reproduire les déplacements d'un joueur au puissance 4 avec un niveau définis (ici : beginner, intermediate et advanced)

## Principe
Le puissance 4 est un jeu de type déterministe et dont les informations sont parfaites : c'est à dire qu'aucune informations ne nous ai caché. Ainsi, les positionnements futurs probables adoptés par le joueur adverse peuvent être calculés à l'avance.

**Notre intelligence artificielle se base sur l'algorithme du Min-Max**.
Un puissance 4 possède _10^13 possibilitées de jeu_. Afin de ne pas surcharger le processeur du smartphone, nous avons définis 3 niveaux de jeu : 
* Beginner
* Intermediate 
* Advanced 

ces niveaux seront différenciés dans notre IA par un niveau de profondeur dans la recherche. C'est à dire que notre IA sera limité selon le niveau choisis sur le nombre de coups qu'elle pourra calculer à l'avance.

## Algorithme Min-Max

L'algorithme minimax est un algorithme qui s'applique à la théorie des jeux1 pour les jeux à deux joueurs à somme nulle (et à information complète) consistant à minimiser la perte maximum (c'est-à-dire dans le pire des cas). 

L'algorithme minimax est très simple : **on visite l'arbre de jeu pour faire remonter à la racine une valeur**.

![MinMax](http://upload.wikimedia.org/wikipedia/commons/a/a9/Min_Max_Sample_2.png)

Dans le schéma ci-dessus, les nœuds gris représentent les nœuds joueurs et les bleus les nœuds opposants. Pour déterminer la valeur du nœud A, on choisit la valeur maximum de l’ensemble des nœuds B (A est un nœud joueur). Il faut donc déterminer les valeurs des nœuds B qui reçoivent chacun la valeur minimum stockée dans leurs fils (nœuds B sont opposants). Les nœuds C sont des feuilles, leur valeur peut donc être calculée par la fonction d’évaluation.

Le nœud A prend donc la valeur 5. Le joueur doit donc jouer le coup l’amenant en B2. En observant l’arbre, on comprend bien que l’algorithme considère que l’opposant va jouer de manière optimale : il prend le minimum. Sans ce prédicat, on choisirait le nœud C1 qui propose le plus grand gain et le prochain coup sélectionné amènerait en B1. Mais alors on prend le risque que l’opposant joue C3 qui propose seulement un gain de 3.

[Read More : MinMax](http://fr.wikipedia.org/wiki/Algorithme_minimax#Principe)

## Fonction d'évaluation

* Case impaire : est une case qui appartient à un une ligne impaire (1,3,5)
* Case paire: est une case appartenant à une ligne paire (2,4,6)
* Menaces: une menace est un groupe de 3 jetons de la même couleur qui a sa 4ème case vide et dont la case sous cette case est aussi vide
* Menace impaire: une menace dont la case vide est impaire
* Menace paire: une menace dont la case vide est paire
* Si Rouge (premier joueur) a une menace impaire et Jaune ne peut pas connecter 4 jetons 4 jetons ailleurs. Rouge gagnera.
* Si Jaune (second joueur) a une menace paire et Rouge ne peut pas connecter 4 jetons ailleurs, Jaune gagnera.
* Au début du jeu, il est avantageux de jouer dans la colonne centrale.


## Algorithme

![Fred-MinMax](http://cdn.meme.am/instances/500x/61485613.jpg)