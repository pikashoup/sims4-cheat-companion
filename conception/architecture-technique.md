# Architecture technique — The Sims 4 Cheat Companion

Version 1.1 de la conception — 16 décembre 2026

Complément : [arborescence fonctionnelle et navigation](arborescence-fonctionnelle.md).

## 1. Périmètre

V1 statique sur GitHub Pages : MPA, HTML, SCSS compilé, JavaScript natif avec modules ES, JSON et localStorage. Aucun backend, compte utilisateur, framework JS ou bundler. La V2 PHP/SQL reste hors périmètre.

## 2. Décisions architecturales

| N° | Décision | Application |
|---|---|---|
| 01 | MPA modulaire | Documents HTML distincts et navigation native. |
| 02 | Vanilla JS | Modules ES avec import/export. |
| 03 | Couches | Contrôleurs, vues, services, repositories et utilitaires. |
| 04 | Données en paramètres | Les contrôleurs fournissent les données aux traitements métier ; pas de dépendance directe de la recherche au repository ou à un store. |
| 05 | Chargement hybride | Charger uniquement les JSON utiles à la page, en parallèle lorsqu'ils sont indépendants au niveau HTTP. |
| 06 | État hybride | État temporaire local ; préférences, packs et favoris persistés dans localStorage. |
| 07 | Paradigme mixte | Fonctions pures privilégiées pour les traitements ; classes lorsque justifiées. |
| 08 | Web Components | Header, navigation et footer mutualisés côté client. |
| 09 | SCSS | Compilation en CSS depuis VS Code. |
| 10 | 7-1 simplifiée | abstracts, base, components, layout, themes ; extension selon les besoins. |
| 11 | Outillage minimaliste | Node.js LTS, package.json sans dépendances initiales, npm test. |
| 12 | Nommage | Conventions détaillées ci-dessous. |
| 13 | Erreurs | Détection par couche, coordination par contrôleur, affichage compréhensible par la vue. |
| 14 | Générateurs | Registre explicite par identifiant stable de commande. |
| 15 | Événements | Délégation pour éléments dynamiques ; écouteurs directs pour éléments stables. |
| 16 | Tests | node:test, intégration ciblée et recette manuelle ; automatisation progressive. |
| 17 | Arborescence | Structure cible ci-dessous, créée progressivement ; un dossier par espace fonctionnel. |
| 18 | Points d'entrée | Modules de page dans `js/entry-points/`, nommés selon leur responsabilité. |
| 19 | Navigation et URL | Accueil distinct du catalogue ; critères de recherche et de filtrage transmis par query parameters, synchronisés avec History API. |
| 20 | Chemins | Relatifs en HTML ; racine applicative déterminée dynamiquement en JavaScript. Aucun chemin absolu de déploiement codé en dur. |

## 3. Responsabilités et flux

- `entry-points/` : initialisation propre à chaque page et appel des modules nécessaires ; scripts ES chargés avec `type="module"`.
- `controllers/` : orchestration, état de page et coordination des événements.
- `views/` : rendu DOM, composants, formulaires et messages accessibles.
- `services/` : recherche, filtres, tris, validation et génération. Privilégier les fonctions pures sans mutation des entrées.
- `repositories/` : accès aux fichiers JSON et à localStorage.
- `utils/` : fonctions génériques indépendantes.

Flux de recherche : événement utilisateur → contrôleur → service (données et critères en paramètres) → contrôleur → vue. Le contrôleur obtient les données auprès du repository.

## 4. Données et état

| Page | references.json | cheats.json | parameters.json |
|---|---|---|---|
| Accueil MVP | Non requis | Non | Non |
| Accueil enrichi | Selon les besoins | Selon les besoins de l'aperçu des favoris | Selon les besoins de l'aperçu des favoris |
| Catalogue / Favoris | Oui | Oui | Oui |
| Mes packs | Oui | Non | Non |
| Guide / FAQ / Menu des paramètres / Apparence / Accessibilité / À propos | Non | Non | Non |

Construire les index Map après le chargement des données nécessaires. Ne pas afficher des résultats incomplets comme définitifs. Exploiter le cache HTTP normal du navigateur. Les chemins doivent fonctionner sous le sous-répertoire GitHub Pages.

État temporaire : données et index, recherche, filtres, tri, fiches ouvertes, saisies des générateurs. Réinitialisation lors d'une nouvelle initialisation de page, sauf recherche et filtres du catalogue explicitement présents dans son URL. État persistant : favoris (identifiants, sans paramètres), packs possédés, thème et préférences d'accessibilité. Un module commun gère ces informations via le repository localStorage ; pas de store réactif complexe. Le stockage est propre au navigateur et à l'origine, sans synchronisation serveur.

Prévoir valeurs par défaut, sérialisation JSON, contrôle des données relues et traitement des erreurs de stockage. Le format précis et sa stratégie de migration seront définis pendant l'implémentation.

### Navigation, URL et ressources

Le catalogue lit les critères de recherche et de filtrage avec `URLSearchParams` à son initialisation. La recherche rapide et les liens de catégorie de l'accueil transmettent ces critères par URL. Les contrôles et les résultats reflètent les valeurs valides ; les valeurs inconnues ou incompatibles sont ignorées. `history.replaceState()` synchronise l'URL lors des modifications sans rechargement ni nouvelle entrée d'historique à chaque saisie. Effacer un critère retire son paramètre ; les valeurs par défaut n'ont pas besoin d'être encodées. Le format détaillé des filtres sera arrêté lors de leur implémentation en s'appuyant sur les identifiants stables du référentiel. Les préférences personnelles, le tri, les fiches ouvertes et les saisies des générateurs ne sont pas transmis par ce mécanisme.

