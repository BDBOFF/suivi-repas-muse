# Suivi Repas — Tomas

Application web iPhone pour suivre les repas, les calories et les macros, sans serveur et sans compte.

## Adresse

À compléter après la publication GitHub Pages :

- Adresse de l'appli : `https://bdboff.github.io/suivi-repas-muse/`
- Dépôt GitHub : `BDBOFF/suivi-repas-muse`

## Ce que fait l'appli

- **Aujourd'hui** : gros compteur calories consommées / cible (environ 2 200 kcal), anneau de progression, ligne « Reste » bien visible, barres protéines / glucides / lipides avec consommé, cible et reste, liste des repas du jour avec détail des ingrédients, modification et suppression.
- **Historique** : 7 derniers jours avec barres par jour, total par jour, et liste des repas. Les jours sans repas restent à 0.
- **Ajouter** : formulaire simple, ajouts rapides (Whey 30 g, Café noir, 5 madeleines), photo locale (stockée seulement sur l'appareil), confirmation avec bouton Annuler pendant environ 6 secondes.
- **Réglages** : cibles modifiables, poids / taille / âge, export « Copier le récap du jour » et CSV, effacement des données locales avec double confirmation, guide d'installation iPhone.

## Données

- `data.json` contient les cibles, le profil et les repas du jour. C'est ce fichier que Muse met à jour après chaque analyse de photo en chat.
- L'appli lit `data.json` au chargement, puis fusionne avec les ajouts locaux stockés en `localStorage` sur l'appareil.
- Les totaux ne sont pas codés en dur : ils sont calculés à partir des repas.
- Données du 10 décembre 2026 déjà incluses : petit-déjeuner (~357 kcal) et collation whey 10h (~109 kcal), soit ~466 kcal au total, ~26 g de protéines, ~48 g de glucides, ~20 g de lipides. Reste : ~1 734 kcal, ~124 g de protéines, ~202 g de glucides, ~45 g de lipides.

## Installation sur iPhone

1. Ouvre l'adresse de l'appli dans Safari.
2. Touche **Partager** (le carré avec une flèche vers le haut).
3. Touche **Sur l'écran d'accueil**.
4. Touche **Ajouter**.

L'icône « Repas » apparaît sur l'écran d'accueil et ouvre l'appli en plein écran.

## Tester en local (sans GitHub)

```bash
cd suivi-repas-muse-app
python3 -m http.server 8000
```

Puis ouvre `http://localhost:8000/` dans le navigateur. Ne pas ouvrir `index.html` directement en `file://` : le chargement de `data.json` serait bloqué par le navigateur.

## Fichiers

- `index.html` — l'appli complète (HTML + CSS + JS, sans framework, sans serveur)
- `data.json` — données du jour lues au chargement
- `manifest.webmanifest` — nom court « Repas », plein écran
- `icon-180-v2.png`, `icon-192-v2.png`, `icon-512-v2.png` (v2 : nouveau bol, noms changés pour forcer Safari à ne pas réutiliser l'ancienne icône en cache) — icônes (fond noir #050506, accent #E40347, lettre « R » blanche)
