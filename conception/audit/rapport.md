# Cheat Companion — JSON V0.3 : correction du Pot

**Brouillon de développement pour les tests d’interface — 15 décembre 2026. Non publiable sans revue.**

## Résultat

| Indicateur | V0.1 | V0.3 |
|---|---:|---:|
| Commandes | 142 | 142 |
| Paramètres | 59 | 59 |
| Valeurs | 1117 | 1117 |
| Libellés manquants (valeur technique seule) | 571 | 0 |
| Titres techniques signalés | 25 | 0 |
| Descriptions à compléter | 41 | 0 |
| Descriptions rédigées ou reformulées | — | 142 |
| Sources URL distinctes | 22 | 34 |
| Fiches sans source | 86 | 62 |
| Fiches avec au moins une source | 56 | 80 |
| Titres de sources renseignés | 0 | 34 |
| Maximum du Pot | 3 | 3 (corrigé après V0.2) |

## Méthode et limites

- Les 571 libellés absents ont été remplacés par des libellés français éditoriaux à partir des identifiants et du contexte de l’inventaire. Ce ne sont pas 571 traductions officielles extraites des fichiers du jeu. Les notes des valeurs modifiées le précisent. Les anciens libellés sont conservés dans `enrichissements.json`.
- Les 142 descriptions sont des textes originaux rédigés pour l’interface. Les 25 titres techniques ont été francisés. Les effets des commandes internes, anciennes ou non documentées restent explicitement hypothétiques.
- Les sources d’origine ont été conservées. Les liens ajoutés proviennent de pages consultées : FAQ EA française et anglaise, guide EA 2014, guides EA de compétences et de morts, Sims Online, PC Gamer, The Sims Wiki, LifeSim. Les titres sont des libellés d’affichage éditoriaux, pas nécessairement les titres exacts des pages. Une association documentaire ne constitue pas un test de fonctionnement. Les anciens liens n’ont pas tous été revérifiés.
- Les 62 fiches sans source restent sans URL : aucune URL générique n’est présentée comme une preuve pour une commande non retrouvée. Liste ci-dessous. Les liens de packs restent inchangés (118 URL renseignées, parfois génériques ; FP01 sans URL officielle). Les descriptions des packs restent nulles, car l’enrichissement porte sur les fiches de cheats.
- Pour le Pot (P0057 / `Statistic_Skill_Toddler_Potty`), la surcharge du paramètre de niveau dans C129 revient à 3 en V0.3 après correction de la PO, conformément à l’inventaire structuré et à [LifeSim](https://lifesim.com/fr/games/sims-4/skills). L’anomalie P1 de contradiction de borne est transférée dans les anomalies traitées. Aucun test en jeu effectué.
- Les variantes `households.autopay_bills` et `stats.fill_commodities_household` sont conservées ; la FAQ EA présente des syntaxes différentes. Une note le signale.
- Aucune nouvelle commande ni valeur, aucun changement de syntaxe, de statut, d’identifiant, de pack, de structure ou de modèle. Toutes les dates de vérification restent nulles et les 142 fiches restent Doute. Aucun test en jeu.

## Anomalies

661 occurrences initiales ont reçu un traitement éditorial et une contradiction de borne a été corrigée, dont certaines deviennent des vérifications à faire (traduction officielle, effet des commandes). Le tableau `anomalies.csv` contient 1182 occurrences restantes : P1 65, P2 896, P3 221. Les anomalies structurelles et fonctionnelles précédentes non concernées sont conservées. `anomalies-traitees.csv` conserve l’historique des traitements ; `rapport-v01.md` est le rapport initial ; `rapport-v02.md` conserve la version précédente.

## Fiches sans source retrouvée

| ID | Commande | Titre |
|---:|---|---|
| 1 | `households.force_bills_due` | Déclencher l’échéance des factures |
| 3 | `households.toggle_bill_notifications` | Basculer les notifications de factures |
| 11 | `sims.modify_funds {amount}` | Ajouter ou retirer de l’argent |
| 12 | `aspirations.complete_aspiration` | Terminer toute l’aspiration |
| 14 | `aspirations.complete_objective` | Terminer un objectif |
| 15 | `autonomy.toggle_user_directed_interaction_full_autonomy_ping` | Basculer le multitâche autonome |
| 18 | `careers.add_performance` | Augmenter les performances |
| 24 | `clock.setgametime` | Modifier l’heure |
| 25 | `crafting.shorten_phases` | Accélérer la fabrication |
| 30 | `environment_score.disable` | Désactiver les effets de l’environnement |
| 31 | `environment_score.enable` | Réactiver les effets de l’environnement |
| 33 | `fire.kill` | Éteindre les incendies du terrain |
| 34 | `fire.singe_object` | Donner à un objet une apparence brûlée |
| 35 | `fire.singe_sim` | Donner au Sim une apparence brûlée |
| 42 | `households.list` | Lister les foyers et leurs identifiants |
| 43 | `inventory.purge` | Vider l’inventaire personnel du Sim actif |
| 45 | `objects.set_as_head` | Associer un objet à la tête |
| 46 | `pregnancy.start` | Déclencher une grossesse |
| 47 | `premade_household.list_premade_household_ids` | Lister les foyers prédéfinis |
| 48 | `relationship.clear` | Effacer les relations du Sim |
| 51 | `resetSim *` | Réinitialiser plusieurs Sims |
| 52 | `sims.add_to_family` | Ajouter un Sim au foyer (ancienne commande) |
| 53 | `sims.age_max_progress` | Atteindre le prochain anniversaire |
| 54 | `sims.age_up` | Faire vieillir un Sim |
| 55 | `sims.clear_all_stats` | Réinitialiser les compétences et statistiques |
| 57 | `sims.interrupt` | Interrompre les interactions |
| 58 | `sims.phase_up` | Passer à la tranche d’âge suivante |
| 60 | `sims.reset_all` | Réinitialiser l’ensemble des Sims |
| 61 | `sims.spawn` | Générer un Sim (ancienne commande) |
| 63 | `stats.set_commodity_percent` | Modifier un besoin en pourcentage |
| 66 | `careers.set_performance {value}` | Définir les performances |
| 67 | `clock.advance_game_time {hours} {minutes} {seconds}` | Avancer le temps (ancienne commande) |
| 68 | `clock.setspeed {speed}` | Modifier la vitesse du jeu |
| 72 | `fire.toggle_enabled {state}` | Autoriser les incendies |
| 73 | `fps {state}` | Afficher les FPS |
| 74 | `genealogy.find_relation {sim_id_1} {sim_id_2}` | Identifier un lien généalogique |
| 77 | `hovereffects {state}` | Surlignage au survol |
| 78 | `matchspeedstereo {state}` | Synchroniser la musique avec la vitesse du jeu |
| 80 | `relationship.add_bit {sim_id_1} {sim_id_2} {relationship_bit}` | Ajouter un lien relationnel |
| 81 | `relationship.destroy {sim_id_1} {sim_id_2}` | Supprimer une relation |
| 83 | `sims.age_add_progress {days}` | Ajouter des jours à la barre d’âge |
| 86 | `sims.remove_buff_from_all {buff}` | Retirer un état d’esprit de tous les Sims |
| 87 | `sims.set_age_speed_option {speed}` | Modifier la durée de vie |
| 88 | `sims.set_aging_enabled_option {state}` | Modifier le vieillissement des foyers joués |
| 90 | `stats.add_to_stat {stat} {value}` | Modifier une statistique |
| 93 | `objects.remove_object_set_as_head` | Retirer un objet placé sur la tête |
| 94 | `outfits.generate_outfit` | Générer une tenue |
| 95 | `outfits.get_tags` | Identifier les tags d’une tenue |
| 96 | `outfits.remove_outfit` | Supprimer une tenue |
| 98 | `sims.modify_in_cas` | Ouvrir le CAS pour le Sim actif |
| 99 | `sims.set_grubby` | Salir le Sim actif |
| 100 | `casclockspeed {speed}` | Modifier la vitesse des animations |
| 101 | `outfits.switch_outfit {index}` | Changer de tenue |
| 102 | `sims.set_handedness {sim_id}` | Modifier la latéralité |
| 104 | `bb.forceexit` | Forcer la sortie du mode Construction |
| 108 | `door.recalculate_front_door` | Recalculer la porte d’entrée |
| 109 | `door.validate_front_door` | Vérifier la porte d’entrée |
| 110 | `objects.clear_lot` | Supprimer les objets du terrain |
| 111 | `objects.clear_minor` | Supprimer les petits objets encombrants |
| 113 | `door.set_front_door {object_id}` | Définir la porte d’entrée |
| 114 | `objects.gsi_create_obj {object_id}` | Faire apparaître un objet |
| 115 | `objects.reset {object_id}` | Réinitialiser un objet |

## Contrôles effectués

- Correspondance des identifiants, commandes, valeurs techniques, associations, types et propriétés avec la V0.1.
- 571 libellés remplacés, 142 descriptions non vides, tailles des libellés et titres conformes au dictionnaire.
- Unicité des URL, intégrité des références aux sources, aucun doublon dans les associations de sources.
- Seule borne modifiée par rapport à la V0.2 : maximum de P0057, de 5 à 3. Toutes les autres bornes sont inchangées.
- Aucun statut promu, aucune date de test ajoutée.

Les fichiers d’origine et le dépôt GitHub n’ont pas été modifiés.
