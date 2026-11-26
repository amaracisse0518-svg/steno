# Sténo — vous parlez, Sténo écrit.

Application web de dictée vocale, installable sur téléphone et ordinateur (PWA).

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | L'application complète |
| `manifest.webmanifest` | Nom, couleurs et icônes pour « Ajouter à l'écran d'accueil » |
| `sw.js` | Fonctionnement hors ligne |
| `favicon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | Icônes |
| `cover.png` | Couverture (écran d'accueil de l'appli et aperçu des liens partagés) |

Gardez **tous les fichiers dans le même dossier**, sans les renommer.

## Mettre en ligne (gratuit)

Le site doit être en **HTTPS** : sinon le navigateur bloque le micro.

**Netlify (le plus simple)** : allez sur app.netlify.com/drop, glissez le dossier `steno`, c'est en ligne.

**GitHub Pages** : créez un dépôt, envoyez les fichiers, puis Settings → Pages → branche `main`.

**Vercel / Cloudflare Pages** : importez le dossier, aucun réglage de build nécessaire.

## Installer sur le téléphone

- **Android (Chrome)** : ouvrez le site → menu ⋮ → « Installer l'application ».
- **iPhone (Safari)** : ouvrez le site → bouton Partager → « Sur l'écran d'accueil ».

## Navigateurs

| | Dictée | Lecture à voix haute |
|---|---|---|
| Chrome / Edge (Android, ordinateur) | ✓ | ✓ |
| Safari (iPhone, Mac) | ✓ | ✓ |
| Firefox | ✗ (saisie au clavier) | ✓ |

La dictée utilise la reconnaissance vocale du navigateur. Sur Chrome, elle ne met pas la ponctuation toute seule :
dites « virgule », « point », « à la ligne »… (liste complète dans le bouton « ? » de l'appli).

## Assistant d'écriture (facultatif)

Correction, reformulation, résumé, traduction… Il fonctionne avec **votre propre clé API Anthropic** :
Réglages → « Clé API Anthropic ». La clé reste enregistrée uniquement dans le navigateur de l'appareil.
Les demandes sont facturées sur votre compte Anthropic (console.anthropic.com).
Ne mettez pas de clé si l'appareil est partagé.

## Données

Les notes et réglages sont stockés dans le navigateur (localStorage), sur l'appareil uniquement.
Pensez à « Exporter toutes les notes » de temps en temps pour garder une copie.

## Mettre à jour

Après avoir modifié des fichiers, changez `steno-v1` en `steno-v2` dans `sw.js`
pour que les téléphones récupèrent la nouvelle version.
