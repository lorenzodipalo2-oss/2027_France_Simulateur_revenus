# Direction artistique : « la une »

Le simulateur se lit comme la **une d'un quotidien imprimé** : encre noire sur papier blanc, une manchette teintée de vert sapin, un gros titre qui donne la conclusion chiffrée, des filets, et de la couleur seulement là où elle porte une information, sur les trois courbes. Toute modification de l'interface, faite à la main ou par une IA, se conforme à ce document. Le skill `.claude/skills/design-simulateur` le fait appliquer automatiquement dans Claude Code.

## Pourquoi cette direction

- **Neutralité politique.** En France, chaque couleur évoque un parti. L'accent est un vert sapin sombre, couleur de billet ou de papier administratif plutôt que de parti, et il reste rare ; les couleurs vives sont réservées aux données.
- **Le sujet.** On compare des programmes électoraux : la grammaire visuelle de la presse (manchette, gros titre, chapeau, filets) est celle où les lecteurs ont l'habitude de lire ce genre de comparaison.
- **Sortir des réglages par défaut.** La première version (bandeau bleu-vert, titres en Caslon sur texte sans empattements) reprenait deux empreintes connues des pages générées par Claude. Voir plus bas.

## Identité

| Élément | Choix |
|---|---|
| Papier | `#ffffff` ; nuit `#111213` (gris neutre, pas bleuté) |
| Encre | `#121314` ; secondaire `#585d63` ; filets `#d9dbde` |
| Accent | Vert sapin `#1e5b45` (nuit `#86c9a8`), seulement pour le bouton principal, l'onglet actif, l'étape en cours et la manchette. Liens et focus restent à l'encre |
| Manchette | Fond vert très pâle `#eef3f0` (nuit `#14201a`) |
| Apparence | Clair par défaut ; sélecteur « Clair · Sombre · Auto » dans la manchette, mémorisé dans le navigateur. « Auto » suit le réglage de l'appareil |
| Manchette | Filet épais de 6 px + filet fin, nom du site en gras, motif gravé gris à 16 % d'opacité |
| Titres, grands chiffres, interface | Schibsted Grotesk (créée pour la presse) ; titres en 800, approche −0,025 em, interligne 1,02 |
| Texte de lecture (chapeau, paragraphes, listes, aides) | Spectral (fonderie Production Type, Paris), 17 px, chiffres alignés |
| Chiffres | Toujours dans la grotesque, en chiffres tabulaires dans les tableaux et les colonnes |
| Courbes | Loi actuelle `#6b7280` en **pointillé** (la référence, en gris), LFI `#c2410c`, RN `#2b59c3`. Nommées en bout de courbe et dans la légende |

Espacements : uniquement l'échelle 4 · 8 · 16 · 24 · 40 · 64 px (`--xs` à `--xxl`). Rayon unique de 3 px. Aucune ombre.

Le gris de la référence échoue volontairement au plancher de saturation du validateur de palette : c'est l'encodage voulu (une référence neutre). L'écart de daltonisme passe (ΔE 14), et le pointillé et les étiquettes directes servent d'encodage secondaire.

## Empreintes par défaut à éviter

D'après la liste « Claude Design's default fingerprints » d'[awesome-claude-design](https://github.com/rohitg00/awesome-claude-design) et son prompt `break-default-aesthetic`.

| Empreinte | Règle ici |
|---|---|
| Accent bleu-vert partout | Un vert sapin, réservé à quatre usages (bouton principal, onglet actif, étape en cours, manchette) |
| Point de statut clignotant | Aucun indicateur animé |
| Soupe de conteneurs | Deux niveaux d'imbrication au plus ; on sépare par des filets, pas par des cadres |
| Titre à empattements + texte sans empattements par défaut | Inversé et justifié : grotesque de presse pour les titres, empattements pour la lecture, avec graisse et approche fixées en variables |
| Filet coloré à gauche de chaque carte | Un seul usage, l'encart de partage, à l'encre |
| Grille de trois colonnes en accroche | Pas de grille d'accroche ; le titre est la conclusion de la simulation |
| Icônes Lucide | Aucune icône : tout en texte |
| Bouton « Commencer » générique | Verbes qui nomment l'action : « Voir ma simulation », « Modifier mes paramètres », « Copier le lien » |

## Règles anti-« slop »

D'après *How to de-slopify your designs* (Maya Brennan, UX Collective, 2026).

| Tic à éviter | Ici |
|---|---|
| Boutons en dégradé ou lumineux | Aplats. Un seul bouton plein par écran, plus la barre flottante (paramètres, partage) |
| Émojis en guise d'icônes | Aucun |
| Ombres lourdes | Aucune ; le bouton flottant mobile est détaché par un liseré couleur papier |
| Mise en page banale et centrée | Sommaire numéroté des étapes à gauche du questionnaire ; courbe aux deux tiers, colonne de chiffres au tiers |
| Texte bavard, écran trop dense | Une ligne d'aide par champ, détails repliés (« Où trouver ce chiffre ? »), trois chiffres par scénario |
| Tout enfermé dans des cartes | Filets horizontaux seulement |
| Composants très arrondis | 3 px partout |
| Espacements incohérents | Échelle unique |
| Pas de hiérarchie | Bouton plein (action principale) ; barre segmentée (stratégie) ; bascules texte soulignées (personne, unité) |
| Couleurs par défaut des graphiques | Palette propre et validée ; une couleur par scénario dans toutes les vues |
| Rien d'organique | Motif gravé dans la manchette, texte de lecture à empattements |
| Animations gratuites | Seulement l'ouverture du panneau mobile, coupée si l'utilisateur réduit les animations |
| Néon sur fond sombre | Mode sombre en gris neutre et encre claire |

## Ton des textes

- Le titre des résultats énonce la conclusion chiffrée, comme un titre de une.
- Phrases courtes, vocabulaire de la fiche de paie et du relevé de carrière.
- Pas de majuscules espacées, de surtitres, de points d'exclamation ni de formules promotionnelles.
- Un montant et son symbole ne se séparent jamais en fin de ligne (espace insécable).
- Les hypothèses incertaines sont dites comme telles, avec un réglage.

## Vérification avant publication

Grille du prompt `audit-live-site`, à repasser à chaque changement visible :

1. Hiérarchie : un seul gros titre, une seule action pleine par écran.
2. Espacements : aucune valeur hors échelle, aucun style en ligne nouveau.
3. Couleur : aucune couleur hors données ; palette des courbes repassée au validateur.
4. Accessibilité : contraste AA, focus visible, cibles de 44 px, onglets au clavier.
5. Empreintes et tics : aucun élément des deux tableaux ci-dessus.
6. Mouvement : rien d'autre que le panneau mobile.
7. Textes : verbes d'action précis, pas de jargon non expliqué.

Puis contrôle visuel à 1 400 px et à 375 px de large, en thème clair et sombre.
