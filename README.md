# Simulateur retraite 2027

Page web autonome qui compare, année par année sur la période choisie (par défaut jusqu'à 75 ans), les revenus nets d'une personne ou d'un couple, salariés, fonctionnaires, indépendants, micro-entrepreneurs ou déjà retraités, selon trois scénarios pour 2027 : loi actuelle, programme de LFI et programme du RN.

- Un questionnaire pas à pas : foyer, âge, trimestres, salaire ou revenu d'activité, primes, enfants, loyers, revenus du capital.
- Des résultats en six onglets : chiffres clés et courbe, tableau année par année, paramètres, « Qui y gagne ? » (part estimée de la population gagnante, pour chaque programme comparé à la loi actuelle ou à l'autre programme), mesures des programmes, méthode et sources.
- Quatre stratégies de départ : au plus tôt, pension complète, à âge égal ou âge choisi.
- Un lien de partage qui rouvre la simulation chez un proche.

Tout est calculé dans le navigateur : aucune donnée n'est envoyée ni stockée sur un serveur. Les réponses sont seulement gardées dans le stockage local du navigateur.

## Utilisation

Ouvrir `index.html` dans un navigateur. Aucune installation ni compilation n'est nécessaire.

## Direction artistique

Voir [DESIGN.md](DESIGN.md) : la direction « la une » (presse imprimée, encre noire, couleur réservée aux courbes), les empreintes d'interfaces générées par IA à éviter et la vérification avant publication. Dans Claude Code, le skill `.claude/skills/design-simulateur` fait appliquer ces règles.

## Hypothèses

Les règles de calcul, les mesures retenues pour chaque programme et les limites sont détaillées dans les onglets « Les programmes » et « Méthode et sources ». Les points flous des programmes (barème de CSG progressive de LFI, paliers du RN) sont traités comme des hypothèses réglables.

Outil indicatif et indépendant, sans lien avec un parti politique. Il ne remplace pas un relevé de carrière officiel ([info-retraite.fr](https://www.info-retraite.fr)).
