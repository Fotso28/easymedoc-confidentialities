# EasyMedoc — Privacy Policy

Page de politique de confidentialité pour l'application EasyMedoc, hébergée via GitHub Pages.

## Déployer sur GitHub Pages (5 min)

1. **Créer un nouveau repo public** sur GitHub (ex. `easymedoc-privacy`).
2. Depuis ce dossier :
   ```bash
   cd C:/DD/urgent/privacy-policy
   git init
   git add index.html README.md
   git commit -m "Initial privacy policy"
   git branch -M main
   git remote add origin https://github.com/<TON_USER>/easymedoc-privacy.git
   git push -u origin main
   ```
3. Sur GitHub → repo → **Settings** → **Pages** → **Source: Deploy from a branch** → **Branch: main / (root)** → **Save**.
4. Attendre ~1 minute, l'URL sera :
   ```
   https://<TON_USER>.github.io/easymedoc-privacy/
   ```
5. Dans **Play Console** → **App content** → **Privacy policy**, coller cette URL et sauvegarder.

## Personnalisation

Avant de publier, ouvre `index.html` et vérifie / ajuste :
- L'e-mail de contact (`maxpayner237@gmail.com`) — remplace si besoin
- La date de dernière mise à jour (en haut)
- Le nom de l'entité responsable (ligne 1 du §1)
- La liste des permissions (§5) si tu as ajouté/retiré des features
