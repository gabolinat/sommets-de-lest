# Finitions de la version téléphone — rapport

Branche : `nuit/mobile` (rien n'a été mis en ligne, rien n'a été fusionné dans `main`).
Date : 18 décembre 2026.

Objectif : rendre le site plus confortable sur téléphone (écrans de 390 × 844 et 360 × 740 en portrait, comme un iPhone 13/14 ou un petit Android), sans changer l'allure du site ni la version ordinateur.

## En bref

- Le champ de recherche du haut, qui était écrasé (on lisait « Cherc »), est maintenant lisible, et il s'élargit sur toute la largeur quand on tape dedans.
- Le bouton de langue et le bouton « Mon compte » font maintenant 44 px, la taille de doigt recommandée par Apple.
- Sur les petits écrans, le panneau d'un sommet, d'un sentier ou de « Près de moi » coupait son propre contenu : il s'ouvre maintenant assez haut pour tout montrer.
- Une dizaine de boutons trop petits pour un doigt ont été agrandis.
- Deux textes conçus pour l'ordinateur (souris, clic droit, texte coupé) ont maintenant une version adaptée au téléphone.
- La version ordinateur est **identique** (vérifiée élément par élément sur 12 écrans).

## Problèmes trouvés et corrections

### 1. En-tête : champ de recherche écrasé, chevauchement possible avec le bouton de langue (tous les écrans)

**Ce qui n'allait pas.** Sur téléphone, le logo, le champ de recherche, le bouton « English » et le bouton du compte se partagent une seule ligne. Le champ n'avait que 82 px à 390 px de large, et 52 px à 360 px : on n'y lisait que « Cherc » ou « Ch ». Le champ n'avait pas de largeur minimale : quand la place manque (écran de 320 px, par exemple un iPhone SE de 1re génération), il débordait sur le bouton de langue et le recouvrait. Je l'ai reproduit à 320 px. À 390 px, ni Chromium ni WebKit n'ont recouvert le bouton dans mes tests, mais la cause était la même : un champ qui pouvait déborder de sa case. Elle est maintenant supprimée. Le bouton de langue (36 px de haut) et le bouton du compte (38 px) étaient aussi sous les 44 px recommandés.

**Ce que j'ai changé (téléphone seulement).**
- Le bouton de langue affiche « EN » (ou « FR » en anglais) au lieu de « English », dans un carré de 44 × 44 px. Son nom pour les lecteurs d'écran reste complet (« Switch to English », « Passer en français »).
- Le bouton du compte fait 44 × 44 px.
- Le champ ne peut plus sortir de sa case ni passer sous un autre bouton. Son texte d'aide devient simplement « Chercher ».
- Sur les écrans de 380 px ou moins, le logo est légèrement plus petit (18 px au lieu de 21 px) et les marges un peu plus serrées, pour que « Chercher » se lise en entier.
- Quand on touche le champ, il s'élargit sur toute la largeur de l'en-tête pendant qu'on tape, puis reprend sa place.

![En-tête à 390 px, avant (gauche) et après (droite)](mobile/1-entete-390-avant-apres.png)
![En-tête à 360 px, avant et après](mobile/2-entete-360-avant-apres.png)
![Recherche ouverte : le champ prend toute la largeur](mobile/3-recherche-ouverte-apres.png)

### 2. Panneau d'un sommet, d'un sentier ou de « Près de moi » coupé (`#m-washington`, `#m-washington/t-0`, `#pres`)

**Ce qui n'allait pas.** Le panneau du bas s'ouvre d'abord à mi-hauteur. Sa partie fixe (titre, chiffres, boutons) était plus haute que cette mi-hauteur sur les petits écrans : à 360 × 740, il restait 28 px pour la partie qui défile, et elle était entièrement cachée. Le texte « Site officiel… » était coupé en plein milieu d'une ligne. Pour lire la description, il fallait deviner qu'on pouvait tirer le panneau vers le haut.

**Ce que j'ai changé.** À mi-hauteur, le panneau s'ouvre maintenant assez haut pour montrer toute sa partie fixe, plus le début du contenu qui défile (88 px). Il ne dépasse jamais la hauteur maximale. Le calcul est refait automatiquement quand le contenu du panneau change, par exemple une fois les données chargées. Pour les panneaux qui tenaient déjà (régions, carte), rien ne change.

![Panneau du mont Washington à 360 px, avant et après](mobile/4-panneau-sommet-360-avant-apres.png)

### 3. Boutons trop petits pour un doigt (plusieurs écrans)

