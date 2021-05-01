
## Fonctionnement du projet

### Lancement

Lors du lancement de l’application, un certain nombre de question vous seront posées afin de configurer l’affichage.
Dans un premier temps, la taille de la fenêtre va vous être demandée (en pixels). *Pour que l’utilisation soit la plus agréable possible, je vous conseille de mettre la plus grande taille que vous pouvez* (la taille de votre écran, moins quelques pixels, car la barre de titre prend quelques pixels).
Puis, il vous sera demandé la taille de la grille en `x` et en `y`. Ici, il faut renseigner le nombre de case souhaité. Ces nombres sont limités à vingt (ce qui fait quand même maximum 400 cases).
Enfin, il vous sera demandé le nombre de proies et le nombre de prédateur que vous souhaitez pour l’initialisation, il faut donc que le nombre d’individus (nombres proies + nombres prédateurs) soit inférieur aux nombres de cases dans la grille. Ce nombre va, bien évidement, évoluer et pourra être modifier manuellement par la suite.

### Représentation de l’écosystème

Le système utilise des images de couleur différentes afin de représenter les proies et les prédateurs.

**Les proies sont représentées par la couleur rouge, les prédateurs par le bleu.**

Pour chaque type d’individus, il y a deux symboles :
- le symbole « ♂ » qui représente les mâles.
- le symbole « ♀ » qui représente les femelles.

Enfin, plus la couleur est vive, plus l’individu est vieux (il n’y a que deux niveaux de couleurs).

### Les autres éléments de la fenêtre

En plus de l’écosystème (qui se trouve en bas à gauche), Il y a également un graphique (en haut à gauche) qui permet de suivre graphiquement le nombre de proies et de prédateurs, ce graphique se mettra automatiquement lors de l’évolution de l’écosystème. Un ensemble de bouton est présent sur la droite afin de pouvoir modifier les paramètres d’évolution de l’écosystème.

## Configuration

Les boutons sont un moyen graphique de modifier un certain nombre de paramètre de l’écosystème.

### Description des boutons

Chaque groupe de boutons (« + » et « - », représenté par la structure `NumberInput`) permet d’ajouter et d’enlever une valeur à un élément ou un paramètre de l’écosystème. Voici le descriptif complet de chaque bouton (de haut en bas).

| Contenu de l’entrée                   | Description de l’entrée | Valeur par défaut | Constante de configuration associé |
| ------------------------------------- | ----------------------- | ----------------- | ---------------------------------- |
| Nombre de génération par round        | Permet de contrôler de combien de génération (de mise à jour de l’écosystème) va être effectué à chaque clique sur le bouton « commencer la simulation ». | `20`             | `GENERATION_PER_ROUND`            |
| Pourcentage mange prédateur           | Permet de contrôler le pourcentage de change qu’un prédateur mange une proie *dans le cas où il est dans la capacité d’en manger une* (voir [Règle du système](https://github.com/Da-max/grapic/wiki/R%C3%A8gles-du-syst%C3%A8me)). | `50` | `PERCENT_EAT[2]` |
| Pourcentage de reproduction prédateur | Permet de contrôler le pourcentage de chance qu’un prédateur se reproduise, dans le cas où il est dans la capacité de se reproduire. | `50` | `PERCENT_DEAD[2]` |
| Pourcentage de mort prédateur         | Permet de contrôler le pourcentage de chance qu’un prédateur meure s’il est concerné. | `25` | `PERCENT_DEAD[2]` |
| Durée de vie prédateur                | Permet de contrôler le nombre de génération avant que le prédateur soit considéré comme vieux (et donc que le « pourcentage de mort prédateur » rentre en compte). | `6` | `LIFE_DURATION[2]` |
| Durée de jeûne prédateur              | Contrôle la durée maximale de jeûne d’un prédateur. (et donc que le « pourcentage de mort prédateur » rentre en compte) | `3` | `YOUTH_DURATION[2]` |
| Nombre de prédateur                   | Contrôle le nombre de prédateur dans l’écosystème. | *choisi par l’utilisateur* | Pas de constante |
| Pourcentage de reproduction proie     | Permet de contrôler le pourcentage de chance qu’une proie se reproduise, dans le cas où elle est dans la capacité de se reproduire. | `50` | `PERCENT_DEAD[1]` |
| Pourcentage de mort proie             | Permet de contrôler le pourcentage de chance qu’une proie meure si elle est concernée. | `25` | `PERCENT_DEAD[1]` |
| Durée de vie proie                    | Permet de contrôler le nombre de génération avant que la proie ne soit considérée comme vieille (et donc que le « pourcentage de mort proie » rentre en compte). | `12` | `LIFE_DURATION[1]` |
| Durée de jeûne proie                  | Contrôle la durée maximale de jeûne d’un prédateur (et donc que le « pourcentage de mort prédateur » rentre en compte). | `10` | `YOUTH_DURATION[1]` |
| Nombre de proie                       | Contrôle le nombre de proie dans l’écosystème. | *choisi par l’utilisateur* | Pas de constante |


Enfin, il y a le bouton « Commencer la simulation » qui lance un round et donc un certain nombre de génération (`20` par défaut).

**Toutes les valeurs modifiables (et même plus) sont visibles au-dessus du menu.** 

### Configuration via les constantes

Il est également possible de configurer l’écosystème et la fenêtre via les constantes citées ci-dessus, mais également d’autres, par exemple : 
- `GRID_WITH` : afin de faire une grille plus grande que la limitation actuelle.
- `BASE_DIR_IMG` : afin de changer les images de place.
- `MENU_LABEL` : afin de modifier les textes dans le menu.