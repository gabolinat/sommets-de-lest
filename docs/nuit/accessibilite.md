# Accessibilité au clavier et au lecteur d'écran — rapport

Branche : `nuit/accessibilite` (rien n'a été mis en ligne, rien n'a été fusionné dans `main`).
Objectif : que le site soit utilisable sans souris et avec un lecteur d'écran (NVDA, VoiceOver, JAWS), selon les règles WCAG 2.1 niveau AA.

## En bref

- L'outil automatique axe ne trouvait presque rien avant (4 alertes sur 52 écrans testés) et ne trouve plus rien après (0 sur 52).
- Les vrais obstacles n'étaient pas visibles pour axe : ils apparaissaient seulement en naviguant au clavier. J'en ai trouvé et corrigé une quinzaine (liste ci-dessous).
- Pour les visiteurs à la souris ou au doigt, l'apparence ne change pas, à deux exceptions près : un nouvel interrupteur dans le panneau Réglages (« Raccourcis clavier à une touche »), et la couleur du lien « Se connecter » dans la fenêtre de bienvenue en thème sombre (plus lisible).

## Problèmes trouvés et corrections

### Page d'accueil et animation

1. **Impossible de faire avancer l'animation au clavier.** Dès la première pression sur « Page suivante », le bouton qui avait le focus disparaissait avec le titre. Le clavier ne faisait alors plus défiler la page.
   *Touchait :* les personnes qui naviguent au clavier.
   *Correction :* les touches de défilement (Page suivante/précédente, Espace, flèches, Début, Fin) font maintenant avancer ou reculer l'animation, même quand aucun bouton n'a le focus.
2. **Pied de page invisible au clavier.** En tabulant jusqu'aux liens « Mentions légales » et « Nous joindre », l'animation sautait à la fin, mais le pied de page restait caché sous l'écran. Le focus était donc invisible.
   *Correction :* le pied de page s'ouvre dès qu'on y arrive au clavier. Quand il est fermé, ses liens sont sortis de la tabulation. Échap le referme et ramène le focus sur la flèche `#fxdown`.
3. **La flèche du pied de page (`#fxdown`) était tabulable même hors de l'animation**, où elle ne faisait rien (par exemple avec « réduire les animations »). Elle est maintenant cachée dans ce cas. Elle indique aussi au lecteur d'écran quelle zone elle ouvre (`aria-controls`).
4. **« ↑ Revoir l'animation » perdait le focus.** Le bouton disparaît pendant la remontée. Une fois en haut, le focus va maintenant sur le titre « Trouvez votre prochain sommet ».
5. **Échap sur l'accueil envoyait vers la carte**, ce qui fermait l'accueil sans prévenir. Sur l'accueil, Échap ne fait plus que refermer le pied de page.
6. Vérifié sans changement : les étiquettes de région de la vue finale (`.fxr`) sont de vrais boutons, atteignables avec Tab et activables avec Entrée. Les zones dessinées en SVG sont cachées aux lecteurs d'écran, ce qui est voulu puisque les boutons portent le même texte. Avec « réduire les animations », la liste des régions s'affiche sans animation.

### Changement de page (toutes les pages)

7. **Les changements de page n'étaient pas annoncés et le titre de l'onglet ne changeait jamais.** Une personne aveugle cliquait sur « Randonnées » sans savoir que la page avait changé.
   *Correction :*
   - le titre de l'onglet suit la page, par exemple « Mont Washington · Sommets de l'Est » ; l'accueil garde son titre d'origine, celui que voit Google ;
   - le focus va sur le titre principal de la nouvelle page, que le lecteur d'écran lit ;
   - si l'on est en train de taper dans un champ, le titre est annoncé sans déplacer le focus.
   Cela vaut aussi pour l'ouverture d'un sentier, le retour au sommet et le traceur d'itinéraire. Ces vues changent l'adresse sans recharger la page, et c'était déjà le cas avant.
   Pour les pages qui se redessinent quand leurs données arrivent (Randonnées, Escalade), le focus est replacé sur le nouveau titre.

### Carte, régions, sommets, sentiers

