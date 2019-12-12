### LAB 2412 1

# RAPPORT PROJET C

TANKS BATTLE

LAB 3040

```
GOUNOT Damien
```

## SOMMAIRE

- SOMMAIRE ________________________________________________________________________________________________________________
- SUJET ______________________________________________________________________________________________________________________
- PRINCIPE D’EXECUTION ________________________________________________________________________________________________
- Lancement ____________________________________________________________________________________________
- Choix du mode _________________________________________________________________________________________
- Initialisation de la carte __________________________________________________________________________________
- Déroulement de partie ___________________________________________________________________________________
- REPARTION DES TACHES _______________________________________________________________________________________________
- FONCTIONS & ALGORITHMES _________________________________________________________________________________________
- Load.c ________________________________________________________________________________________________
- Spawn.c _____________________________________________________________________________________________
- Contrôle.c ____________________________________________________________________________________________
- Tir.c _________________________________________________________________________________________________
- Generateur.c _________________________________________________________________________________________
- DIFFICULTES RENCONTREES ________________________________________________________________________________________
- SDL : Gestion des coordonnées ___________________________________________________________________________
- AMELIORATIONS POSSIBLES ________________________________________________________________________________________
- Mode 2 joueurs _______________________________________________________________________________________
- CONCLUSION ___________________________________________________________________________________________________________
- ANNEXES ________________________________________________________________________________________________________________
   - Figure 1 : Menu Principal ______________________________________________________________________________
   - Figure 2 : Mode Facile ________________________________________________________________________________
   - Figure 3 : Mode Difficile _______________________________________________________________________________
   - Figure 4 : map.txt ____________________________________________________________________________________
   - Figure 5 : collisions.txt ________________________________________________________________________________
   - Figure 6 : destruction.txt ______________________________________________________________________________
   - Figure 7 : Ecran Défaite _______________________________________________________________________________
   - Figure 8 : Ecran Victoire _______________________________________________________________________________
   - Figure 12 : Ennemi de niveau 1 _________________________________________________________________________
   - Figure 12 : Ennemi de niveau 2 _________________________________________________________________________
   - Figure 12 : Ennemi de niveau 3 _________________________________________________________________________
   - Figure 13 : Sprite de l’Herbe ____________________________________________________________________________
   - Figure 14 : Sprite de l’Eau _____________________________________________________________________________
   - Figure 15 : Sprite d’un Pont ____________________________________________________________________________
   - Figure 16 : Sprite d’un Mur de brique ____________________________________________________________________
   - Figure 17 : Sprite d’un rocher ___________________________________________________________________________
   - Figure 17 : Sprite d’un trou d’obus _______________________________________________________________________


# SUJET

```
L’objectif de ce projet est de programmer en langage C, un jeu de bataille de tanks.
```
Le but est d’éliminer tous les tanks ennemis tout en protégeant le petit oiseau (Titi).
Le projet est à réaliser obligatoirement en binôme (ancien & nouveau) sous environnement GNU/Linux.
L’affichage doit être effectué uniquement sur console.

Au lancement du jeu, le joueur doit pouvoir choisir entre deux modes de jeu :

- Facile : moins de tanks seront générés (ex. 15), les tanks avancent lentement, les tirs sont
moins fréquents, etc.
- Difficile : plus de tanks seront générés (ex. 30), les tanks avancent rapidement, les tirs sont
plus fréquents et plus rapides, plus de tanks ultra-blindés, etc.


# PRINCIPE D’EXECUTION

Lancement

Au lancement du programme, l’utilisateur est dans le menu principal (voir Figure 1 en Annexe) où il a la
possibilité de sélectionner la fonctionnalité qu’il souhaite utiliser :

- Mode Facile (Easy)
- Mode Difficile (Hard)

Pour sélectionner le mode facile, il suffit d’appuyer sur la touche E du clavier.
Pour sélectionner le mode difficile, il suffit d’appuyer sur la touche H du clavier.
La touche Echap quand à elle, est utilisable pour quitter l’exécution du programme.

Choix du mode

Le déroulement d’une partie est dans le principe, le même, quel que soit le mode choisi.
Cependant notons les spécificités propres à chaque mode.

Concernant le mode Facile : (voir Figure 2 en Annexe)

