# Direction artistique

Le simulateur doit se lire comme un **bulletin officiel** ou une note de conjoncture imprimée, pas comme un tableau de bord généré à la chaîne. Ce document fixe la direction et les règles ; toute modification de l'interface, faite à la main ou par une IA, s'y conforme.

## Identité

| Élément | Choix |
|---|---|
| Fond | Blanc (`#ffffff`) ; nuit `#0d1416` |
| Encre | `#14161a`, secondaire `#555e66` |
| Accent unique | Bleu-vert profond `#0b5d63` (bandeau, bouton principal, liens) |
| Filets | Gris `#d8dde0` ; filet d'encre pour ouvrir une section |
| Titres et grands chiffres | Libre Caslon Text, 400 |
| Texte et interface | Schibsted Grotesk (police de presse), chiffres tabulaires |
| Texture | Motif gravé en lignes ondulées (façon titre ou billet) dans le bandeau, à 8 % d'opacité |
| Courbes | Loi actuelle `#008f99`, LFI `#c2410c`, RN `#2b59c3`, validées pour le daltonisme, toujours nommées en bout de courbe |

Espacements : uniquement l'échelle 4 · 8 · 16 · 24 · 40 · 64 px (variables `--xs` à `--xxl`). Rayon unique de 3 px.

## Règles anti-« slop »

D'après *How to de-slopify your designs* (Maya Brennan, UX Collective, 2026). Chaque tic de la grille et ce que nous faisons à la place :

| Tic à éviter | Ici |
|---|---|
| Boutons en dégradé ou lumineux | Aplats seulement. Un seul bouton plein par écran (Continuer, Copier le lien, Voir les résultats) |
| Émojis en guise d'icônes | Aucun émoji, aucune icône décorative |
| Ombres portées lourdes | Aucune ombre. Le bouton flottant mobile est détaché par un liseré de la couleur du fond |
| Mise en page banale et centrée | Grille éditoriale : sommaire numéroté des étapes à gauche du questionnaire ; courbe aux deux tiers, colonne de chiffres au tiers |
| Texte bavard, écran trop dense | Une ligne d'aide par champ ; les explications longues sont repliées (« Où trouver ce chiffre ? »). Trois chiffres par scénario, pas plus |
| Tout enfermé dans des cartes | Filets horizontaux, pas de cartes, pas de panneaux colorés |
| Verre dépoli (glassmorphism) | Jamais |
| Composants très arrondis, pastilles | Rayon de 3 px partout |
| Espacements incohérents | Échelle d'espacement unique (voir plus haut) |
| Polices par défaut | Paire empattement de labeur + grotesque de presse ; ni Inter ni police système en titre |
| Pas de hiérarchie visuelle | Trois niveaux de contrôles : bouton plein (action principale), barre segmentée (choix de stratégie), bascules texte soulignées (personne, unité) |
| Couleurs par défaut des bibliothèques de graphiques | Palette propre, validée, une couleur par scénario quelle que soit la vue |
| Violet, indigo, ambre éteint | Absents de la palette |
| Halos et bulles de dégradé décoratives | Jamais |
| Rien d'organique ni de texturé | Motif gravé dans le bandeau ; titres à empattements |
| Bordure latérale colorée sur tout | Seul l'encart de partage porte un filet d'encre à gauche |
| Animations flottantes gratuites | Seulement l'ouverture du panneau mobile, coupée si l'utilisateur réduit les animations |
| Néon sur fond sombre | Accent atténué en mode sombre (`#8ab9bb`), pas de bordure lumineuse |

## Ton des textes

- Le titre des résultats énonce la conclusion chiffrée, pas le nom de l'outil.
- Phrases courtes, vocabulaire de la fiche de paie et du relevé de carrière.
- Pas de majuscules espacées, de surtitres, de points d'exclamation ni de formules promotionnelles.
- Les hypothèses incertaines sont dites comme telles, avec un réglage.
