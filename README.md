# ConfigLab — configurateur PC

**ConfigLab est une application web statique : aucune installation, aucun compte et aucun serveur ne sont nécessaires pour l'utiliser.** Ouvre simplement le site dans un navigateur récent.

## Essayer ConfigLab en 30 secondes

### Option 1 — directement depuis GitHub

1. Ouvre le fichier [`index.html`](./index.html) dans le dépôt pour consulter le code.
2. Pour utiliser l'application, ouvre le lien GitHub Pages indiqué dans la section **About** du dépôt (à droite) ou dans **Settings → Pages**.
3. Choisis **PC fixe** ou **PC portable**, règle le budget, ajoute des composants et teste la vue 3D.

> GitHub affiche le code source lorsqu'on clique sur `index.html` dans le dépôt. Pour exécuter l'application, il faut passer par son adresse GitHub Pages, ou la lancer localement avec l'une des méthodes ci-dessous.

### Option 2 — télécharger et lancer sur son ordinateur

1. Sur la page principale du dépôt, clique sur le bouton vert **Code**.
2. Choisis **Download ZIP**, puis décompresse l'archive.
3. Ouvre le dossier et double-clique sur `index.html` : ConfigLab démarre dans le navigateur.

### Option 3 — lancer un serveur local (facultatif)

Dans le dossier du projet, ouvre un terminal et exécute :

```bash
python -m http.server 8000
```

Puis visite <http://localhost:8000>.

## Publier le site avec GitHub Pages

1. Crée un dépôt GitHub **public** nommé `configlab`.
2. Envoie **tout le contenu de ce dossier à la racine du dépôt**. Important : `index.html` doit être à la racine, pas dans un sous-dossier. Conserve aussi le dossier `.github/workflows/`.
3. Dans le dépôt, ouvre **Settings → Pages** et sélectionne **GitHub Actions** comme source de publication.
4. Ouvre l'onglet **Actions** et attends que le workflow **Deploy ConfigLab to GitHub Pages** passe au vert.
5. L'adresse du site sera généralement `https://PSEUDO.github.io/configlab/`. GitHub affiche l'adresse exacte dans **Settings → Pages**.

À chaque nouveau push sur la branche `main`, le site sera redéployé automatiquement.

## Ce que contient le dépôt

- `index.html` — application ConfigLab complète (HTML, CSS et JavaScript).
- `favicon.svg` — icône du site.
- `site.webmanifest` — métadonnées de l'application web.
- `robots.txt` — indications pour les moteurs de recherche.
- `.github/workflows/pages.yml` — publication automatique sur GitHub Pages.

## Fonctionnalités

- Configurateur de PC fixe et portable.
- Budget ajustable et suivi du coût total.
- Catalogue de composants et vérifications de compatibilité indicatives.
- Aperçu 3D manipulable à la souris ou au toucher.
- Interface responsive pour ordinateur, tablette et mobile.

## À savoir

Les prix, stocks, liens marchands et compatibilités sont des indications de démonstration et peuvent évoluer. Vérifie toujours les caractéristiques auprès du vendeur avant achat. Certains liens peuvent être affiliés. ConfigLab fonctionne localement dans le navigateur et n'envoie pas les configurations à un serveur.

## Licence

Aucune licence open source n'est déclarée pour le moment. Si tu souhaites autoriser explicitement la réutilisation et la modification par d'autres personnes, ajoute une licence adaptée.