- Titi est protégé dans un Bunker
- Les ennemis sont uniquement de niveau 1
- Nombre d’ennemis inférieurs

Concernant le mode Difficile : (voir Figure 3 en Annexe)

- Titi n’est plus protégé, il est livré à lui même
- Les ennemis sont de niveau 1, 2 et 3
- Nombre d’ennemis supérieur (triplé)


Initialisation de la carte

C’est lors du lancement de la partie que la carte est initialisée.
Pour cette génération, il suffit de s’imaginer 3 Matrices de tailles identiques.
La première matrice (appelons la « map ») est utilisée pour générer les cases du plateau (l’aspect visuel).
La seconde matrice (appelons la « collisions ») est utilisée pour attribuer ou non une collision à une case.
Enfin la troisième matrice (appelons la « destruction ») est utilisée afin de définir si une case du terrain à la
possibilité d’être détruite.

Prenons l’exemple d’un fleuve, il ne peut être détruit, ainsi que la bordure de notre carte.
Un mur quant à lui possède une collision et peut être détruit. (NB : il en va de même pour les tanks et titi)

Tout est géré à partir de fichiers .txt (voir Figures 4, 5 et 6 en Annexe)

Le joueur ainsi que les tanks apparaissent sur la carte de façon aléatoire, il est cependant vérifié qu’il soit
impossible qu’ils apparaissent sur une case présentant une collision (et oui, il serait dommage d’apparaître
dans un mur ou au milieu de l’océan...)

Ils ne peuvent également pas apparaître sur un autre tank (car eux même possèdent leur propre collision !)


Déroulement de partie

Maintenant que tout a été correctement initialisé intéressons-nous au déroulement d’une partie.
Tout d’abord, il n’y a que 2 possibilités de finir une partie :

- Perdre (si Titi ou le joueur viennent à mourir) (voir Figure 7 en Annexe)
- Gagner (si le joueur détruit l’intégralité des tanks présents sur la carte) (voir Figure 8 en Annexe)

Il n’y a aucune possibilité de match nul.

Tout au long de la partie, chaque tank indépendamment les uns des autres vont se déplacer aléatoirement
sur la carte, ils auront un pourcentage de chance de tirer à chaque déplacement.

Leur portée de tir est fonction de leur niveau :

- Un Tank de niveau 1 (tank vert) tire sur la case en face de lui (voir Figure 9 en Annexe)
- Un Tank de niveau 2 (tank violet) tire jusqu’à 2 cases devant lui (voir Figure 10 en Annexe)
- Un Tank de niveau 3 (tank rouge) tire jusqu’à 3 cases devant lui (voir Figure 11 en Annexe)

Le joueur est initialisé comme étant un tank de niveau 2 afin de conserver un équilibrage correct.

Le joueur peut diriger son tank avec les touches fléchées, ou Z, Q, S, D, et tirer avec la barre d’espace.

A noter que si titi est en liberté au cours de la partie, il cherchera à s’enfuir.


# REPARTION DES TACHES

Pour organiser un travail il faut au préalable identifier l’ensemble des tâches qui lui sont liées, les planifier
et attribuer les responsabilités nécessaires à leur réalisation.
Une bonne organisation (individuelle et en équipe) permet au projet d’avancer.

Déléguer les différentes tâches dans un groupe permet de se libérer du temps pour solutionner les
éventuels problèmes qui pourraient découler du projet. Cela fait partie des avantages du travail d’équipe.

Comment avons-nous réparti le travail? Et à quel point cela influence notre efficacité?

```
Acteur principal Tâche Assistance
```
```
Damien Load.c
```
```
Jacky Spawn.c Damien
```
```
Damien Controle.c Jacky
```
```
Damien Tir.c Jacky
```
```
Damien main.c Jacky
```
```
Jacky generateur.c Damien
```
La supervision du travail individuel par les autres membres de l’équipe permet alors à chacun d'avoir une
vision globale du projet et de son fonctionnement.

Ainsi chaque personne est concernée et joue un rôle conséquent dans l'évolution du projet.

De cette façon, la répartition du travail se justifie et permet au projet une avancée efficace et organisée.


# FONCTIONS & ALGORITHMES

