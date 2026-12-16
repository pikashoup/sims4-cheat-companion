# Conception — Cheat Companion

Documents de conception retenus pour le lot 00, mis à jour le 16 décembre 2026.

| Document | Version d’origine | Fichiers |
| --- | --- | --- |
| Architecture technique | V1.1 | [Markdown](architecture-technique.md) |
| Arborescence fonctionnelle | V1.0 | [Markdown](arborescence-fonctionnelle.md) |
| MCD | V0.7 | [SVG](mcd.svg), [PNG](mcd.png) |
| MLD | V0.3 | [SVG](mld.svg), [PNG](mld.png), [source Graphviz](mld.dot) |
| Dictionnaire | V0.2 | [Markdown](dictionnaire.md), [Excel](dictionnaire.xlsx) |
| Jeu de données de développement | V0.3 | [Référentiels](../data/references.json), [Cheats](../data/cheats.json), [Paramètres](../data/parameters.json) |
| Audit de conversion | V0.3 | [Rapport](audit/rapport.md), [Anomalies](audit/anomalies.csv), [Anomalies traitées](audit/anomalies-traitees.csv), [Correspondances](audit/correspondances.json), [Enrichissements](audit/enrichissements.json) |

Les documents de modélisation d’origine sont conservés ; les documents d'architecture et d'arborescence évoluent avec les décisions du projet. Les noms de fichiers sont stabilisés pour suivre les révisions avec Git. Le dictionnaire conserve son en-tête historique « proposition à valider » ; sa structure V0.2 a été validée pendant la conception.

Le jeu de données sert aux tests d’interface, pas à une publication validée en jeu. Les anomalies restantes, les traductions de travail et les sources incomplètes sont documentées dans l’audit. Le script SQL est reporté à la V2.
