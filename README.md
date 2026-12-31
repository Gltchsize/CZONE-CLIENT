# CZONE CLIENT

Site de téléchargement de CZONE CLIENT, le launcher Minecraft Java pour Windows avec son propre mod.

- `index.html` : la page (police, logo et effets inclus).
- `img/` : les captures et la planche des 52 capes, chargées à la demande.
- `CZONE-CLIENT-Setup-1.0.1.exe` : l'installateur que télécharge le bouton.

## Publier une nouvelle version

1. Remplace l'installateur par le nouveau, avec son numéro de version dans le nom.
2. Dans `index.html`, change le nom du fichier dans les liens de téléchargement, `VERSION`, la ligne « Version 1.0.1 du 31 décembre 2026, 13,0 Mo » et l'empreinte SHA-256.
3. Envoie sur `main` : Vercel met le site à jour tout seul.

CZONE CLIENT est un projet indépendant, ni approuvé par Mojang ou Microsoft, ni associé à eux.
