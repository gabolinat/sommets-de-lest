# Version anglaise : traque des restes de français (nuit du 18 décembre 2026)

Branche : `nuit/anglais` (rien n'est publié : pas de fusion dans `main`, pas de mise en ligne, `sw.js` inchangé).

## En bref

- J'ai fait visiter le site en anglais par un robot (navigateur automatique), sur ordinateur (1440 × 860) et sur téléphone (390 × 844).
- **Avant** : il restait du français sur presque tous les écrans, surtout dans la fiche des sentiers (dates, pentes, durée de marche, coucher du soleil), la page « État de la glace », les messages (alertes, confirmations, erreurs de compte) et les chiffres (« 4,2 km » au lieu de « 4.2 km »).
- **Après** : sur les écrans revisités, il ne reste plus de français d'interface. Ce qui reste est volontaire : noms propres (sommets, sentiers, voies, villes du Québec), le nom du site « Sommets de l'Est » et le bouton « Version française ».
- **Le site en français n'a pas changé** : vérifié écran par écran (voir « Comment j'ai testé »).

## Ce que j'ai trouvé, écran par écran

Les chiffres comptent les **phrases différentes** encore en français (noms propres exclus). Une phrase qui revient sur toutes les pages (comme la légende de l'image d'accueil) compte sur chaque écran.

### Visite complète (307 écrans, ordinateur, avant les corrections)

| Écran | Restes de français avant |
|---|---|
| Accueil `#accueil` | 2 |
| Carte `#` | 2 |
| Pages de région `#cat-…` | 3 |
| Fiches de sommets `#m-…` (≈ 110 sommets) | 149 |
| Fiches de sentiers `#m-…/t-…` (≈ 190 sentiers) | 347 |
| Sites d'escalade `#esc-…` | 54 |
| Randonnées `#rando` (avec filtres) | 14 |
| Escalade `#voies` (avec filtres) | 13 |
| État de la glace `#glace` | 28 |
| Tableau des sommets `#liste` | 12 |
| Mon carnet `#carnet` | 6 |
| Amis, Mon compte, Mentions légales, Nous joindre | 10 chacun |
| Près de moi `#pres` | 13 |
| Défis `#defi-…` | 9 |
| Fenêtres « conditions » et « bienvenue » | 2 |

Après les corrections, j'ai refait la visite de 70 de ces écrans (accueil, carte, toutes les pages, une trentaine de sentiers) : **0 reste de français d'interface** (les fiches de sentiers passent de 116 à 0, la page glace de 20 à 0).

### Visite « interactive » (avant → après)

Le robot a aussi : accepté les conditions, rempli un carnet, importé un fichier GPX, ouvert le panneau de réglages de la carte et activé toutes les couches, ouvert une boucle suggérée, tracé un itinéraire, simulé une position GPS (suivi en direct, puis « hors sentier »), changé chaque filtre des pages Randonnées et Escalade.

| Écran | Avant | Après |
|---|---|---|
| Accueil (avec carnet) | 2 | 0 |
| Fiche de sommet + réglages + boucle | 13 | 0 |
| Fiche de sentier + suivi GPS | 8 | 0 |
| Tracer un itinéraire | 9 | 0 |
| Itinéraire enregistré | 8 | 0 |
| Trace GPX importée | 5 | 0 |
| Mon carnet | 5 | 0 |
| Près de moi (position simulée) | 13 | 0 |
| Randonnées (filtres) | 13 | 0 |
| Escalade (filtres) | 12 | 0 |
| Tableau des sommets | 11 | 0 |
| État de la glace | 27 | 1 * |
| Site d'escalade | 9 | 1 * |
| Mentions légales, compte, amis, contact | 9 chacun | 1 * |

\* le reste est un nom propre ou une phrase anglaise correcte qui contient un mot accentué (ex. « 3. Privacy (Québec Law 25, PIPEDA) »).

Sur **téléphone**, les résultats sont les mêmes : 59 restes avant, 0 reste d'interface après.

## Exemples de traductions ajoutées

| Français | Anglais |
|---|---|
| (6 h 15 de marche + ≈ 15 % de pauses) : avant la noirceur. | (6 h 15 of walking + ≈ 15 % for breaks): before dark. |
| . Partez plus tôt ou prévoyez une frontale. | . Start earlier or bring a headlamp. |
| 3 février 2022 | February 3, 2022 |
| (le plus récent de ses 3 tronçons, le plus ancien : 17 novembre 2017). | (the most recent of its 3 segments; the oldest: November 17, 2017). |
| (pente > 35 % sur 300 m au total) | (slope > 35 % over 300 m in total) |
| 2 passages très raides | 2 very steep sections |
| 18,06 km cartographiés au total pour ce nom de sentier | 18.06 km mapped in total for this trail name |
| 45 sites de glace et de mixte. En ce moment : 1 « probables »… | 45 ice and mixed sites. Right now: 1 “likely”… |
| 12 voies de glace ou de mixte | 12 ice or mixed routes |
| Dernier état : Boue · il y a 5 jours | Latest condition: Mud · 5 days ago |
| Attention : vous semblez être à 150 m du sentier. | Warning: you seem to be 150 m from the trail. |
| Retirer Paul de vos amis ? | Remove Paul from your friends? |
| Courriel ou mot de passe incorrect. | Incorrect email or password. |
| Mémoire du navigateur pleine : la trace n'a pas pu être gardée. | Browser storage is full: the track could not be kept. |
| 36 km · ≈ 40 min de route | 36 km · ≈ 40 min drive |
| Ski de montagne (hors-piste) | Ski touring (backcountry) |
| ✓ Gravi le 2026-08-01 | ✓ Climbed on 2026-08-01 |

