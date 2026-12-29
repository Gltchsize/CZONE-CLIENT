# CZONE CLIENT

Site de téléchargement de CZONE CLIENT, le launcher Minecraft Java pour Windows avec son propre mod.

- `index.html` : la page, en un seul fichier (images, police et effets inclus).
- `CZONE-CLIENT-Setup-1.0.0.exe` : l'installateur que télécharge le bouton.

## Publier une nouvelle version

1. Remplace l'installateur par le nouveau, avec son numéro de version dans le nom.
2. Dans `index.html`, change le nom du fichier dans les liens de téléchargement, `VERSION`, la ligne « Version 1.0.0 du 29 décembre 2026, 10,4 Mo » et l'empreinte SHA-256.
3. Envoie sur `main` : Vercel met le site à jour tout seul.

CZONE CLIENT est un projet indépendant, ni approuvé par Mojang ou Microsoft, ni associé à eux.