8. **La carte 3D n'avait pas de texte de remplacement.** Un texte réservé aux lecteurs d'écran explique maintenant que la carte s'utilise à la souris ou au doigt, et que le panneau donne la liste des régions, sommets et sentiers. Ces listes étaient déjà atteignables au clavier ; je l'ai vérifié.
9. **Panneau masqué (bouton ‹) :** ses boutons restaient tabulables hors de l'écran. Ils sont maintenant retirés de la tabulation quand le panneau est masqué (ordinateur seulement ; sur téléphone ce bouton ne masque rien).
10. **Menu « Liens ↗ » d'un sommet :** Échap fermait le menu *et quittait le sommet*. Maintenant, Échap ferme seulement le menu et rend le focus au bouton « Liens ↗ ». Le menu se ferme aussi quand on en sort avec Tab.
11. **Échap pendant la cinématique d'ouverture d'un sommet** arrêtait l'animation *et quittait le sommet*. Maintenant, elle arrête seulement l'animation. Le bouton « Passer › » n'est plus caché aux lecteurs d'écran ; avant, il était tabulable mais muet.
12. **Difficulté des sentiers indiquée seulement par une pastille de couleur** dans les listes « Randonnées » d'un sommet et « Près de moi ». Le lecteur d'écran lit maintenant la difficulté en texte (« Facile », « Difficile »…). Pour les personnes voyantes, la pastille reste. La distance et le dénivelé, qui servent à calculer la difficulté, sont affichés en texte juste à côté, et la difficulté est écrite en toutes lettres sur la fiche du sentier.

### Panneau Réglages (`#ctrl`)

13. **Le focus restait sur le bouton « Réglages » quand on ouvrait le panneau.** Comme le panneau est placé *avant* ce bouton dans la page, Tab ne permettait pas d'y entrer. Le focus va maintenant dans le panneau à l'ouverture. Avec ✕ ou Échap, il revient au bouton « Réglages » (`#zLay` sur ordinateur, `#fLay` sur téléphone).
14. Les deux boutons d'ouverture disaient « enfoncé / pas enfoncé » (`aria-pressed`). Ils disent maintenant « développé / réduit » (`aria-expanded`) et désignent le panneau (`aria-controls`), ce qui est le bon usage. L'apparence est identique.
15. Le titre « Couches et réglages » est maintenant un vrai titre pour les lecteurs d'écran. C'était l'alerte axe « ordre des titres » sur téléphone.
16. **Raccourcis à une touche (S, R, N, +, −, /)** : la règle WCAG 2.1.4 demande qu'on puisse les désactiver, parce que les logiciels de dictée vocale peuvent les déclencher par erreur. Nouvel interrupteur « Raccourcis clavier à une touche » dans Réglages › Préférences, activé par défaut. Rien ne change pour qui ne le touche pas.

### Fenêtres (conditions `#tos`, bienvenue `#wel`, vidéo, échec de démarrage `#bootfail`)

17. **Le focus pouvait sortir des fenêtres** et aller dans la page derrière. Il reste maintenant dans la fenêtre ouverte : Tab et Maj+Tab tournent en boucle.
18. **Échap derrière une fenêtre changeait la page en dessous.** Maintenant :
    - Échap ferme la fenêtre de bienvenue et celle de la vidéo ;
    - Échap ne fait rien sur les conditions d'utilisation, qu'il faut accepter.
19. **À la fermeture, le focus revient** sur le bouton d'où l'on venait, ou sinon sur le titre de la page. Avant, il tombait dans le vide.
20. **Sur téléphone, la fenêtre de bienvenue ne recevait pas le focus.** C'était voulu, pour ne pas ouvrir le clavier virtuel. Le focus va maintenant sur son titre, ce qui n'ouvre pas le clavier.
21. **Lien « Se connecter » de la fenêtre de bienvenue en thème sombre** : contraste trop faible (2,9:1, il faut 4,5:1). Il utilise maintenant le magenta clair déjà prévu pour le thème sombre. C'était l'autre alerte axe.
22. **Message « Le site n'a pas pu démarrer »** : le focus va sur le bouton « Recharger ». Testé en bloquant volontairement la bibliothèque 3D.

