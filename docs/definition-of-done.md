# Definition of Done — V1.0

The Sims 4 Cheat Companion

## Règles d'application

Une User Story est considérée comme terminée lorsque tous les critères applicables de cette Definition of Done (DoD) et ses critères d'acceptation sont satisfaits. Les critères non pertinents pour l'Issue concernée ne s'appliquent pas.

L'accessibilité et le responsive sont des exigences dès les premiers développements. Les tests automatisés sont introduits progressivement, sans imposer immédiatement un framework de tests. La qualité du code doit rester proportionnée au besoin, sans surarchitecture.

## Qualité fonctionnelle

- [ ] Tous les critères d'acceptation sont satisfaits.
- [ ] Les cas nominaux, limites et erreurs sont testés.
- [ ] Aucune régression connue n'est introduite.
- [ ] Aucun bug bloquant ou majeur lié à l'US ne subsiste.

## Qualité du code

- [ ] Le code est lisible et correctement structuré.
- [ ] Les conventions de nommage sont respectées.
- [ ] Les responsabilités HTML, CSS, JavaScript et données sont correctement séparées.
- [ ] Les duplications évitables sont supprimées.
- [ ] Aucun code mort ou `console.log` de débogage ne subsiste.
- [ ] Aucune erreur non gérée n'apparaît dans la console.
- [ ] Le code est commenté conformément aux conventions de documentation du langage utilisé.
- [ ] Les commentaires expliquent les choix techniques et les traitements complexes sans paraphraser le code.

### Conventions de documentation

| Langage | Convention |
| --- | --- |
| JavaScript | JSDoc |
| HTML | Commentaires HTML pour les sections complexes |
| CSS | Commentaires CSS pour les sections et règles non évidentes |
| JSON | Aucun commentaire (format non compatible) |
| PHP (V2) | PHPDoc |

Les types précis, les exceptions éventuelles et les contraintes sont documentés lorsque cela est pertinent. Il n'est pas nécessaire de commenter chaque ligne de code.

## Interface et expérience utilisateur

- [ ] La charte graphique est respectée.
- [ ] L'affichage est responsive.
- [ ] Les interactions et les messages sont compréhensibles.
- [ ] Les thèmes et options d'accessibilité déjà disponibles restent fonctionnels.

## Accessibilité

- [ ] Les éléments interactifs sont utilisables au clavier.
- [ ] Le focus est visible.
- [ ] Le HTML est sémantique.
- [ ] Les contrastes sont conformes aux exigences WCAG 2.2 AA applicables.
- [ ] Aucune information essentielle n'est transmise uniquement par la couleur.
- [ ] Les préférences de réduction des animations sont respectées.

## Tests

- [ ] Les tests fonctionnels sont réalisés.
- [ ] Les fonctionnalités existantes concernées sont retestées.
- [ ] Le comportement est vérifié sur Chrome, Firefox et Edge.
- [ ] Le comportement est vérifié sur ordinateur et mobile.
- [ ] Les tests automatisés existants concernés passent.

## Documentation

- [ ] La documentation concernée est actualisée.
- [ ] Les décisions techniques importantes sont documentées.
- [ ] Les limitations connues sont signalées.

## Git et GitHub

- [ ] Les commits respectent Conventional Commits.
- [ ] La Pull Request est associée à l'Issue.
- [ ] Le code a fait l'objet d'une revue.
- [ ] La branche est fusionnée dans `main`.
- [ ] La recette fonctionnelle est validée.
- [ ] L'Issue peut passer au statut Done.

## Workflow de validation

| Statut | Signification |
| --- | --- |
| Backlog | Besoin identifié |
| Todo | US suffisamment affinée |
| In Progress | Développement, tests, revue de code et PR |
| In review | Code fusionné, recette fonctionnelle et contrôle de la DoD |
| Done | US validée et DoD satisfaite |
