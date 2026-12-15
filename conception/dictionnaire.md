# The Sims 4 Cheat Companion — Dictionnaire de données V0.2

**Statut : proposition à valider** · 15 décembre 2026

Base : MLD V0.3 (17 tables), issu du MCD V0.7. Les 17 tables et tous les champs ont été comparés à la source Graphviz du MLD. Révision : ajout de packs.code, conversion de packs.id et des deux FK id_pack en INT. Les types, tailles, valeurs par défaut, contraintes et exemples ci-dessous sont des propositions, pas des données validées en jeu.

## 1. Conventions communes

- Préfixe illustratif `z3v4y_` ; préfixe réel configurable à l’installation. Noms anglais, pluriels, snake_case ; PK `id`, FK `id_…`, booléens `is_…`.
- Cible : MySQL/MariaDB récents, InnoDB, `utf8mb4`. Les versions exactes seront fixées au MPD. `INT` signé positif auto-incrémenté pour toutes les PK ; `packs.code` est un code métier texte stable et unique.
- `BOOLEAN` est un alias numérique dans MySQL/MariaDB : contrôler 0/1. Les FK reprennent exactement le type de leur cible.
- `DECIMAL(20,6)` : 14 chiffres entiers et 6 décimales, signé ; choix à confirmer selon les commandes. Les identifiants de Sims/foyers/objets restent des chaînes en JS, pas des nombres.
- `—` en défaut = pas de valeur par défaut explicite ; `NULL` = valeur absente. Les exemples sont illustratifs, pas des enregistrements à importer.
- Comparaison exacte (sensible à la casse) pour command, value, name technique et code de pack ; collation adaptée au MPD. La recherche utilisateur peut être insensible à la casse indépendamment de ces comparaisons.
- URL stockées sous forme ASCII (IDNA pour les domaines internationaux, encodage des caractères si nécessaire), pour permettre un index UNIQUE complet de 2048 octets avec InnoDB moderne. Ne pas tronquer une URL. Les autres textes utilisent utf8mb4.
- Les longueurs proposées couvrent l’inventaire actuel : commande la plus longue 96 caractères, titre 46, valeur 71, code pack 4, URL de source 133. Les tailles ne constituent pas une garantie sur les futurs cheats.
- Les identifiants actuels C001/P0001 du fichier de recherche seront convertis ou mappés lors de l’import, sans modifier l’inventaire brut. Les codes de packs restent utilisables dans le JSON et le localStorage de V1 ; à l’import SQL, résoudre chaque code via packs.code pour obtenir packs.id.

## 2. Tables principales et associatives

### 2.1. `z3v4y_categories`

Grand domaine fonctionnel du catalogue.

| Champ | Type SQL | NULL autorisé | Défaut | Contrainte | Description | Exemple |
|---|---|---|---|---|---|---|
| `id` | `INT` | Non | AUTO_INCREMENT | PK ; > 0 | Identifiant technique stable | `1` |
| `label` | `VARCHAR(100)` | Non | — | Non vide | Libellé affiché en français | `Gameplay` |

**Unicité supplémentaire :** `label`.

### 2.2. `z3v4y_themes`

Thème obligatoire pour un code ; la catégorie est déduite.

| Champ | Type SQL | NULL autorisé | Défaut | Contrainte | Description | Exemple |
|---|---|---|---|---|---|---|
| `id` | `INT` | Non | AUTO_INCREMENT | PK ; > 0 | Identifiant technique stable | `1` |
| `label` | `VARCHAR(100)` | Non | — | Non vide | Libellé affiché en français | `Compétences` |
| `id_category` | `INT` | Non | — | FK → categories.id | Catégorie parente | `2` |

**Unicité supplémentaire :** `(id_category, label)`.

| FK | Référence (préfixe commun omis) | ON DELETE | ON UPDATE |
|---|---|---|---|
| `id_category` | `categories(id)` | RESTRICT | RESTRICT |

### 2.3. `z3v4y_statuses`

Fiabilité globale de la commande, pas des valeurs individuelles.

| Champ | Type SQL | NULL autorisé | Défaut | Contrainte | Description | Exemple |
|---|---|---|---|---|---|---|
| `id` | `INT` | Non | AUTO_INCREMENT | PK ; > 0 | Identifiant technique stable | `1` |
| `label` | `VARCHAR(100)` | Non | — | Non vide | Libellé affiché en français | `Doute` |

