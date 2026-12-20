# yen

Application minimaliste de suivi budgétaire personnel en **Yen japonais (`¥`)**, autonome et synchronisée de manière non destructive via GitHub Gist privé.

## Contenu du dossier

- `index.html` — Application complète autonome (démarre vierge à `0 ¥`).
- `apple-touch-icon.png` — Icône iOS écran d'accueil (`180×180` PNG, nuances de gris).
- `icon.png` — Icône PWA haute résolution (`512×512` PNG, nuances de gris).
- `manifest.json` — Manifeste Web App (`yen`).
- `yen-exemple.json` — Données d'exemple séparées, importables à la demande depuis **Réglages → Importer JSON**.

## Déploiement rapide sur GitHub Pages

1. Créer un dépôt GitHub nommé **`yen`** (Public) et y glisser les fichiers de ce dossier.
2. Activer **Settings → Pages → Deploy from a branch → `main`**.
3. Ouvrir `https://<ton-pseudo>.github.io/yen/` dans Safari sur iPhone → **Partager → Sur l'écran d'accueil**.
4. Tout en bas de l'onglet **Réglages**, coller une clé GitHub (`ghp_...` avec uniquement la permission `gist`) et appuyer sur **Synchroniser**.