En tout : **185 nouvelles phrases** et **24 « modèles »** (pour les messages qui contiennent un nom, un courriel ou un nom de sentier, par exemple « Retirer *Paul* de vos amis ? »). Aucune traduction existante n'a été modifiée ni supprimée.

## Petites retouches au programme (`index.html`)

Seulement là où un fichier de traductions ne pouvait pas suffire. Chacune n'agit **que** quand le site est en anglais :

1. **Chiffres à l'anglaise** : « 4,2 km » devient « 4.2 km » et « 1 917 m » devient « 1,917 m ».
2. **Phrases en morceaux** : un texte comme « Dernier état : Boue · il y a 5 jours » est maintenant traduit morceau par morceau. En anglais, il n'y a plus d'espace avant les deux-points.
3. **Modèles avec un nom** : le fichier de traductions peut maintenant contenir des modèles (section `re`) pour les messages qui contiennent un nom de personne, un courriel ou un nom de sentier.
4. **Boucles suggérées** : le nom est écrit directement en anglais (« Loop via A and B »). Avant, un nom de sentier qui contenait « et » était mal coupé (par ex. « Sentier des Sommets et Sentier des versants Sud and Ouest »).
5. **Fichier GPX** téléchargé en anglais : la description qu'il contient est aussi en anglais.
6. **Message « le site n'a pas pu démarrer »** : avant, il était en français pour un visiteur anglophone qui n'avait encore jamais cliqué sur « English ». Il suit maintenant la langue du navigateur, comme le reste du site.

## Ce que je n'ai pas traduit, et pourquoi

- **Noms propres** : sommets du Québec (« Mont Mégantic »), sentiers, voies, sites d'escalade, belvédères, campings, stationnements, villes. C'est voulu.
- **« Sommets de l'Est »** (nom du site) et le bouton **« Version française / Passer en français »** : c'est normal.
- **Ce que le visiteur écrit lui-même** : notes du carnet, noms de traces et d'itinéraires. Par exemple, un itinéraire enregistré en français garde son nom « Itinéraire Mont … ».
- **Noms des fichiers téléchargés** (« …-aller-retour.gpx », « carnet-sommets.json ») : ce ne sont que des noms de fichiers, je les ai laissés tels quels.
- **Texte dessiné dans la vidéo souvenir (cinématique)** : il ne peut pas être lu par le robot. J'ai vérifié autrement que ses phrases (« 88 trails · 53 climbing routes », « 3D terrain », « ≈ 4 h 45 from Québec City ») sont bien traduites.
- **Pages qui demandent un compte** (Amis, sorties de groupe, avis, administration) : la connexion n'était pas possible depuis mon environnement de test. J'ai donc vérifié ces messages un par un avec le vrai moteur de traduction du site, sans les voir à l'écran.
- **Balises pour Google et les réseaux sociaux** (aperçu d'un lien partagé) : elles restent en français, car elles ne font pas partie de la page affichée.

## Comment j'ai testé

1. **Visite automatique avant les corrections** : 307 écrans en anglais sur ordinateur (pages, régions, sommets, 2 sentiers par sommet, sites d'escalade, défis), plus la visite interactive sur ordinateur et sur téléphone. Le robot relève tous les textes visibles, les infobulles, les étiquettes pour lecteurs d'écran (`aria-label`), les textes d'exemple dans les champs et les messages d'alerte.
2. **Tri des restes** : j'ai écarté automatiquement plus de 21 000 noms propres tirés des données du site, puis j'ai relu à la main ce qui restait.
3. **Chaque traduction ajoutée a été testée** avec le vrai moteur de traduction du site, sur des exemples réels (alertes, erreurs de compte, dates des 12 mois, etc.).
4. **Visite automatique après** : 70 écrans principaux, plus la visite interactive complète sur ordinateur et sur téléphone.
5. **Le français est inchangé** : le robot a fait la même visite interactive en français, sur l'ancienne et sur la nouvelle version. Les seules différences sont des données en direct : la météo de la page glace (prévisions mises à jour entre les deux passes), un délai de chargement et une coordonnée au survol de la souris. Aucun texte d'interface n'est différent. Par construction aussi, toutes les retouches au programme sont inactives en français.
6. **Vérifications techniques** :
   - le fichier `i18n/en.json` est valide, sur une seule ligne, sans doublon et sans caractères codés ;
   - les 1 088 entrées d'origine sont identiques ;
   - les 3 blocs de programme de `index.html` se lisent sans erreur.

## Risques

- **Faible.** Les retouches au programme ne s'activent qu'en anglais. Si `i18n/en.json` ne se chargeait pas, le site resterait en français, comme avant.
- Les mots très courts (« Oui », « Non », « Vous », « Neige »…) sont traduits partout où ils apparaissent seuls. Un sentier ou une voie qui porterait exactement ce nom serait donc traduit (aucun cas trouvé dans les données actuelles).
- Les nombres sont maintenant affichés à l'anglaise en anglais. Si un futur texte français contient deux nombres séparés par une simple espace (« 3 000 »), ils seront lus comme un seul nombre (« 3,000 »). C'est d'ailleurs le sens voulu en français.
- **Erreur déjà présente avant ce travail** (pas causée par lui, présente en français comme en anglais) : pendant le suivi GPS en direct, la console affiche l'erreur « M is not iterable ». Je ne l'ai pas corrigée, car ce n'était pas le sujet de cette nuit.
