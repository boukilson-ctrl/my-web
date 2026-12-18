# AFRICATECHNOLOGIE – Site vitrine

Site web statique (HTML + CSS + JavaScript), sans serveur ni base de données.

## Structure du dossier

```
site-africatechnologie/
├── index.html          Page principale (contient AUSSI vos données : textes, services, photos)
├── 404.html            Page affichée si l'adresse n'existe pas
├── css/style.css       Design (couleurs, menus déroulants, cartes, animations)
├── js/app.js           Fonctionnement (pages, formulaire de devis, mode modification)
├── assets/
│   ├── favicon.svg     Petite icône de l'onglet du navigateur
│   └── images/         Dossier pour vos images
├── robots.txt          Indications pour les moteurs de recherche
├── _headers            Options de sécurité (Netlify / Cloudflare)
└── README.md           Ce fichier
```

## Tester sur votre ordinateur
Double-cliquez sur `index.html`. Un bouton « Modifier mon site » apparaît en bas à gauche.

## Modifier le site
1. Cliquez sur « Modifier mon site » (ou « Admin » en bas de page, ou ajoutez `#admin` à l'adresse).
2. À la première connexion, créez un code PIN de 5 chiffres et **notez le code de secours**.
3. Utilisez les onglets : Profil, Services, Galerie, Contact & réseaux, Pages & menus, Avis & FAQ, Apparence, Publier.
4. Allez dans « Publier » puis « Télécharger mon site final ». Vous obtenez un nouveau `index.html`.
5. Remplacez l'ancien `index.html` de ce dossier par le nouveau.

Les modifications sont enregistrées dans votre navigateur tant que vous ne publiez pas. Les visiteurs ne les voient qu'après la mise en ligne du nouveau `index.html`.

## Mettre en ligne gratuitement (Netlify)
1. Allez sur app.netlify.com/drop.
2. Glissez le **dossier entier** `site-africatechnologie` (ou son ZIP).
3. Copiez l'adresse obtenue (elle finit par netlify.app) et testez-la sur votre téléphone.
4. Pour une mise à jour : glissez de nouveau le dossier (avec le nouvel `index.html`).

Alternative : Cloudflare Pages (« Direct Upload »).

## Nom de domaine
Achetez un nom de domaine chez un vendeur, puis ajoutez-le dans les réglages du projet Netlify / Cloudflare (« Custom domain »). Suivez les instructions DNS affichées.

## Configurer vos contacts
Dans le mode modification, onglet « Contact & réseaux » : téléphone, WhatsApp (avec indicatif, sans +), Gmail, adresse, lien Google Maps, Facebook, LinkedIn, Instagram, TikTok, YouTube, X, Telegram, site web.

## Remarques
- Le code PIN empêche les modifications par erreur, mais n'est pas un coffre-fort : ne mettez aucune information secrète dans le site.
- Les images sont réduites automatiquement à l'ajout pour que le site reste léger.
- Faites une sauvegarde JSON régulière (onglet « Publier »).