**Unicité supplémentaire :** `label`.

**Règles complémentaires :**

- Référentiel initial : Fonctionnel, Doute, Obsolète. Doute pour une commande non confirmée ; ne pas assimiler une source à un test en jeu.

### 2.4. `z3v4y_pack_types`

Famille commerciale d’un pack.

| Champ | Type SQL | NULL autorisé | Défaut | Contrainte | Description | Exemple |
|---|---|---|---|---|---|---|
| `id` | `INT` | Non | AUTO_INCREMENT | PK ; > 0 | Identifiant technique stable | `1` |
| `label` | `VARCHAR(100)` | Non | — | Non vide | Libellé affiché en français | `Extension` |

**Unicité supplémentaire :** `label`.

**Règles complémentaires :**

- Référentiel initial : Jeu de base, Extension, Pack de jeu, Kit d’objets, Kit, Pack gratuit ; ne publier que les packs dans le périmètre retenu.

### 2.5. `z3v4y_packs`

Référentiel des packs, jeu de base compris.

| Champ | Type SQL | NULL autorisé | Défaut | Contrainte | Description | Exemple |
|---|---|---|---|---|---|---|
| `id` | `INT` | Non | AUTO_INCREMENT | PK ; > 0 | Identifiant technique stable | `2` |
| `code` | `VARCHAR(8)` | Non | — | UNIQUE ; ASCII ; code canonique | Code métier du pack | `EP01` |
| `name_fr` | `VARCHAR(150)` | Non | — | Non vide | Nom français | `Au travail` |
| `name_en` | `VARCHAR(150)` | Non | — | Non vide | Nom anglais | `Get to Work` |
| `release_date` | `DATE` | Oui | NULL | — | Date de sortie de référence | `2015-03-31` |
| `description` | `TEXT` | Oui | NULL | — | Description du pack | `Extension sur les carrières actives.` |
| `official_url` | `VARCHAR(2048)` | Oui | NULL | URL HTTP(S) valide | URL officielle du pack | `https://www.ea.com/` |
| `id_pack_type` | `INT` | Non | — | FK → pack_types.id | Type du pack | `2` |

**Unicité supplémentaire :** `code`.

**Règles complémentaires :**

- Code de pack stable, majuscules ASCII ; BG représente le jeu de base ; MULTI interdit.

| FK | Référence (préfixe commun omis) | ON DELETE | ON UPDATE |
|---|---|---|---|
| `id_pack_type` | `pack_types(id)` | RESTRICT | RESTRICT |

### 2.6. `z3v4y_cheat_codes`

Fiche unique d’une commande fixe ou d’un modèle paramétrable.

| Champ | Type SQL | NULL autorisé | Défaut | Contrainte | Description | Exemple |
|---|---|---|---|---|---|---|
| `id` | `INT` | Non | AUTO_INCREMENT | PK ; > 0 | Identifiant technique stable | `1` |
| `title` | `VARCHAR(150)` | Non | — | Non vide | Titre français de la fiche | `Promouvoir un Sim` |
| `command` | `VARCHAR(512)` | Non | — | Non vide ; comparaison exacte | Commande exacte ou modèle à placeholders | `careers.promote {career}` |
| `description` | `TEXT` | Non | — | Non vide | Explication française de l’effet | `Promeut le Sim sélectionné.` |
| `is_generated` | `BOOLEAN` | Non | FALSE | Booléen 0/1 | Vrai si la commande comporte des paramètres | `true` |
| `notes` | `TEXT` | Oui | NULL | — | Précautions, contexte, prérequis non codés | `Sélectionner le Sim concerné.` |
| `verification_date` | `DATE` | Oui | NULL | Pas de date future | Dernière vérification effective documentée | `2026-12-15 (illustratif)` |
| `id_theme` | `INT` | Non | — | FK → themes.id | Thème obligatoire | `3` |
| `id_status` | `INT` | Non | — | FK → statuses.id | Statut de fiabilité | `2` |

**Unicité supplémentaire :** `command`.

**Règles complémentaires :**

