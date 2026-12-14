---
name: design-simulateur
description: Direction artistique du simulateur retraite 2027 (« la une » : encre noire, grotesque de presse, couleur réservée aux courbes). À lire avant toute modification visuelle d'index.html ; liste les empreintes d'interfaces générées par IA à ne pas réintroduire et la vérification à faire avant publication.
---

# Design du simulateur

Avant de toucher au CSS, au balisage ou aux textes d'`index.html` :

1. Lire `DESIGN.md` à la racine du dépôt. Il fait foi.
2. Réutiliser les variables existantes (`--ink`, `--ink2`, `--rule`, `--s1` à `--s3`, `--xs` à `--xxl`, `--head-w`, `--head-track`). N'ajouter ni couleur, ni police, ni valeur d'espacement hors échelle.

Interdits, sauf demande explicite de l'utilisateur :

- toute autre couleur d'interface que l'encre et le vert sapin `--acc` (réservé au bouton principal, à l'onglet actif, à l'étape en cours et à la manchette) ;
- ombres, dégradés, verre dépoli, halos, points ou badges animés ;
- émojis et icônes ;
- cartes, cadres imbriqués sur plus de deux niveaux, filet coloré à gauche ;
- un second bouton plein sur le même écran ;
- une couleur de courbe qui change selon la vue, ou une nouvelle couleur de série sans passer le validateur de palette.

Après la modification :

- repasser la grille « Vérification avant publication » de `DESIGN.md` ;
- regarder la page à 1 400 px et à 375 px, en clair et en sombre ;
- si une règle de `DESIGN.md` doit changer, la changer dans ce fichier dans le même commit.
