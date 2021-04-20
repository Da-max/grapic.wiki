# Règles de mon système

Mon système est actuellement très simple, en particulier, il ne comporte que trois type d’individus, des proie, des prédateurs et de l’herbe.

## Caractéristiques de chacun des types d’individus

### L’herbe

* Ne peut pas mourir.
* N’a pas besoin de se reproduire.
* Sert de nourriture à proie, elle est donc une source infini pour les proies.

### Les proies

* Mangent de l’herbe.
* Peuvent mourir de trois façons :
   * De faim
   * De vieillesse
   * En se faisant manger par un prédateur.
* Peut de reproduire.

### Les prédateurs

* Mangent des proies.
* Peuvent mourir de deux façons : 
    * De faim
    * De vieillesse
* Peut se reproduire.

## Règles de mon jeu

À chaque tour, des actions sont faîtes dans cette ordre, voici un résumé des règles qui s’appliquent à chacun des types.

### Les proies

* On regarde s’il y a une proie du genre différent à côté d’elle, que les deux ne se sont pas encore reproduit ce tour-ci, et qu’il y a une case vide autour de la proie :
    * → si oui, elles se reproduisent en fonction d’une probabilité (définis par les variables de configuration), une nouvelle proie est créée, sur la case vide trouvé avant, et elles ne pourrons plus se reproduire pour ce tour.
    * → si non, mais qu’une case vide a été trouvé, elle se déplace sur cette case *(TODO : son compteur de jeune revient à 0, car elle mange l’herbe sur cette case)*
    * → si aucune case n’a été trouvé, rien ne se passe.
* On vérifie si la proie n’est pas trop vieille ou trop affamé :
    * → si c’est le cas, en fonction d’une probabilité, elle meure (ou reste en vie). *(TODO : augmenter son compteur de vie et faire en sorte que plus elle est vieille, plus elle à de chance de mourir)*.
    * → si ce n’est pas le cas, elle reste en vie, et son compteur de vie et de jeune augmente de 1.

### Les prédateurs

* On regarde s’il y a une proie dans son entourage : 
    * → si c’est le cas, en fonction d’une probabilité, elle la mange, la case redevient de l’herbe, son compteur de jeune retombe à 0.
    * → sinon, elle prend le comportement d’une proie (sans la remise à zéro du compteur en cas de mouvement).

