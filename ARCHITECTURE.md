# Architecture commune

Référence unique pour le domaine, l'hébergement et la vitrine. Ce qui est propre à un projet reste dans son
dépôt.

## Sites

| Adresse | Dépôt `Deterson/…` | Dossier local | Hébergement |
|---|---|---|---|
| `gerzud.fr`, `www.gerzud.fr` | `gerzud.fr` | `S:\projets\gerzud.fr` | GitHub Pages |
| `increyable.gerzud.fr` | `increyable` | `S:\projets\increyable` | GitHub Pages |
| `orapa.gerzud.fr` | `Orapa-training` | `S:\projets\Orapa-training` | GitHub Pages + Supabase |
| `eclipsone.gerzud.fr` (prévu) | à créer | | à décider |
| `tiles.gerzud.fr` (prévu) | à créer | | à décider |

GuessChess (`guesschess.fr`, Raspberry Pi) est à part : ni sous-domaine, ni lien depuis la vitrine.

## Principes

- Un dépôt, un déploiement et un sous-domaine par projet. Aucun code partagé, aucune dépendance entre projets.
- Un sous-domaine et non un sous-dossier : le stockage du navigateur est séparé, et un projet peut changer
  d'hébergeur sans toucher aux autres.
- La vitrine ne fait que des liens. Un projet ne dépend jamais d'elle.
- Changer l'adresse d'un site fait perdre le `localStorage` de ses joueurs.

## DNS

Zone `gerzud.fr` chez OVH.

| Nom | Type | Valeur |
|---|---|---|
| `@` | `A` | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` |
| `www` et chaque sous-domaine | `CNAME` | `deterson.github.io.` |
| `_github-pages-challenge-Deterson` | `TXT` | preuve de propriété pour GitHub, à garder |

- Pas d'enregistrement joker (`*`) : GitHub le déconseille (détournement de sous-domaine).
- Retirer un site de GitHub Pages = retirer aussi son enregistrement DNS.
- `MX` et `SPF` appartiennent aux e-mails OVH : ne pas y toucher.

## GitHub Pages

- Publication par GitHub Actions. Le domaine se règle dans Settings → Pages du dépôt ; un fichier `CNAME`
  serait ignoré.
- Ne pas créer de dépôt `Deterson.github.io` avec un domaine : il changerait l'adresse de tous les sites Pages
  sans domaine propre, dont `alex-qr`.

## Ajouter un projet

1. Créer le dépôt et son déploiement. Avec Vite, `base: './'`.
2. OVH : ajouter le `CNAME` du sous-domaine.
3. GitHub : Settings → Pages → Custom domain, puis « Enforce HTTPS » une fois le certificat émis.
4. Vitrine : remplacer le bouton grisé par le lien, ou ajouter un `<article>` dans `site/index.html`.
5. Mettre à jour le tableau des sites ci-dessus.
6. Ajouter cette ligne au `CLAUDE.md` du projet :

   ```markdown
   Domaine, hébergement ou lien avec la vitrine : lire `../gerzud.fr/ARCHITECTURE.md` (https://github.com/Deterson/gerzud.fr/blob/main/ARCHITECTURE.md).
   ```

## Consoles

| Service | Accès |
|---|---|
| GitHub (dépôts, Pages, domaine d'un dépôt) | `gh`, déjà connecté |
| GitHub (domaine vérifié) | navigateur intégré : https://github.com/settings/pages |
| OVH (zone DNS) | navigateur intégré : https://console.eu.ovhcloud.com/#/web-cloud/domains/general/gerzud.fr/zone, « Vue texte » |
| Supabase (adresses de connexion d'Orapa) | navigateur intégré : Authentication → URL Configuration du projet `orapa-training` |

Le navigateur intégré garde les connexions d'une session à l'autre (menu ⋯ → « Keep cookies »). Si une page demande de se reconnecter, c'est au
propriétaire de le faire : ne jamais saisir ni enregistrer un mot de passe ou un jeton.
