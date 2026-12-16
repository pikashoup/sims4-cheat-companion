# Arborescence fonctionnelle — The Sims 4 Cheat Companion

Version 1.0 — 16 décembre 2026

Complément à l'[architecture technique](architecture-technique.md). L'accueil initialement confondu avec le catalogue devient une page indépendante. La V1 reste une MPA statique sur GitHub Pages.

## 1. Sitemap

```text
index.html                  Accueil
catalog/
  index.html                Catalogue
favorites/
  index.html                Favoris
guide/
  index.html                Bien débuter
  faq.html                  FAQ
settings/
  index.html                Menu des paramètres
  packs.html                Mes packs
  appearance.html           Apparence
  accessibility.html        Accessibilité
about/
  index.html                À propos
```

Dix pages HTML cibles, à créer progressivement. Un dossier par espace fonctionnel ; les sous-pages restent des fichiers HTML dans leur dossier parent, sans niveau supplémentaire.

## 2. Responsabilités

| Page | Rôle |
|---|---|
| Accueil | Présenter le site, orienter les nouveaux joueurs et accélérer l'accès aux cheats. |
| Catalogue | Consulter, rechercher, filtrer, trier, générer et copier les cheats. |
| Favoris | Retrouver les codes et générateurs favoris avec les fonctionnalités de consultation applicables. |
| Bien débuter | Expliquer l'utilisation des cheats, les plateformes et les précautions. |
| FAQ | Répondre aux questions ponctuelles ; accessible depuis le guide. |
| Paramètres | Orienter vers les trois sous-pages de configuration. |
| Mes packs | Renseigner les packs possédés. |
| Apparence | Choisir le thème et les options visuelles prévues. |
| Accessibilité | Ajuster la lisibilité, les animations, les éléments décoratifs et les profils. |
| À propos | Origine du projet, crédits, démarche pédagogique et rôle de l'IA, version, dépôt GitHub et caractère non officiel. |

## 3. Accueil hybride

| Priorité | Contenu | Issue |
|---|---|---|
| Must — MVP | Présentation du but du site, accès au catalogue complet, recherche rapide, accès direct aux quatre catégories. | #48 |
| Should — après MVP | Aperçu des favoris et raccourci vers la configuration des packs possédés. | #49 |
| Could — après MVP | Présentation illustrée de Bobby et orientation contextualisée vers le guide. | #50 |

Le MVP ne dépend ni des favoris, ni de la gestion des packs, ni des illustrations. Les raccourcis sont activés lorsque leurs destinations sont disponibles. Aucun lien mort ; les états vides et les alternatives textuelles sont prévus.

## 4. Navigation

- Desktop : Accueil, Catalogue, Favoris, Bien débuter dans la navigation principale.
- Mobile : les mêmes quatre entrées dans la barre inférieure.
- Paramètres : icône engrenage dans le header avec un libellé accessible ; sous-pages depuis le menu des paramètres.
- FAQ : depuis le guide.
- À propos : depuis le footer.
- Section active identifiable, navigation au clavier, lien d'évitement vers le contenu principal. Les pages sont intégrées progressivement selon les lots.

## 5. Recherche et liens

La recherche rapide transmet le terme au catalogue, par exemple `catalog/?search=cuisine`. Les raccourcis transmettent une catégorie ; les valeurs exactes et la sérialisation des filtres seront définies lors de leur implémentation. Les filtres combinés sont synchronisés avec l'URL du catalogue grâce à URLSearchParams et history.replaceState(). Les critères valides sont restaurés à l'ouverture ou au rechargement ; les critères invalides sont ignorés. Les paramètres retirés disparaissent de l'URL. Pas de stockage local des critères temporaires.

Les chemins HTML sont relatifs ; les liens et ressources construits en JS utilisent une racine applicative dynamique. Aucun chemin absolu de déploiement codé en dur. Le point d'entrée de l'accueil est `js/entry-points/home.js`, celui du catalogue `js/entry-points/catalog.js`.

## 6. Backlog et lots

| Issue | Évolution | Lot |
|---|---|---|
| #36 | Navigation et nouvelles destinations | 01 - Catalogue |
| #2 | Recherche transmise par URL | 03 - Recherche et filtres |
| #19 | Synchronisation des critères combinés | 03 - Recherche et filtres |
| #48 | Accueil MVP | 04 - MVP (proposé) |
| #49 | Accueil personnalisé | 06 - Favoris (proposé) |
| #50 | Accueil illustré et guide | 08 - Finalisation (proposé) |
| #51 | À propos | 08 - Finalisation (proposé, priorité Could à confirmer) |

Les nouvelles US relèvent de l'Epic 7 (#9). Les liens natifs, types et champs de GitHub Projects restent à configurer si non renseignés. Les choix détaillés de mise en page, les valeurs des paramètres d'URL et la recette des chemins restent à réaliser.