- La commande ne contient aucun placeholder non déclaré.
- is_generated cohérent avec les associations de paramètres ; au moins un pack associé.
- Statut explicitement choisi à la création (Doute si non confirmé) ; pas de valeur numérique de statut codée en dur.

| FK | Référence (préfixe commun omis) | ON DELETE | ON UPDATE |
|---|---|---|---|
| `id_theme` | `themes(id)` | RESTRICT | RESTRICT |
| `id_status` | `statuses(id)` | RESTRICT | RESTRICT |

### 2.7. `z3v4y_parameters`

Définition mutualisable d’un champ de saisie.

| Champ | Type SQL | NULL autorisé | Défaut | Contrainte | Description | Exemple |
|---|---|---|---|---|---|---|
| `id` | `INT` | Non | AUTO_INCREMENT | PK ; > 0 | Identifiant technique stable | `1` |
| `name` | `VARCHAR(64)` | Non | — | snake_case ; non vide | Nom technique du placeholder | `skill` |
| `label` | `VARCHAR(100)` | Non | — | Non vide | Libellé français du champ | `Compétence` |
| `input_type` | `VARCHAR(16)` | Non | — | select / number / text / identifier | Type de saisie | `select` |
| `is_integer` | `BOOLEAN` | Non | FALSE | Booléen 0/1 | Nombre entier exigé pour un champ number | `false` |

**Unicité supplémentaire :** aucune au-delà de la PK.

**Règles complémentaires :**

- is_integer = TRUE uniquement si input_type = number.
- name non unique globalement : deux paramètres spécialisés peuvent partager le même placeholder. En revanche, les noms doivent être uniques au sein d’une commande.
- identifier : chaîne de chiffres conservée telle quelle, jamais convertie en Number JS ; select : valeurs issues de parameter_values.

### 2.8. `z3v4y_parameter_values`

Valeurs proposées pour un paramètre à liste.

| Champ | Type SQL | NULL autorisé | Défaut | Contrainte | Description | Exemple |
|---|---|---|---|---|---|---|
| `id` | `INT` | Non | AUTO_INCREMENT | PK ; > 0 | Identifiant technique stable | `1` |
| `label` | `VARCHAR(150)` | Non | — | Non vide | Libellé français de l’option | `Photographie` |
| `value` | `VARCHAR(255)` | Non | — | Non vide ; comparaison exacte | Valeur exacte à insérer dans la commande | `Major_Photography` |
| `notes` | `TEXT` | Oui | NULL | — | Particularités de cette valeur | `Niveau maximal 5.` |
| `id_parameter` | `INT` | Non | — | FK → parameters.id | Paramètre propriétaire | `1` |
| `id_pack` | `INT` | Non | — | FK → packs.id | Pack nécessaire | `1` |

**Unicité supplémentaire :** `(id_parameter, value)`.

**Règles complémentaires :**

- Une valeur appartient à un seul paramètre et un seul pack. Les valeurs d’un select sont des chaînes, même si elles ressemblent à des nombres.

| FK | Référence (préfixe commun omis) | ON DELETE | ON UPDATE |
|---|---|---|---|
| `id_parameter` | `parameters(id)` | RESTRICT | RESTRICT |
| `id_pack` | `packs(id)` | RESTRICT | RESTRICT |

### 2.9. `z3v4y_platforms`

Plateformes sur lesquelles une commande peut être utilisée.

| Champ | Type SQL | NULL autorisé | Défaut | Contrainte | Description | Exemple |
|---|---|---|---|---|---|---|
| `id` | `INT` | Non | AUTO_INCREMENT | PK ; > 0 | Identifiant technique stable | `1` |
| `label` | `VARCHAR(100)` | Non | — | Non vide | Libellé affiché en français | `PC` |

**Unicité supplémentaire :** `label`.

**Règles complémentaires :**

- Référentiel initial : PC, Mac, PlayStation, Xbox.

### 2.10. `z3v4y_sources`

Références documentaires réutilisables.

| Champ | Type SQL | NULL autorisé | Défaut | Contrainte | Description | Exemple |
|---|---|---|---|---|---|---|
| `id` | `INT` | Non | AUTO_INCREMENT | PK ; > 0 | Identifiant technique stable | `1` |
| `url` | `VARCHAR(2048)` | Non | — | URL HTTP(S) ; ASCII normalisé ; UNIQUE | Adresse de la source | `https://simscommunity.info/sims-4-cheats/` |
| `title` | `VARCHAR(255)` | Oui | NULL | — | Titre de la page ou du document | `Guide des codes de triche` |