### Recherche et tableaux

23. **Recherche (en-tête et accueil)** : les flèches déplaçaient une surbrillance que le lecteur d'écran ne voyait pas.
    - Le champ suit maintenant le modèle standard des listes de suggestions (`combobox`) : la suggestion choisie est lue.
    - Le nombre de résultats est annoncé (« 3 résultats », « Aucun résultat »).
    - Les suggestions ne sont plus dans la tabulation, où elles disparaissaient au passage.
    - Échap ferme la liste sans perdre le focus ; un second Échap quitte le champ, comme avant.
24. **Tableaux Randonnées, Escalade, Sommets et État de la glace : les lignes n'étaient cliquables qu'à la souris.** Au clavier, il était impossible d'ouvrir un sentier, une voie ou un sommet depuis ces pages.
    - Le nom de chaque ligne est maintenant un lien, à l'apparence identique. Bonus : le clic du milieu ouvre dans un nouvel onglet.
    - Les en-têtes de tri sont des boutons, et le sens du tri est annoncé.
25. Barres de navigation : la page en cours est indiquée aux lecteurs d'écran (`aria-current`). La barre du haut porte le nom « Navigation principale ».

### Animations

26. Les défilements doux (vers un sentier, la section Garmin, la table des mentions légales…) deviennent instantanés quand « réduire les animations » est activé.
    Vérifié sans changement : avec ce réglage, l'animation de l'accueil, la cinématique et les vols de caméra étaient déjà coupés.
27. Table des matières des mentions légales : le focus suit maintenant la section choisie.

## Tous les nouveaux textes sont traduits

Nouveaux textes, chacun avec son entrée anglaise dans `i18n/en.json` :

- « Navigation principale » ;
- le texte de remplacement de la carte ;
- « Raccourcis clavier à une touche » ;
- « # résultats » et « # résultat ».

Vérifié en anglais : titres d'onglet, texte de la carte et interrupteur sont bien traduits.

## Résultats axe-core (avant → après)

52 écrans : 13 écrans × ordinateur 1440×860 et téléphone 390×844 × thèmes clair et sombre. Écrans : accueil, fin de l'animation, carte, `#cat-estrie`, `#m-washington`, `#m-washington/t-0`, panneau Réglages, `#rando`, `#voies`, `#carnet`, `#compte`, fenêtre des conditions, fenêtre de bienvenue.

| | Avant | Après |
|---|---|---|
| Écrans avec au moins une alerte | 4 / 52 | 0 / 52 |
| Contraste `#welm` (bienvenue, sombre, ordi + téléphone) | 2 | 0 |
| Ordre des titres `#ctrl` (téléphone, clair + sombre) | 2 | 0 |

Également 0 alerte avec la liste de recherche ouverte.

Note : pendant les tests, les nouveaux liens de tableau ont d'abord déclenché une fausse alerte axe (« lien d'évitement »). J'ai corrigé leur écriture (`./#…`) ; le comportement est le même.

## Parcours clavier réalisés

Tests automatisés avec Playwright (Chromium) : touches Tab, Entrée, Échap et Page suivante, avec relevé de l'élément qui a le focus à chaque étape et de sa visibilité. Tous ont réussi après correction.

- **Accueil :**
  - Tab dans l'en-tête, la recherche, les boutons, puis le pied de page (visible) ;
  - Échap referme le pied de page ;
  - Page suivante jusqu'à la vue des régions, puis Tab sur « Revoir l'animation » et les régions ;
  - Entrée sur « Sud du Québec » ouvre la région (titre annoncé) ;
  - « Revoir l'animation » ramène le focus au titre.
- **Région → sommet → sentier → retour :**
  - Entrée sur un sommet de la liste ;
  - Tab dans les actions (`.macts`) ;
  - menu « Liens ↗ » ouvert puis fermé par Échap, sans quitter le sommet ;
  - Entrée sur un sentier (focus sur son titre) ;
  - Échap revient au sommet, puis à la région.
  - Traceur d'itinéraire ouvert, puis fermé par Échap.