Nous allons dans cette partie nous intéresser aux principales fonctionnalités ainsi qu’à leur principe
algorithmique.

Load.c

Ce fichier source contient l’intégralité des fonctions nécessaires à l’initialisation de la carte.

Nous avons déjà introduit les 3 notions de la génération de la carte (texture, collision, case destructible ou
non ...) nous ne reviendrons pas sur ces notions.

En revanche expliquons le principe ;

```
1) Pour générer les textures de la carte, on vient lire dans le fichier « map.txt » caractère par caractère
que l’on vient charger en mémoire dans notre matrice de carte (Tableau 2 dimensions)
```
Dans ce fichier texte, si le caractère est :

- H : on vient charger la texture correspondant à de l’herbe (voir Figure 12 en Annexe)
- E : on vient charger la texture correspondant à de l’Eau (voir Figure 13 en Annexe)
- P : on vient charger la texture correspondant à un Pont (voir Figure 14 en Annexe)
- M : on vient charger la texture correspondant à un Mur de briques (voir Figure 15 en Annexe)
- A : on vient charger la texture correspondant à un Rocher (voir Figure 16 en Annexe)

```
2) Pour générer les collisions de la carte, on vient lire dans le fichier « collisions.txt » caractère par
caractère que l’on vient charger en mémoire dans notre matrice de collision (Tableau 2 dimensions)
```
Dans ce fichier texte, si le caractère est :

- C : on attribue une collision sur la case
- F : on n’attribue pas de collision sur la case


```
3) Pour générer le caractère destructible de la carte, on vient lire dans le fichier « destruction.txt »
caractère par caractère que l’on vient charger en mémoire dans notre matrice de destruction
(Tableau 2 dimensions)
```
Dans ce fichier texte, si le caractère est :

- D : la case est destructible
- I : la case est indestructible

A noter que pendant le développement nous avons codé un petit programme (generateur.c) qui prend en
argument ces 3 fichiers textes et nous génère collisions.txt et destruction.txt à partir de map.txt

Concernant l’affichage, connaissant la dimension en pixel d’une case, il est facile, à partir des
coordonnées (x,y) dans la matrice de la carte, de positionner les images des cases sur l’écran via la SDL.


Spawn.c

Ce fichier source contient l’intégralité des fonctions nécessaires à l’allocation mémoire ainsi que
l’apparition de toutes les entités en début de partie (joueur, tanks ennemis, titi)

Que ce soit pour le joueur, les tanks ennemis, ou pour titi le principe reste le même :

- On sélectionne aléatoirement une position sur la carte (x,y qui serviront à regarder la case
    correspondante dans notre matrice de collision)
- On regarde si la case sélectionnée possède une collision ou non
- Si ce n’est pas le cas, le joueur/tank/titi peut apparaître
- Sinon on sélectionne aléatoirement une autre position sur la carte (jusqu'à trouver une position sans
    collision)

Lors de l’apparition, la direction du joueur/titi/tank est définit sur le Nord (choix arbitraire), entités sont
orientées en conséquence vers le haut de l’écran.

On instance également le niveau des ennemis, ainsi que leur design et leur portée de tir (qui sont
directement liés à leur niveau)

Contrôle.c

Ce fichier source contient l’intégralité des fonctions nécessaires au déplacement du joueur, des tanks
ennemis et de titi.

Que ce soit pour le joueur, les tanks ennemis, ou pour titi le principe de déplacement reste le même :

- On connaît la position (x,y) de l’entité
- En fonction de la touche appuyée on regarde dans la direction associée
- On regarde sur la case suivante dans cette direction, s’il y a une collision
- Si tel est le cas la position du joueur reste inchangée
- S’il n’y avait pas eu de collision, la position du joueur aurait changé, on aurait affiché le joueur sur sa
    nouvelle case, on efface son ancienne position, et on affecte une collision sur sa nouvelle position.

Nous vous épargnions les subtilités de manipulation de la SDL afin de garantir un affichage correct.


Tir.c

Ce fichier source contient l’intégralité des fonctions nécessaires au tir du joueur ou des tanks ennemis.

Que ce soit pour le joueur ou les tanks ennemis le principe reste le même :

- On connaît la position (x,y) de l’entité
- On connaît la direction (N,S,E,W) de l’entité