**Unicité supplémentaire :** `url`.

**Règles complémentaires :**

- Une source peut ne pas avoir de titre renseigné. Aucun lien fictif pour combler les sources manquantes.

### 2.11. `z3v4y_cheat_code_packs`

Packs concernés par une commande, pas une liste de prérequis simultanés.

| Champ | Type SQL | NULL autorisé | Défaut | Contrainte | Description | Exemple |
|---|---|---|---|---|---|---|
| `id` | `INT` | Non | AUTO_INCREMENT | PK ; > 0 | Identifiant technique stable | `1` |
| `id_cheat_code` | `INT` | Non | — | FK → cheat_codes.id | Commande | `129` |
| `id_pack` | `INT` | Non | — | FK → packs.id | Pack concerné | `3` |

**Unicité supplémentaire :** `(id_cheat_code, id_pack)`.

**Règles complémentaires :**

- Au moins une ligne par code ; tous les packs des valeurs utilisables doivent être couverts.

| FK | Référence (préfixe commun omis) | ON DELETE | ON UPDATE |
|---|---|---|---|
| `id_cheat_code` | `cheat_codes(id)` | CASCADE | RESTRICT |
| `id_pack` | `packs(id)` | RESTRICT | RESTRICT |

### 2.12. `z3v4y_cheat_code_parameters`

Association des paramètres et de leurs contraintes générales à une commande.

| Champ | Type SQL | NULL autorisé | Défaut | Contrainte | Description | Exemple |
|---|---|---|---|---|---|---|
| `id` | `INT` | Non | AUTO_INCREMENT | PK ; > 0 | Identifiant technique stable | `1` |
| `id_cheat_code` | `INT` | Non | — | FK → cheat_codes.id | Commande | `129` |
| `id_parameter` | `INT` | Non | — | FK → parameters.id | Paramètre utilisé | `2` |
| `position` | `SMALLINT` | Non | — | >= 1 | Ordre de présentation / substitution | `2` |
| `is_required` | `BOOLEAN` | Non | TRUE | Booléen 0/1 | Saisie obligatoire | `true` |
| `minimum` | `DECIMAL(20,6)` | Oui | NULL | — | Borne basse générale | `1` |
| `maximum` | `DECIMAL(20,6)` | Oui | NULL | — | Borne haute générale | `10` |

**Unicité supplémentaire :** `(id_cheat_code, id_parameter)`; `(id_cheat_code, position)`.

**Règles complémentaires :**

- minimum <= maximum si les deux sont renseignés. Bornes seulement pour number ; entières si is_integer.
- Les placeholders du modèle doivent correspondre aux paramètres associés. Une position unique par commande.

| FK | Référence (préfixe commun omis) | ON DELETE | ON UPDATE |
|---|---|---|---|
| `id_cheat_code` | `cheat_codes(id)` | CASCADE | RESTRICT |
| `id_parameter` | `parameters(id)` | RESTRICT | RESTRICT |

### 2.13. `z3v4y_cheat_code_prerequisites`

Association réflexive orientée : commande qui requiert une autre commande.

| Champ | Type SQL | NULL autorisé | Défaut | Contrainte | Description | Exemple |
|---|---|---|---|---|---|---|
| `id` | `INT` | Non | AUTO_INCREMENT | PK ; > 0 | Identifiant technique stable | `1` |
| `id_cheat_code` | `INT` | Non | — | FK → cheat_codes.id | Commande dépendante | `129` |
| `id_prerequisite` | `INT` | Non | — | FK → cheat_codes.id | Commande préalable | `10` |

**Unicité supplémentaire :** `(id_cheat_code, id_prerequisite)`.

**Règles complémentaires :**

- id_cheat_code <> id_prerequisite ; aucun cycle, y compris indirect.
- Le modèle ne précise pas les valeurs d’un prérequis paramétrable ; noter explicitement testingcheats true lorsque nécessaire.