- **Réglages :** ouverture par Entrée sur « Réglages » (`#zLay`), puis sur téléphone (`#fLay`). Le focus entre dans le panneau ; Échap et ✕ le rendent au bouton.
- **Raccourcis :** S bascule le satellite ; une fois les raccourcis désactivés, S ne fait plus rien.
- **Fenêtres :**
  - conditions : Tab tourne dans la fenêtre, Échap ne change rien, « J'accepte » rend le focus au titre ;
  - bienvenue (ordinateur et téléphone) : focus piégé, Échap ferme ;
  - vidéo : focus sur le premier choix, Échap ferme et rend le focus au bouton 🎬.
- **Navigation par l'en-tête :** Randonnées, Mon carnet, Escalade, Mon compte, logo. Titre de l'onglet et focus corrects à chaque fois.
- **Tableau Randonnées :** tri au clavier, puis Entrée sur un nom, qui ouvre le sentier.
- **Recherche :** flèches, Échap, Entrée.

### Vérifications pour la souris et le toucher

- La molette fait défiler l'animation jusqu'à la vue des régions (`body.fxlock`).
- Un clic sur une région ouvre la carte ; un clic sur un sommet l'ouvre ; un clic sur un sentier l'ouvre.
- Après un clic sur la carte, la touche S fonctionne toujours.
- La cinématique se joue toujours.

### Autres vérifications

- Démarrage dans WebKit (moteur de Safari, via MiniBrowser) sur l'accueil, `#cat-estrie` et `#rando` : `window.__ok === 1`, aucune erreur, titres corrects.
- Les deux blocs `<script>` de la page se lisent sans erreur, et `i18n/en.json` est valide, vérifiés après chaque modification.

## Ce que je n'ai pas pu vérifier

- **Aucune session réelle avec un lecteur d'écran** (NVDA, JAWS, VoiceOver sur Mac ou iPhone, TalkBack). Le code suit les modèles reconnus, mais la façon exacte dont chaque lecteur lit les annonces reste à écouter. Je recommande un essai de 15 minutes avec VoiceOver sur iPhone et NVDA sur Windows : ouvrir un sommet, puis un sentier, chercher, ouvrir les Réglages.
- **Safari réel sur iPhone et Mac :** seul le démarrage a été testé dans WebKit, pas les parcours clavier.
- **Le traceur d'itinéraire se dessine en cliquant sur la carte** et n'a pas d'équivalent au clavier. Pour un usage au clavier, les sentiers et les « Boucles suggérées » restent disponibles en listes. Le traceur est indiqué comme limite connue.
- **Les étiquettes cliquables posées sur la carte 3D** ne sont pas atteignables au clavier. C'est voulu : les mêmes éléments sont dans le panneau.
- **Les textes des cartes de l'animation d'accueil** (« Le relief, à l'échelle »…) ne sont lus par un lecteur d'écran qu'au moment où ils s'affichent. Leur contenu est surtout promotionnel ; tout le reste est atteignable autrement.
- **La fenêtre de bienvenue** n'a été testée que dans son mode d'apparition sans connexion à Firebase : la bibliothèque est hébergée sur un serveur bloqué dans mon environnement de test.

## Risques

- **Le focus se déplace maintenant à chaque changement de page.** Pour un visiteur à la souris, c'est invisible : il n'y a pas de contour sur un titre. Risque faible. Si un comportement étrange apparaissait, par exemple un défilement inattendu du panneau sur un vieux navigateur, c'est la fonction `a11yRoute` qu'il faut regarder.
- **Échap a changé de sens à trois endroits :**
  - sur l'accueil, il ne mène plus à la carte ;
  - dans le menu « Liens ↗ » et pendant la cinématique, il ne quitte plus le sommet.

  Je considère ces trois cas comme des corrections, mais ce sont des changements de comportement.
- **Le titre de l'onglet change selon la page.** Il reste inchangé sur l'accueil (`#accueil`), qui est la seule adresse que voient les moteurs de recherche. Aucun effet attendu sur le référencement.
- `sw.js` n'a pas été modifié. Les visiteurs qui ont le site en cache recevront la nouvelle version à la prochaine mise à jour normale.
