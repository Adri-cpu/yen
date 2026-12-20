# yen

Application minimaliste de suivi budgétaire personnel en **Yen japonais (`¥`)**, optimisée pour **iPhone, iPad et Mac / ordinateur**, avec **mode sombre automatique** et synchronisation non destructive via GitHub Gist privé.

## Contenu du dossier

- `index.html` — Application complète autonome (démarre vierge à `0 ¥`, mode clair / sombre automatique).
- `apple-touch-icon.png` — Icône iOS écran d'accueil (`180×180` PNG RGBA à fond 100 % transparent, adaptée au mode Liquid Glass).
- `icon.png` — Icône PWA haute résolution (`512×512` PNG RGBA à fond 100 % transparent).
- `manifest.json` — Manifeste Web App (`yen`).
- `yen-exemple.json` — Données d'exemple séparées, importables à la demande depuis **Réglages → Importer JSON**.

## Mise à jour sur GitHub Pages

1. Remplacer les fichiers dans ton dépôt GitHub **`yen`** par ceux de ce dossier (`index.html`, `apple-touch-icon.png`, `icon.png`, `manifest.json`, `README.md`).
2. Sur iPhone, supprimer l'ancien raccourci d'écran d'accueil, ouvrir `https://<ton-pseudo>.github.io/yen/` dans Safari, rafraîchir la page, puis toucher **Partager → Sur l'écran d'accueil**.