| FK | Référence (préfixe commun omis) | ON DELETE | ON UPDATE |
|---|---|---|---|
| `id_cheat_code` | `cheat_codes(id)` | CASCADE | RESTRICT |
| `id_prerequisite` | `cheat_codes(id)` | RESTRICT | RESTRICT |

### 2.14. `z3v4y_cheat_code_platforms`

État de compatibilité propre à une plateforme.

| Champ | Type SQL | NULL autorisé | Défaut | Contrainte | Description | Exemple |
|---|---|---|---|---|---|---|
| `id` | `INT` | Non | AUTO_INCREMENT | PK ; > 0 | Identifiant technique stable | `1` |
| `id_cheat_code` | `INT` | Non | — | FK → cheat_codes.id | Commande | `129` |
| `id_platform` | `INT` | Non | — | FK → platforms.id | Plateforme | `1` |
| `state` | `VARCHAR(16)` | Non | 'unknown' | compatible / incompatible / unknown | État de compatibilité | `unknown` |
| `notes` | `TEXT` | Oui | NULL | — | Précisions spécifiques à la plateforme | `Syntaxe à confirmer.` |

**Unicité supplémentaire :** `(id_cheat_code, id_platform)`.

**Règles complémentaires :**

- Absence de ligne = non documenté ; unknown = ligne renseignée mais compatibilité indéterminée. Ne pas en déduire une incompatibilité.

| FK | Référence (préfixe commun omis) | ON DELETE | ON UPDATE |
|---|---|---|---|
| `id_cheat_code` | `cheat_codes(id)` | CASCADE | RESTRICT |
| `id_platform` | `platforms(id)` | RESTRICT | RESTRICT |

### 2.15. `z3v4y_cheat_code_sources`

Sources documentant une commande.

| Champ | Type SQL | NULL autorisé | Défaut | Contrainte | Description | Exemple |
|---|---|---|---|---|---|---|
| `id` | `INT` | Non | AUTO_INCREMENT | PK ; > 0 | Identifiant technique stable | `1` |
| `id_cheat_code` | `INT` | Non | — | FK → cheat_codes.id | Commande | `129` |
| `id_source` | `INT` | Non | — | FK → sources.id | Source | `1` |

**Unicité supplémentaire :** `(id_cheat_code, id_source)`.

| FK | Référence (préfixe commun omis) | ON DELETE | ON UPDATE |
|---|---|---|---|
| `id_cheat_code` | `cheat_codes(id)` | CASCADE | RESTRICT |
| `id_source` | `sources(id)` | RESTRICT | RESTRICT |

### 2.16. `z3v4y_parameter_value_sources`

Sources documentant une valeur de paramètre.

| Champ | Type SQL | NULL autorisé | Défaut | Contrainte | Description | Exemple |
|---|---|---|---|---|---|---|
| `id` | `INT` | Non | AUTO_INCREMENT | PK ; > 0 | Identifiant technique stable | `1` |
| `id_parameter_value` | `INT` | Non | — | FK → parameter_values.id | Valeur | `2` |
| `id_source` | `INT` | Non | — | FK → sources.id | Source | `1` |

**Unicité supplémentaire :** `(id_parameter_value, id_source)`.

| FK | Référence (préfixe commun omis) | ON DELETE | ON UPDATE |
|---|---|---|---|
| `id_parameter_value` | `parameter_values(id)` | CASCADE | RESTRICT |
| `id_source` | `sources(id)` | RESTRICT | RESTRICT |

### 2.17. `z3v4y_parameter_overrides`

Surcharges de bornes pour une commande, un paramètre cible et une valeur déclenchante.

| Champ | Type SQL | NULL autorisé | Défaut | Contrainte | Description | Exemple |
|---|---|---|---|---|---|---|
| `id` | `INT` | Non | AUTO_INCREMENT | PK ; > 0 | Identifiant technique stable | `1` |
| `id_cheat_code` | `INT` | Non | — | FK composée avec id_parameter | Commande concernée | `129` |
| `id_parameter` | `INT` | Non | — | FK composée avec id_cheat_code | Paramètre numérique cible | `2` |
| `id_parameter_value` | `INT` | Non | — | FK → parameter_values.id | Valeur déclenchante | `2` |
| `minimum_override` | `DECIMAL(20,6)` | Oui | NULL | — | Borne basse de remplacement | `NULL` |
| `maximum_override` | `DECIMAL(20,6)` | Oui | NULL | — | Borne haute de remplacement | `5` |

