# Baby-foot

Application de tournoi de baby-foot, par Hugo Smoll.
On renseigne les joueurs, l'appli tire des équipes au hasard, répartit les équipes en poules, gère les scores et lance la phase finale.

## Fonctionnalités

- **Joueurs** : ajout et retrait des prénoms, format 2 contre 2 ou 1 contre 1, choix du nombre de poules (1 à 4)
- **Tirage** : équipes et poules aléatoires. Si le nombre de joueurs est impair, le joueur en trop rejoint une équipe
- **Poules** : matchs en championnat (tous contre tous), classement automatique (victoire 3 pts, nul 1 pt, puis différence de buts)
- **Phase finale** : les 2 premiers de chaque poule se qualifient (les 4 premiers s'il n'y a qu'une poule), tableau à élimination directe avec qualifiés d'office si besoin
- **Styles** : Apple, Noir et or, Serre, Verre sombre, Violet cosmique, Nuit illustrée, Aurora, avec couleur d'accent modifiable
- **Hors ligne** : fonctionne sans internet après la première ouverture
- **Sauvegarde** : tout reste sur l'appareil (localStorage), rien n'est envoyé en ligne

## Structure

```
baby-foot/
├── index.html            application complète (HTML, CSS, JS)
├── manifest.webmanifest  installation sur l'écran d'accueil
├── sw.js                 service worker (mode hors ligne)
├── icons/
│   ├── favicon.svg
│   ├── icon-192.png
│   ├── icon-512.png
│   └── apple-touch-icon.png
└── README.md
```

## Mettre en ligne (GitHub Pages)

1. Crée un dépôt GitHub, par exemple `baby-foot`
2. Envoie tous les fichiers de ce dossier à la racine du dépôt
3. Dans **Settings → Pages**, choisis la branche `main` et le dossier `/ (root)`
4. L'adresse sera de la forme `https://TON-COMPTE.github.io/baby-foot/`

## Installer sur iPhone

1. Ouvre l'adresse dans Safari
2. Touche **Partager**, puis **Sur l'écran d'accueil**
3. L'icône ballon apparaît sous le nom « Baby-foot ». Elle s'ouvre en plein écran, même sans internet

## Modifier l'appli

- Les styles sont les blocs `:root[data-style="..."]` dans le CSS de `index.html`
- La liste des styles proposés dans l'onglet Style est la constante `STY`
- Après une modification, change `CACHE` dans `sw.js` (`baby-foot-v2`, etc.) pour que les téléphones récupèrent la nouvelle version

## Remise à zéro

Le bouton « Tout effacer » en bas de chaque écran supprime les joueurs et le tournoi. Le style et la couleur choisis sont conservés.
