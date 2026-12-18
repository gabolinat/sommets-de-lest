# Performance : les deux derniers à-coups (nuit du 18 décembre 2026)

Branche : `nuit/performance` (rien n'a été mis en ligne, rien n'a été fusionné dans `main`, `sw.js` n'a pas été touché).

## En bref

Deux petites modifications dans `index.html`, sans rien changer à ce que l'on voit :

1. **Accueil (animation au défilement)** : la 3D doit « compiler » 4 petits programmes pour la carte graphique (les *shaders*) la première fois qu'elle s'affiche. C'était fait au moment exact où la scène apparaît, ce qui figeait l'image. Ils sont maintenant préparés **à l'avance, un par un, pendant que l'accueil est affiché** et que l'ordinateur n'a rien d'autre à faire.
2. **Ouverture d'une montagne** (par exemple le mont Washington) : la construction des tubes 3D des sentiers et des falaises se faisait d'un seul bloc. Elle se fait maintenant **par petites tranches d'environ 8 ms**, pendant que la vue précédente reste affichée et fluide ; la montagne apparaît ensuite d'un coup, exactement comme avant.

## Ce qui a changé, et pourquoi

### 1. Préchauffage des shaders (`warmShaders`)

- Au démarrage du site, une petite fonction attend les moments libres du navigateur (`requestIdleCallback`, ou une courte pause sur Safari) et fait compiler, un à la fois, les programmes exactement identiques à ceux dont l'animation aura besoin : relief des tuiles, relief du sommet, sentiers, lignes (et la variante « couleur selon la pente » si l'option est activée).
- Les matériaux qui servent à ce préchauffage sont gardés en mémoire (quelques octets) pour que three.js ne jette pas les programmes compilés.
- Vérification directe : avant, 4 programmes étaient compilés **pendant** l'animation ; après, **aucun** (tous le sont environ 0,2 s après l'ouverture de la page, quand l'accueil est affiché).

### 2. Sentiers préparés par tranches (`showMountain`)

- Les calculs qui ne touchent pas l'affichage (relief échantillonné, sommet, tubes des sentiers et des falaises) sont faits **avant** de retirer l'ancienne vue, en rendant la main au navigateur toutes les 8 ms environ.
- Si l'utilisateur change de page pendant cette préparation, elle s'arrête proprement (même vérification que celles déjà présentes dans le code).
- La suite (remplacement de la vue, étiquettes, panneau, cinématique) est inchangée et se fait dans le même ordre qu'avant. Les tubes sont construits par les mêmes fonctions avec les mêmes données : le résultat est identique.

## Mesures avant / après

Méthode identique pour les deux versions : Chromium sans carte graphique (rendu logiciel SwiftShader), fenêtre 1280 × 800, 3 essais chacun. On compte les « tâches longues » (plus de 50 ms, `PerformanceObserver 'longtask'`) et la pire image (écart entre deux `requestAnimationFrame`). L'ancienne version (`origin/main`) et la nouvelle ont été mesurées l'une après l'autre sur la même machine.

**Important** : sans vraie carte graphique, *chaque* image est déjà lente (100 à 200 ms) parce que le dessin est fait par le processeur. Les chiffres absolus ne ressemblent donc pas à ceux d'un vrai ordinateur ; ce sont les écarts qui comptent.

### Accueil : 4 premières secondes après le début du défilement

| | Avant (3 essais) | Après (3 essais) |
|---|---|---|
| Pire image | 350 – 367 ms | 217 – 267 ms |
| Plus longue tâche | 349 – 387 ms | 197 – 234 ms |
| Images affichées en 4 s | 30 – 32 | 38 |
| Programmes compilés pendant l'animation | 4 | 0 |

### Ouverture du mont Washington depuis une région : 5 secondes

| | Avant | Après |
|---|---|---|
| Pire image | 350 – 400 ms | 283 – 317 ms |
| Plus longue tâche | 209 – 213 ms | 212 – 223 ms (inchangé : c'est le dessin d'une image complète en logiciel) |
| Images affichées en 5 s | 32 – 34 | 33 – 38 |