HTML : chemins relatifs adaptés à la profondeur de la page. JavaScript : résolution centralisée des liens et ressources depuis une racine applicative déterminée dynamiquement, par exemple à partir de `import.meta.url` d'un module situé à un emplacement connu. Ne pas déduire la racine du premier segment de l'URL ni coder en dur le nom du dépôt, un hôte ou un chemin absolu de publication. Les chemins doivent être testés à la racine d'un serveur local et sous un sous-répertoire de publication.

## 5. Interface et générateurs

Web Components natifs pour app-header, app-navigation et app-footer. Proposition de départ : Light DOM, styles communs et navigation de secours si JavaScript échoue ; modalités à définir. Les composants doivent conserver une sémantique HTML accessible.

Générateurs spécialisés par famille, formulaires dans les vues et traitements métier dans les services. Registre explicite par ID de commande, sans propriété generator dans le JSON. Fonction commune pure generateCommand(template, values). Prévoir validation des champs et contraintes dépendantes, copie bloquée en cas d'invalidité, comportement de secours pour les commandes non associées. Commencer par le numérique puis les compétences et mutualiser progressivement. Les signatures précises restent à définir.

Délégation des clics des fiches dynamiques et écouteurs directs pour les contrôles stables. Travailler target, currentTarget, closest et data-*.

## 6. Styles et conventions

SCSS 7-1 simplifiée ; @use et @forward, variables Sass pour les constantes et propriétés CSS personnalisées pour les thèmes et réglages dynamiques. CSS minifié `css/main.min.css` versionné ; source maps activées dans la configuration du projet. Vérifier la compilation effective et le support des modules Sass pendant T03.

| Élément | Convention |
|---|---|
| Variables et fonctions JS | camelCase |
| Classes JS | PascalCase |
| Constantes globales | UPPER_SNAKE_CASE |
| Booléens JS | is/has explicites |
| Fichiers et dossiers | kebab-case |
| JSON et SQL | snake_case |
| Classes CSS | BEM |
| Variables SCSS et propriétés CSS | kebab-case |
| Web Components | kebab-case |

Code et commentaires techniques en anglais ; interface et documentation fonctionnelle en français.

## 7. Erreurs et qualité

Les repositories détectent les erreurs d'accès ; les services les incohérences métier ; les contrôleurs coordonnent ; les vues affichent des messages contextualisés. Distinguer erreurs techniques et validation ordinaire. JSON indisponible : message et réessai. Préférences invalides : valeurs par défaut. Générateur invalide : message et copie bloquée. Console utile au diagnostic, sans afficher les erreurs brutes au joueur. Pas de hiérarchie d'exceptions complexe au départ.

Appliquer la [Definition of Done](../docs/definition-of-done.md). Tests unitaires natifs node:test, intégration ciblée et recette manuelle (fonctionnelle, responsive, accessibilité). Tests navigateur automatisés et CI complète reportés. Aucun résultat de test d'implémentation n'est revendiqué à ce stade.

## 8. Outillage

Node.js LTS à vérifier sur le poste ; aucun package npm externe initial. Configuration cible :

```json
{
  "name": "sims4-cheat-companion",
  "private": true,
  "type": "module",
  "scripts": { "test": "node --test" }
}
```

Pas de npm install nécessaire à ce stade. Serveur HTTP local à choisir pour les modules et fetch. Font Awesome Free prévu sans obligation de passer par npm.

## 9. Arborescence cible

```text
sims4-cheat-companion/
├── .github/
├── .vscode/
│   └── settings.json
├── conception/
├── docs/
├── data/
│   ├── references.json
│   ├── cheats.json
│   └── parameters.json
├── assets/
│   ├── images/
│   ├── icons/
│   └── fonts/
├── css/
├── scss/
│   ├── abstracts/
│   ├── base/
│   ├── components/
│   ├── layout/
│   ├── themes/
│   └── main.scss
├── js/
│   ├── entry-points/
│   │   ├── home.js
│   │   └── catalog.js
│   ├── controllers/
│   ├── views/
│   │   ├── components/
│   │   └── generators/
│   ├── services/
│   ├── repositories/
│   └── utils/
├── catalog/
│   └── index.html
├── favorites/
│   └── index.html
├── guide/
│   ├── index.html
│   └── faq.html
├── settings/
│   ├── index.html
│   ├── packs.html
│   ├── appearance.html
│   └── accessibility.html
├── about/
│   └── index.html
├── tests/
│   ├── unit/
│   └── integration/
├── index.html
├── package.json
├── README.md
└── .gitignore
```

Structure cible : dix pages HTML, avec `index.html` à la racine pour l'accueil. Les points d'entrée illustrés sont ceux de l'accueil et du catalogue ; ajouter les autres uniquement lorsqu'une page a besoin de JavaScript. Les modules communs sont mutualisés dans les couches existantes. Ne pas créer de dossiers vides par anticipation.

## 10. Accompagnement pédagogique

Priorités renforcées : localStorage, npm, tests automatisés, Web Components, architecture modulaire. Apprentissage en situation, indices avant solutions, revue de code et tests. La développeuse réalise elle-même l'implémentation.

## 11. Points restant à vérifier

Node.js et npm opérationnels et serveur HTTP local accessible dans Chrome selon les vérifications de T01 (#44). La compilation Sass et le support des modules Sass restent à tester (T03). Chemins de publication, synchronisation des critères et modalités de navigation de secours à vérifier lors de l'implémentation. Les données de développement restent à vérifier avant publication ; l'architecture ne constitue pas une validation des cheats. Aucun choix de framework de test externe ni de bundler n'est nécessaire à ce stade.
