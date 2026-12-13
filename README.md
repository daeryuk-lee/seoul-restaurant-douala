# Seoul — Restaurant coréen à Douala

Site officiel de **Seoul Restaurant Coréen** (Rue Chococho, à côté de LGM, Douala) en français, anglais, coréen et chinois.

## Technologies

- [Astro](https://astro.build) 7 : site statique, JavaScript chargé uniquement là où il sert
- Film des plats sur l'accueil, piloté par le défilement (images WebP dessinées dans un `<canvas>`, chargées progressivement), avec repli sur une affiche fixe sans JavaScript, en mode « animations réduites » ou « économie de données »
- Cartes en perspective 3D, animations au défilement en CSS natif, transitions entre pages (View Transitions)
- Logo vectoriel tiré du vrai logo du restaurant (tracé de « Seoul » dans `scripts/brand/`, « Restaurant Coréen » composé en Cormorant Garamond, comme les titres du site)
- Une URL par langue (`/`, `/en/`, `/ko/`, `/zh/`) avec balises `hreflang` et plan du site multilingue
- Images converties automatiquement en AVIF / WebP responsives
- Polices Cormorant Garamond (titres) et Jost (texte), licence OFL, auto-hébergées (aucune requête vers Google)
- Données structurées schema.org (Restaurant, Menu, fil d'Ariane)
- Accessibilité WCAG 2.2 AA : navigation au clavier, contrastes vérifiés, réduction des animations respectée
- En-têtes de sécurité stricts (CSP, HSTS…) dans `public/_headers` (Cloudflare Pages)

## Modifier le contenu

| Quoi                                                                                                          | Fichier                |
| ------------------------------------------------------------------------------------------------------------- | ---------------------- |
| Téléphone, WhatsApp, adresse, réseaux sociaux, **informations légales**, horaires, fermetures exceptionnelles | `src/config/site.ts`   |
| Plats, prix, descriptions, piment, végétarien, « Nouveau », photo d'un plat (`photo`, `photoAlt`)            | `src/data/menu.ts`     |
| Fin de l'étiquette « Nouveau » (et de la rubrique « Les nouveautés » de l'accueil)                             | `src/config/site.ts` (`newDishesUntil`) |
| Textes de l'interface (4 langues)                                                                             | `src/i18n/ui.ts`       |
| Mentions légales et politique de confidentialité                                                              | `src/content/legal.ts` |
| Photos (déposer les originaux ici, puis lancer `npm run brand -- dossier/photo.jpg`)                         | `src/assets/images/_originals/` |
| Film de l'accueil (plans, rubriques, recadrage ; nouvelle vidéo : changer `version` puis `npm run film`)       | `src/data/film.json`   |

Pour régénérer les photos dans la direction artistique du site, voir [docs/prompts-images.md](docs/prompts-images.md). Pour les remplacer par de vraies images (photos et film), voir [docs/tournage.md](docs/tournage.md).

Les champs entre crochets `[ … ]` de `src/config/site.ts` doivent être complétés (RCCM, NIU, raison sociale, directeur de la publication) : un avertissement s'affiche à chaque compilation tant qu'ils ne le sont pas.

## Commandes

```bash
npm install        # installation
npm run dev        # développement : http://localhost:4321
npm run build      # vérification des types + génération dans dist/
npm run preview    # prévisualiser le site généré
npm run brand      # régénérer logo, icônes, image de partage et étalonnage des photos
npm run brand -- --sans-photos   # logo, icônes et image de partage seulement
npm run brand -- specials/tofu.jpg   # … et cette seule photo (les autres gardent leur grain)
npm run film -- chemin/vers/video.mp4   # découper la vidéo de l'accueil en images (nécessite ffmpeg ; changer d'abord « version » dans src/data/film.json)
python3 scripts/film-upscale.py video.mp4 images/   # facultatif, avant « npm run film -- images/ » : images agrandies par IA (Real-ESRGAN), plus nettes
```

## Déploiement (Cloudflare Pages)

- Commande de build : `npm run build`
- Dossier de sortie : `dist`
- Version de Node : 22 ou plus
