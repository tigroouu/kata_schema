# Kata Schéma d'archi (Slidev)

## En local

```bash
npm install
npm run dev      # http://localhost:3030
```

## Publication sur GitHub Pages

Le workflow `.github/workflows/deploy.yml` construit et publie le deck à chaque push sur `main`.

1. Créer un dépôt vide sur GitHub (ex. `kata-schema-slidev`).
2. Pousser ce dossier :
   ```bash
   git init -b main
   git add .
   git commit -m "Kata schéma d'archi en Slidev"
   git remote add origin git@github.com:<owner>/kata-schema-slidev.git
   git push -u origin main
   ```
3. Dans le dépôt : Settings > Pages > Build and deployment > Source : **GitHub Actions**.
4. Le deck est servi sur `https://<owner>.github.io/kata-schema-slidev/`.

Le chemin de base reprend automatiquement le nom du dépôt : renommer le dépôt ne demande aucune modification.