Mesure plus précise du travail bloquant dans `showMountain` (copie instrumentée, non publiée) :

| Partie d'un seul bloc (sans pause) | Avant | Après |
|---|---|---|
| Washington, animation d'accueil | 104 – 128 ms | 17 – 20 ms |
| Washington, page de la montagne | 71 – 108 ms | 8 – 18 ms |
| Katahdin, page de la montagne | 45 – 57 ms | 7 – 9 ms |
| Plus grosse tranche de préparation | — | 11 – 16 ms |

Le panneau (`renderPanelMountain`) prend 4 à 14 ms ici ; il n'a pas été modifié.

Sur le vrai ordinateur du propriétaire (Edge, carte AMD), la compilation des shaders est beaucoup plus lente qu'en logiciel (c'était l'essentiel de l'image de ≈ 270 ms) : le gain devrait donc y être **plus grand** que ce qui est mesuré ici. Cela reste à confirmer sur cette machine.

## Ce qui a été essayé ou envisagé sans être retenu

- **Charger toute la montagne de l'accueil à l'avance** : cela aurait modifié l'état de la carte avant que l'utilisateur ne défile (trou dans la carte, épingles, etc.). Risque de changement visible : écarté. Le préchauffage des shaders couvre la plus grosse partie du coût.
- **Envoi des textures satellite à l'avance** : chaque envoi est petit (≤ 10 ms en logiciel) et déjà étalé sur plusieurs images ; pas de gain mesurable, rien modifié.
- **Allocations par image (ramasse-miettes)** : le ramasse-miettes ne représente qu'environ 35 ms sur 5 secondes dans le profil ; pas de modification, le gain serait invisible.

## Ce qui a été testé, et comment

Site servi localement (`python3 -m http.server`), localStorage préréglé (`tos`, `welcome`, `lang` = fr).

Chromium (Playwright, SwiftShader) — tous **OK** :
- l'animation d'accueil va jusqu'à la vue des régions (`body.fxlock`), 9 boutons de régions affichés ;
- un clic sur une région ouvre la carte (`#cat-nouvelleangleterre`) ;
- `#m-washington` affiche le panneau, les étiquettes, et la cinématique démarre en venant d'une région ;
- lien direct vers un sentier (`#m-washington/t-0`) avec l'option « pente colorée » activée : la fiche s'ouvre, les sentiers sont colorés ;
- changement rapide de montagne pendant la préparation (Washington puis Katahdin 0,4 s après) : Katahdin s'affiche correctement ;
- aucune erreur de page ni de console dans tous ces cas.

WebKit (MiniBrowser piloté par WebDriver, sous Xvfb) — **OK** : `window.__ok===1`, animation jusqu'à `fxlock`, panneau du mont Washington, cinématique, aucune erreur.

Après chaque modification, les blocs `<script>` ont été extraits et vérifiés (`new Function` dans Node) : aucune erreur de syntaxe.

## Ce qui n'a pas pu être vérifié

- Les mesures sur une **vraie carte graphique** (Edge + AMD) : l'environnement de test n'en a pas. À refaire avec la même méthode que la première mesure.
- Safari sur iPhone/iPad et Firefox n'ont pas été testés (WebKit de bureau seulement).
- La comparaison pixel à pixel n'a pas été faite (la cinématique bouge) ; le code qui produit les formes est le même, seule l'heure du calcul change.

## Risques

- **Faible.** Le préchauffage ne fait que compiler à l'avance ; si quelque chose échoue, l'erreur est ignorée et le site se comporte comme avant (compilation au premier affichage).
- Sur un appareil très lent, la compilation pendant l'accueil peut produire une courte tâche (une par programme) pendant que l'accueil est immobile ; le défilement de la page n'en dépend pas.
- L'ouverture d'une montagne prend quelques millisecondes de plus au total (les pauses), mais sans figer l'image.
- Si un jour un nouveau type de matériau est ajouté à la vue sommet, il ne sera pas préchauffé (il fonctionnera quand même, simplement sans le gain).
