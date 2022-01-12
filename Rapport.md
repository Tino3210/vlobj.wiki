# Rapport projet compilateur- VLOBJ
## Introduction
Dans le cadre du cours compilateur, un projet doit être réalisé regroupant les connaissant apprises durant le semestre. Le nom du projet est VLOBJ. C'est un compilateur qui doit convertir du vlobj qui est un langage créer pour le projet en deux fichier, .obj et .mtl qui sont lisible par des logiciels de modélisation 3D comme Blender. Le but du vlobj est de pouvoir créer, positionnera et changer taille et couleur des cubes ou pyramides. 

## Développement
Ce chapitre décrit en détail toutes les phases du développement de ce projet.

### VLOBJ
Voici, les différentes possibilités de syntaxe qu'offre le VLOBJ.

#### L'assignation
L'assignation de variable est possible avec le symbole "=)". Une variable accepte que des nombres ou des chaînes de caractère englobé d'une apostrophe.
```vlobj
x =) 2;
name =) 'bleu'
```

#### Incrémentation/Décrémentation
Il est possible d'incrémenter ou décrémenter un nombre dans une variable de 1. Le symbole pour ajouter est "+_+" et pour réduire "-_-".
```vlobj
x =) 0;
x+_+;
x-_-
```

#### Les formes
Le vlobj permet de créer deux formes, le cube et la pyramide. Les mot clefs sont "Square(arguments)" et "Pyramid(arguments)". Voici les arguments, la position (x,y,z), la taille et le nom d'une couleur. Si le dernier argument n'est pas renseigner la frome n'aura pas de couleur.

```vlobj
Square(1,1,1,2,'bleu'); #Cube positionner en (1,1,1) de taille 2 et de couleur bleu
Pyramid(5,5,5,1) #Pyramide positionner en (5,5,5) de taille 1 et sans couleur
```

Il est possible aussi de créer une forme aléatoirement. Avec le symbole "xS(arguments)", une forme aléatoire entre le cube et la pyramide est créer. Les arguments restes les même que précédemment.

```vlobj
xS(2, 4, 5, 2, 'red')
```

#### Les tests
Il est possible d'effectuer un test et donc de réaliser une partie de code ou une autre. Le symbole équivalent au "if" est ":/" et le "else" reste le même. Les conditions possible sont "==", ">" et "<".

```vlobj
:/(2 == 2):(
   xS(2,2,2,5)
):else:(
  Square(1,1,1,2,'bleu')
:)

```

## Résultats obtenus
## Conclusion