Ces boutons ont été portés à au moins 44 px de haut (ou de large) sur téléphone :

| Écran | Bouton | Avant | Après |
|---|---|---|---|
| Carte, réglages (`#fLay`) | Fermer ✕ | 36 × 36 | 44 × 44 |
| Carte, réglages | « Animation en ouvrant un sommet » | 29 de haut | 44 |
| Sommet, sentier, région | « ← retour » | 36 de haut | 44 |
| Sommet, sentier, compte | Boutons d'action (« Survol 3D », « Envoyer à ma montre », « Mentions légales », etc.) | 40 de haut | 44 |
| Randonnées, escalade, sommets | « Filtres ▾ » | 42 de haut | 44 |
| Mentions légales | Pastilles du sommaire | 35 de haut | 44 |
| Escalade | « Voir les sites sur la carte › », « État de la glace › » | 21 de haut | 44 |
| Animation d'un sommet | « Passer › » | 35 de haut | 44 |
| Fenêtre de bienvenue | Fermer ✕ | 36 × 36 | 44 × 44 |

Certains éléments gardent leur apparence, mais leur zone tactile invisible est agrandie :
- les cases ✓ et ★ des listes (sommets, randonnées, escalade) : 32 px visibles, 46 px au toucher ;
- les noms de régions sur la vue d'ensemble à la fin de l'animation d'accueil : 32 px visibles, 44 px au toucher. J'ai vérifié que la zone agrandie d'une région n'empiète jamais sur le texte visible d'une autre ;
- les liens « OpenStreetMap · Mentions légales · Nous joindre » en haut de la carte.

![Mentions légales, avant et après](mobile/7-mentions-legales-avant-apres.png)
![Escalade, avant et après](mobile/8-escalade-liens-avant-apres.png)

### 4. Texte d'aide de la carte écrit pour la souris (carte, `#`)

**Ce qui n'allait pas.** Sur téléphone, le panneau « Explorer la carte » disait « molette… clic droit… Cliquez sur un sommet ».

**Ce que j'ai changé.** Sur téléphone, il dit maintenant : « Glissez un doigt pour vous déplacer, pincez pour zoomer, tournez avec deux doigts pour pivoter. Touchez un sommet pour l'ouvrir. » La traduction anglaise a été ajoutée dans `i18n/en.json`.

![Texte de la carte, avant et après](mobile/5-texte-carte-avant-apres.png)

### 5. Texte d'aide de la recherche d'accueil coupé (`#accueil`)

**Ce qui n'allait pas.** « Chercher un sommet, un sentier ou une f… » était coupé.

**Ce que j'ai changé.** Sur téléphone, le texte devient « Sommet, sentier ou falaise » (en anglais : « Summit, trail or crag »). Le nom lu par les lecteurs d'écran reste complet.