Si le joueur (ou l’IA) décide de tirer :

- On tir dans la direction de l’entité (à une portée lui correspondant)

Si l’obus atterrit sur une case possédant une collision (et étant définie comme destructible) :

- On retire l’attribut de collision dans notre matrice de collision (à l’emplacement qui correspond à
    notre case)
- On ajoute dans notre matrice de carte que la texture associée à cette case est un trou d’obus (pour
    la gestion de l’affichage vue précédemment)
- Le trou d’obus est affiché (voir Figure 17 en Annexe)

Si la case est destructible et ne possède pas de collisions :

- On ajoute dans notre matrice de carte que la texture associée à cette case est un trou d’obus (pour
    la gestion de l’affichage vue précédemment)
- Le trou d’obus est affiché

Si la case est définie comme indestructible rien ne se passe.

Nous vous épargnions les subtilités de manipulation de la SDL afin de garantir un affichage correct.


Generateur.c

Ce fichier contient la fonction permettant de générer une matrice de collision et une matrice de
« franchissabilité » à partir de la matrice de la carte.

Le principe est très simple, en passant en argument les 3 fichiers texte, on vient lire dans le fichier de la
carte caractère par caractère.
En fonction du caractère lu, on vient écrire dans les deux autres fichiers et on y inscrit une donnée
cohérente.

Ainsi aucune chance de se tromper lors de la création de la carte!


# DIFFICULTES RENCONTREES

SDL : Gestion des coordonnées

En SDL, la position d’un objet est définie par 2 attributs dont les valeurs correspondent à un nombre
de pixels suivant 2 axes (x,y)

Or nous avons fait le choix de subdiviser la taille de notre fenêtre de jeu (pixel), en case de a*b pixels.
Comme évoqué précédemment, nous pouvons donc travailler en mémoire via des tableaux 2 dimensions,
et simplifier l’affichage à partir de ce processus.

Cependant il nous est arrivé de passer en indice de nos tableaux la position d’une entité (en pixel !)

Au lieu de passer la position en pixel suivant un axe divisé par le nombre de case suivant ce même axe

Ceci nous a valu plus d’une fois quelques violations de mémoire incompréhensibles sur le coup, mais à
force de débug et de réflexion, nous sommes parvenus à résoudre cet obstacle.


# AMELIORATIONS POSSIBLES

Mode 2 joueurs

Nous avons réalisé 2 modes de jeu, l’un facile l’autre difficile. Ces deux modes de jeux étaient
nécessaires pour espérer mener à bien ce projet, cependant nous aurions aimé pouvoir implémenter un
mode deux joueur (versus).
Chaque joueur possèderait son propre titi qu’il devrait défendre face au joueur adverse. On pourrait
même penser à une équipe de joueur vs une équipe d’IA, la collaboration entre les deux joueurs serait de
mise pour espérer gagner la partie, nombreuses sont les possibilités d’intégration...


# CONCLUSION

Ce projet ambitieux clôture les deux années d’enseignement que nous avons eu en langage C, il
reprend la quasi intégralité des concepts que nous avons étudiés, c’était un excellent défi personnel.

Nous sommes fiers du travail que nous avons accompli et du livrable que nous vous fournissons.
Le projet est bien évidemment perfectible, mais il faut savoir que la SDL est une notion totalement nouvelle

# pour nous, le projet fût donc extrêmement formateur de ce côté-là.


# ANNEXES

```
Figure 1 : Menu Principal
```
```
Figure 2 : Mode Facile
```

Figure 3 : Mode Difficile

```
Figure 4 : map.txt
```

```
Figure 5 : collisions.txt
```
Figure 6 : destruction.txt


```
Figure 7 : Ecran Défaite
```
Figure 8 : Ecran Victoire


```
Figure 12 : Ennemi de niveau 1
```
```
Figure 12 : Ennemi de niveau 2
```
```
Figure 12 : Ennemi de niveau 3
```
```
Figure 13 : Sprite de l’Herbe
```
```
Figure 14 : Sprite de l’Eau
```
```
Figure 15 : Sprite d’un Pont
```
Figure 16 : Sprite d’un Mur de brique

```
Figure 17 : Sprite d’un rocher
```
```
Figure 17 : Sprite d’un trou d’obus
```