**Unicité supplémentaire :** `(id_cheat_code, id_parameter, id_parameter_value)`.

**Règles complémentaires :**

- Au moins une surcharge non NULL ; si les deux sont présentes, minimum_override <= maximum_override.
- Le paramètre propriétaire de la valeur déclenchante doit être associé à la même commande.
- Les bornes effectives, après remplacement individuel des bornes non NULL, doivent rester cohérentes et respecter is_integer.
- Si plusieurs valeurs déclenchantes donnent des surcharges incompatibles pour la même borne, refuser la configuration tant qu’aucune règle de priorité n’a été validée.

| FK | Référence (préfixe commun omis) | ON DELETE | ON UPDATE |
|---|---|---|---|
| `(id_cheat_code, id_parameter)` | `cheat_code_parameters(id_cheat_code, id_parameter)` | CASCADE | RESTRICT |
| `id_parameter_value` | `parameter_values(id)` | RESTRICT | RESTRICT |

## 3. Intégrité et indexation

- Toutes les FK sont NOT NULL. Les associations facultatives sont représentées par l’absence de ligne, pas par des FK NULL.
- PK techniques sur toutes les tables associatives ; UNIQUE sur les combinaisons métier pour éviter les doublons.
- Index sur les FK non déjà couvertes en tête d’un index ; index composés inverses selon les requêtes de filtrage (par pack, plateforme, source, paramètre). Ne pas dupliquer les index existants.
- RESTRICT sur les référentiels utilisés et les prérequis encore nécessaires ; CASCADE pour les associations qui n’ont plus de sens après suppression de leur propriétaire. Suppression de sources et valeurs déclenchantes : dissocier explicitement avant suppression lorsque RESTRICT.
- Les identifiants sont immuables : ON UPDATE RESTRICT. Pour les codes obsolètes, privilégier le changement de statut à la suppression.
- CHECK pour les règles locales (booléens, bornes, position, domaines fermés). Les contraintes inter-tables, cycles, cardinalités minimales et cohérence des placeholders nécessitent une validation métier transactionnelle ou un mécanisme SQL adapté au MPD.
- Prévoir une transaction lors de l’enregistrement d’un code et de ses associations ; contrôler l’état final avant commit. Le MPD devra vérifier les contraintes sur les versions MySQL/MariaDB réellement ciblées.

## 4. Points ouverts révélés par l’inventaire

1. **Paramètres mutualisés.** `freerealestate {state}` utilise `on/off`, `testingcheats {state}` utilise `true/false`, et `eco_footprint.set_eco_footprint_state {state}` utilise `0/1/2` dans l’inventaire. Le MLD ne permet pas de limiter une liste par commande. Solution sans nouvelle table : trois paramètres distincts ayant le même `name = state`, mais des identifiants et des listes différents. Ne mutualiser que les paramètres dont les valeurs et la sémantique sont identiques. Les compatibilités exactes restent à vérifier.
2. **Prérequis paramétrables.** Une FK vers la fiche `testingcheats {state}` ne spécifie pas `true`. Pour l’instant, conserver la valeur attendue dans les notes ; ne pas préremplir automatiquement sans règle.
3. **Migration du catalogue.** L’inventaire harmonisé contient 136 commandes « À vérifier » et 6 « Doute — mod à vérifier ». Le statut de publication doit être décidé sans les promouvoir automatiquement à Fonctionnel. Les commandes dépendant de mods ne sont pas dans le périmètre natif.
4. **Données manquantes.** Le thème obligatoire implique un thème Général par catégorie pour les cas sans thème ; choisir un seul thème pour les commandes multi-thèmes. Les descriptions requises doivent être complétées avant import de production. Les sources et dates de vérification manquantes restent absentes.
5. **Surcharges multiples.** Le MLD actuel ne définit pas de priorité entre plusieurs surcharges actives ; la proposition est de refuser les configurations contradictoires.

## 5. Périmètre

Ce dictionnaire décrit le catalogue. Favoris, packs possédés et préférences restent locaux en V1 ; signalements par mail, sans table dédiée. Aucun SQL exécutable ni modification du dépôt n’a été effectué. Le MPD et la projection JSON seront établis après validation.