![Recherche de l'accueil, avant et après](mobile/6-recherche-accueil-avant-apres.png)

## Ce qui allait déjà bien (vérifié, rien à corriger)

- Aucun écran ne défile de côté, à 390 px comme à 360 px.
- Rien n'est caché derrière la barre d'onglets du bas. Cette barre tient déjà compte de la barre d'accueil de l'iPhone (`env(safe-area-inset-bottom)`), comme les fenêtres des conditions et de bienvenue.
- Les champs de saisie sont tous en 16 px ou plus, donc l'iPhone ne zoome pas quand on touche un champ.
- Les réglages de la carte (bouton des couches) s'ouvrent, défilent et se ferment.
- Les filtres des listes s'ouvrent et se ferment.
- L'animation de l'accueil a été vérifiée à 9 positions de défilement. Dans la vue finale des régions, aucun nom ne se chevauche ni ne sort de l'écran.
- Première visite : la fenêtre des conditions défile et son bouton « J'ai lu et j'accepte » reste atteignable. La fenêtre de bienvenue défile jusqu'à « Plus tard ».

## Comment j'ai testé

- **Chromium (Playwright)** en mode téléphone (tactile, navigateur d'iPhone simulé), à 390 × 844 et 360 × 740, sur les 12 écrans demandés : accueil, carte, région Estrie, mont Washington, un sentier, randonnées, escalade, sommets, carnet, amis, compte, mentions légales. Pour chaque écran, en haut puis en bas du défilement, un script a vérifié trois choses :
  - chaque bouton et chaque lien visible est vraiment touchable : le point au centre du bouton tombe bien sur lui, pas sur autre chose ;
  - la taille de chaque bouton ;
  - l'absence de défilement de côté.
- **Interactions** testées : ouverture et fermeture des réglages, recherche dans l'en-tête puis choix d'un résultat, filtres, panneau tiré à pleine hauteur au doigt, première visite sans réglages enregistrés (conditions puis bienvenue).
- **Version anglaise** : en-tête vérifié à 390, 360 et 320 px.
- **WebKit, le moteur de Safari** (MiniBrowser piloté par WebDriver) : la fenêtre de MiniBrowser ne descend pas sous 447 px de large, alors j'ai chargé le site dans un cadre de 390 px puis de 360 px de large. Sur 9 écrans : le site démarre (`__ok = 1`), la version téléphone est active, aucune erreur, aucun défilement de côté, le bouton de langue est bien atteignable, et le champ de recherche s'élargit au toucher.
  ![Rendu WebKit après correction](mobile/9-webkit-safari-apres.png)
- **Ordinateur, 1440 × 860** : comparaison de l'ancienne et de la nouvelle version, position et taille de chaque élément, sur les 12 écrans. Résultat : **0 différence**. Pour les écrans sans 3D, les captures sont identiques au pixel près. Sur l'accueil, seul le fond 3D animé varie d'une capture à l'autre.
- **Accessibilité (axe-core 4.10)** sur 11 écrans en mode téléphone, avant et après : aucune anomalie, ni avant ni après.
- Après chaque modification : les scripts du site sont vérifiés (aucune erreur de syntaxe) et `i18n/en.json` reste un JSON valide. `sw.js` n'a pas été touché.

## Ce que je n'ai pas pu vérifier

- **Un vrai iPhone.** WebKit sur Linux est très proche de Safari, mais il dessine les champs de formulaire un peu différemment, et ce n'est pas iOS. Un essai sur un vrai iPhone reste conseillé, surtout pour le champ de recherche qui s'élargit au toucher.
- **Les comptes (Firebase)** : la bibliothèque est bloquée par le réseau de mon environnement de test. Les écrans connectés (carnet synchronisé, amis connectés) n'ont donc été vus que déconnectés.
- **La 3D** a été rendue par un processeur graphique logiciel, lent. Les animations ont été vérifiées par captures, pas en conditions réelles de fluidité.
- **L'app installée sur l'écran d'accueil (mode « application »)** : si iOS y réservait une marge en haut de l'écran, l'en-tête pourrait être serré. Le réglage actuel (barre d'état « default ») ne devrait pas en réserver, mais je n'ai pas pu le confirmer sans appareil.

## Points laissés tels quels (choix volontaire)

- Les **liens dans le texte d'une phrase** (« Créez un compte », « Signaler un problème… », les liens du pied de page, les noms de voies d'escalade dans la fiche d'un sommet) font moins de 44 px. Les règles d'accessibilité (WCAG 2.5.8) les exemptent. Les agrandir changerait l'espacement du texte, ou ferait empiéter un lien sur le lien de la ligne voisine.
- L'onglet « Carte » reste surligné sur les pages Compte et Mentions légales, faute d'onglet correspondant. C'est le comportement existant.

## Risques

- **Faible.** Presque tout le changement est du style appliqué uniquement quand la page est en version téléphone (`body.mob`). L'ordinateur n'est pas touché, ce que la comparaison confirme.
- Le changement le plus visible est le bouton de langue : « English » devient « EN ». Pour revenir au mot complet, il suffit de retirer les deux lignes `body.mob #lang` du bloc « TÉLÉPHONE : finitions » à la fin du style.
- Le panneau d'un sommet s'ouvre un peu plus haut qu'avant (par exemple 407 px au lieu de 365 px à 390 × 844), donc il montre un peu moins de carte. C'est voulu, pour que son contenu ne soit plus coupé. Le geste pour le replier ne change pas.
- Le champ de recherche s'élargit quand on tape dedans : cela s'appuie sur une règle de style (`:focus-within`) reconnue par Safari depuis 2017 et par tous les navigateurs récents. Sur un navigateur qui ne la connaîtrait pas, le champ garderait simplement sa taille normale.

## Fichiers modifiés

- `index.html` : un bloc de style « TÉLÉPHONE : finitions » à la fin du `<style>`, le texte d'aide de la carte, et trois lignes dans la partie « VERSION TÉLÉPHONE » du script (textes d'aide des champs de recherche, hauteur du panneau à mi-hauteur).
- `i18n/en.json` : 2 nouvelles traductions.
- `docs/nuit/mobile.md` (ce rapport) et `docs/nuit/mobile/*.png` (captures).
