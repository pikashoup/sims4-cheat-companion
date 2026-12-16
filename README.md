# 💚 The Sims 4 Cheat Companion

Application web francophone permettant de retrouver, filtrer, générer et copier rapidement les codes de triche des Sims 4, sans avoir à interrompre sa partie pour effectuer des recherches sur Internet.

![Statut](https://img.shields.io/badge/statut-en%20développement-orange)
![Version cible](https://img.shields.io/badge/version%20cible-1.0-green)
![HTML](https://img.shields.io/badge/HTML-5-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

> **Statut du projet :** initialisation du développement (lot 00). Les fonctionnalités décrites ci-dessous constituent le périmètre prévu de la V1.0 et ne sont pas encore implémentées. Voir la [conception technique](conception/architecture-technique.md) et l'[arborescence fonctionnelle](conception/arborescence-fonctionnelle.md).

## Sommaire

- [Contexte et objectifs](#contexte-et-objectifs)
- [Périmètre de la V1](#périmètre-de-la-v1)
- [Fonctionnement du catalogue](#fonctionnement-du-catalogue)
- [Règles de gestion](#règles-de-gestion)
- [Stack technique](#stack-technique)
- [Roadmap](#roadmap)
- [Objectifs pédagogiques](#objectifs-pédagogiques)
- [Conditions de livraison](#conditions-de-livraison)
- [Avertissement](#avertissement)

## Contexte et objectifs

Les codes de triche des Sims 4 sont nombreux, dispersés sur Internet et parfois obsolètes après une mise à jour du jeu. Ce projet vise à les centraliser dans une interface moderne, intuitive et responsive, utilisable sur un ordinateur ou un téléphone pendant une session de jeu.

Initialement destinée à un usage personnel, l'application pourra être partagée avec la communauté francophone.

Les plateformes de jeu ciblées sont **PC, Mac, PlayStation et Xbox**. Le catalogue tiendra compte des éventuelles différences de compatibilité et d'utilisation.

## Périmètre de la V1

### Accueil et navigation

- [ ] Présenter l'objectif du site sur une page d'accueil distincte du catalogue.
- [ ] Proposer une recherche rapide et des raccourcis vers les quatre catégories (MVP).
- [ ] Ajouter un aperçu des favoris et un raccourci vers les packs possédés après le MVP.
- [ ] Enrichir l'accueil avec Bobby et une orientation vers le guide après le MVP.
- [ ] Proposer une navigation principale Accueil, Catalogue, Favoris et Bien débuter, adaptée au mobile ; paramètres depuis le header et À propos depuis le footer.
- [ ] Organiser les paramètres en sous-pages Mes packs, Apparence et Accessibilité ; séparer guide et FAQ.

### Catalogue et consultation

- [ ] Répertorier les commandes natives de la console de triche, utilisables sans mod.
- [ ] Afficher le catalogue sur sa page dédiée, accessible depuis l'accueil.
- [ ] Classer les codes par catégorie, thème obligatoire et packs concernés.
- [ ] Présenter les codes dans des fiches dépliables.
- [ ] Copier les codes fixes ou entièrement générés dans le presse-papiers.
- [ ] Proposer des générateurs communs pour les commandes paramétrables.

### Recherche, filtres et tri

- [ ] Recherche instantanée et partielle, y compris dans les valeurs des générateurs.
- [ ] Individualisation des résultats lorsque la recherche identifie une ou plusieurs valeurs précises.
- [ ] Filtrage par catégorie et thème, avec sélection unique ou affichage de tous les éléments.
- [ ] Sélection multiple des packs, jeu de base compris.
- [ ] Adaptation des thèmes aux catégories et des valeurs des générateurs aux packs sélectionnés.
- [ ] Combinaison de la recherche et des filtres.
- [ ] Transmission des critères depuis l'accueil et synchronisation de la recherche et des filtres du catalogue avec l'URL sans rechargement.
- [ ] Tri alphabétique ou regroupement par catégorie et thème.

### Personnalisation

- [ ] Sélection et mémorisation des packs possédés.
- [ ] Filtre « Uniquement mes packs ».
- [ ] Identification visuelle des contenus non possédés lorsque ce filtre est désactivé.
- [ ] Ajout et retrait des codes fixes et des générateurs dans les favoris, sans mémoriser les paramètres saisis.
- [ ] Page dédiée aux favoris et filtre dans le catalogue.
- [ ] Mode clair et mode sombre, avec mémorisation de la préférence.

Les préférences sont enregistrées dans le navigateur, sans compte utilisateur ni synchronisation entre appareils.

### Fiabilité et maintenance

- [ ] Renseigner les sources et les dates de dernière vérification.
- [ ] Indiquer le statut de compatibilité : fonctionnel, à vérifier ou obsolète.
- [ ] Archiver les codes obsolètes, les masquer par défaut et permettre leur consultation par un filtre dédié.
- [ ] Maintenir le catalogue par modification des fichiers JSON et publication via Git.

## Fonctionnement du catalogue

### Classification

```text
Catégorie
└── Thème (obligatoire, dont Général)
    └── Code fixe ou générateur
```

Les quatre catégories retenues sont **Argent**, **CAS (Créer un Sim)**, **Gameplay** et **Mode Construction**.

Le pack constitue un axe de classification indépendant. Le jeu de base est traité comme un pack dans le référentiel ; les packs sont regroupés par type.

### Informations d'une fiche

| Information | Description |
| --- | --- |
| Intitulé | Libellé en français |
| Commande | Code fixe ou structure de commande paramétrable |
| Description | Effet du code dans le jeu |
| Catégorie | Classification principale |
| Thème | Classification secondaire obligatoire ; catégorie déduite |
| Packs | Jeu de base ou contenus additionnels concernés ; un pack par valeur de générateur |
| Prérequis | Conditions d'utilisation, par exemple `testingcheats true` |
| Plateformes | Éventuelles restrictions ou différences d'utilisation |
| Source | Référence permettant de vérifier le code |
| Dernière vérification | Date, lorsqu'elle est connue |
| Compatibilité | Fonctionnel, à vérifier ou obsolète |

### Générateurs dynamiques

Les commandes partageant une même structure sont regroupées dans des générateurs communs. Les paramètres peuvent être numériques, textuels ou issus de listes de choix, avec des contraintes adaptées à chaque valeur.

Familles envisagées : finances, carrières, compétences, relations, traits de caractère, aspirations, saisons et diplômes universitaires. La liste définitive dépendra du recensement des commandes natives fonctionnelles.

Exemple de comportement attendu :

| Recherche | Résultat attendu |
| --- | --- |
| `carrière` | Générateur commun permettant de choisir une carrière et une action |
| `médecin` | Codes de promotion et de rétrogradation directement disponibles à la copie |
| `jardinage` | Fiche avec la compétence préremplie ; seul le niveau reste à renseigner |
| `jard` | Toutes les fiches correspondantes, individualisées et préremplies |

La recherche et les générateurs exploitent les mêmes données : un libellé français et sa valeur utilisée par le jeu ne doivent pas être dupliqués inutilement.

Ces exemples illustrent le comportement fonctionnel ; les commandes seront vérifiées lors du recensement.

## Règles de gestion

| ID | Règle |
| --- | --- |
| RG-001 | Un code appartient à une et une seule catégorie. |
| RG-002 | Un code appartient à un et un seul thème, dont un thème Général par catégorie. |
| RG-003 | Un thème appartient à une seule catégorie. La catégorie d'un code est déduite de son thème. |
| RG-004 | Le jeu de base est représenté comme un pack. |
| RG-005 | Seules les commandes natives utilisables sans mods sont intégrées au catalogue actif. |
| RG-006 | Un code peut être fixe ou paramétrable. |
| RG-007 | Les codes partageant une structure commune peuvent être mutualisés dans un générateur. |
| RG-008 | Chaque code est associé à un ou plusieurs packs concernés ; chaque valeur de générateur appartient à un seul pack, jeu de base compris. |
| RG-009 | Les valeurs des générateurs sont filtrées selon les packs sélectionnés. Un générateur sans valeur correspondante est masqué. |
| RG-010 | Plusieurs packs peuvent être sélectionnés simultanément. |
| RG-011 | Une valeur identifiée par la recherche est automatiquement renseignée. Seuls les paramètres restants doivent être saisis. |
| RG-012 | Toutes les valeurs correspondant à une recherche partielle donnent lieu à des résultats individualisés. |
| RG-013 | Une seule catégorie et un seul thème peuvent être sélectionnés, ou tous les éléments du filtre concerné. |
| RG-014 | Un changement de catégorie réinitialise le filtre par thème. |

Ces règles pourront être révisées si le recensement révèle un cas particulier incompatible avec les hypothèses initiales.

### Constitution du référentiel

Le recensement des codes natifs connus précède la modélisation définitive et le développement. Il vise à identifier les structures de commandes, les paramètres, leurs contraintes, les prérequis, les dépendances aux packs et les particularités des plateformes afin de limiter les refontes tardives.

L'exhaustivité absolue ne pouvant être garantie, le catalogue doit rester évolutif.

## Stack technique

| Technologie | Rôle prévu en V1 |
| --- | --- |
| HTML | Structure de l'interface |
| SCSS / CSS | Styles modulaires, compilation CSS, responsive et thèmes visuels |
| JavaScript (modules ES) | Recherche, filtres, tri, générateurs, interactions et Web Components |
| JSON | Stockage du référentiel de codes |
| LocalStorage | Mémorisation des préférences et favoris |
| Node.js LTS / npm | Exécution des tests natifs node:test, sans dépendance externe initiale |
| Git / GitHub | Versionnement |
| GitHub Pages | Hébergement de l'application statique |

Aucun backend, serveur PHP, compte utilisateur ou système de base de données relationnelle n'est prévu en V1.

L'architecture MPA, la structure des fichiers et le format JSON sont décrits dans la [conception technique](conception/architecture-technique.md). L'interface devra rester accessible au clavier, lisible, fluide et utilisable sur ordinateur, tablette et smartphone. Les données devront faciliter la maintenance et une migration ultérieure vers SQL.

## Roadmap

### Avancement du projet

- [x] Cadrage fonctionnel
- [x] Rédaction du cahier des charges (validation finale à effectuer)
- [x] Création du Product Backlog et des critères d'acceptation (évolutifs)
- [ ] Recensement des codes de triche
- [x] Modélisation des données
- [ ] Conception de l'interface
- [x] Conception technique (évolutive)
- [ ] Développement (lot 00 en cours)
- [ ] Tests et recette fonctionnelle
- [ ] Déploiement

### Versions prévisionnelles

| Version | Objectif |
| --- | --- |
| V1.0 — Cheat Companion | Catalogue statique, recherche, filtres, générateurs, favoris et préférences locales. |
| V1.1 — Catalogue Editor | Éditeur de catalogue avec export de fichiers JSON. |
| V2.0 — Backend et administration | Migration vers une base relationnelle, PHP, architecture MVC, CRUD, API, authentification et sécurité. |
| Évolutions ultérieures | Historique, sauvegardes, foyers, Sims, préremplissage, favoris paramétrés, synchronisation, triches hors console et PWA. |

Les commandes nécessitant des mods sont exclues du périmètre du produit.

## Objectifs pédagogiques

Ce projet est également un support de remise à niveau et de montée en compétences en développement web.

**V1 :** conception fonctionnelle, structuration des données, HTML, CSS, JavaScript, algorithmique, manipulation du DOM, événements, requêtes asynchrones, JSON, LocalStorage, Git, tests, débogage et déploiement.

**V2 :** PHP, SQL, modélisation relationnelle, programmation orientée objet, MVC, CRUD, API, authentification et sécurité.

La développeuse réalise elle-même l'application. L'accompagnement technique privilégie les indices, les explications, les revues de code et la réflexion sur les choix d'architecture plutôt que les solutions toutes faites.

## Conditions de livraison

La V1 sera considérée comme livrable lorsque les exigences fonctionnelles et les critères d'acceptation auront été validés, le catalogue vérifié dans la mesure du possible, les anomalies bloquantes corrigées, l'interface testée sur ordinateur et smartphone et l'application publiée sur GitHub Pages.

Les critères d'acceptation détaillés seront définis dans le Product Backlog.

## Avertissement

The Sims 4 Cheat Companion est un projet personnel, non officiel, sans affiliation avec Electronic Arts ou Maxis. Les Sims 4 et les marques associées appartiennent à leurs titulaires respectifs.
