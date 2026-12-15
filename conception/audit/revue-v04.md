# Revue V0.4 — qualification native, paramètres, prérequis

15 décembre 2026. Revue documentaire partielle, pas de test en jeu. L'issue #1 reste ouverte.

## Résultat

Les 142 fiches sont classées dans qualification-v04.json. Une famille documentée ne garantit pas la validité de toutes ses valeurs. Aucun statut Fonctionnel n'est attribué. Aucun ID supprimé. Les 1117 valeurs restent dans le référentiel initial ; la revue ne valide pas individuellement chacune d'elles.

- a_verifier : 76
- famille_documentee : 37
- syntaxe_ou_combinaisons_a_arbitrer : 7
- syntaxe_incomplete : 14
- mod_ou_acces_natif_incertain : 8

## Corrections et précisions

- #1 : Commande listée dans le guide communautaire ; disponibilité actuelle à tester.
- #3 : Commande listée dans le guide communautaire ; disponibilité actuelle à tester.
- #7 : Utiliser depuis la carte des mondes ; conserver on/off selon EA.
- #8 : Divergence : EA indique household.autopay_bills, Sims Community households.autopay_bills. Ne pas trancher sans test.
- #10 : Solde fixé, et non montant ajouté ; entier 0 à 9 999 999 selon Sims Community. Activer testingcheats true.
- #11 : Montant signé ; le guide confirme l’ajout mais ne donne pas de bornes. Ne pas inventer de limite.
- #13 : Activer testingcheats true selon les instructions générales du mode Vie ; sélectionner le Sim concerné.
- #44 : Commande documentée par Carl ; sélectionner le Sim concerné. Disponibilité actuelle à tester.
- #56 : Sélectionner le Sim dont les besoins doivent être remplis ; testingcheats conseillé selon les instructions EA du mode Vie.
- #62 : EA documente stats.fill_all_commodities_household ; l’ancienne forme stats.fill_commodities_household reste une variante à tester.
- #82 : Prénom et nom du Sim cible ; commande de réinitialisation, pas de suppression.
- #84 : Identifiant à conserver comme chaîne de chiffres ; les noms composés et les guillemets doivent être testés.
- #85 : Sélectionner le Sim ; points entiers ; maximum non établi. Activer testingcheats true.
- #92 : Activer testingcheats true avant la commande, puis ouvrir le CAS du Sim concerné.
- #97 : Sélectionner un Sim ayant une tenue professionnelle ; ouvre le CAS dédié.
- #100 : Plage 0 à 10 documentée ; 0 immobilise, 1 vitesse normale. Décimales à tester.
- #107 : Activer bb.showhiddenobjects avant cette commande, puis consulter le catalogue Construction/Achat.
- #116 : 51201 (crédits de Batuu) documenté avec testingcheats true ; les trois autres monnaies restent candidates, non validées pour cette action.
- #117 : 40961 + true (pouvoirs vampires), 40962 + false (faiblesses) documentés. ID du vampire requis. Autres monnaies et combinaisons non validées ; ne pas proposer toutes les combinaisons.
- #118 : Activer testingcheats true ; commerce, restaurant ou clinique possédé et ouvert selon le type d’avantage. Vérifier les conditions propres à chaque avantage.
- #119 : ID du Sim et monnaie adaptée à l’avantage : 61441 pour avantages de célébrité, 40961 pour pouvoirs vampires ; rang et incompatibilités à vérifier. Ne pas activer un générateur de combinaisons libres.
- #120 : Activer testingcheats true et sélectionner le Sim. Pour promotion/rétrogradation/retrait/retraite, vérifier carrière actuelle et compatibilité de l’action ; la liste commune ne prouve pas chaque combinaison.
- #121 : Activer testingcheats true et sélectionner le Sim. Pour promotion/rétrogradation/retrait/retraite, vérifier carrière actuelle et compatibilité de l’action ; la liste commune ne prouve pas chaque combinaison.
- #122 : Activer testingcheats true et sélectionner le Sim. Pour promotion/rétrogradation/retrait/retraite, vérifier carrière actuelle et compatibilité de l’action ; la liste commune ne prouve pas chaque combinaison.
- #123 : Activer testingcheats true et sélectionner le Sim. Pour promotion/rétrogradation/retrait/retraite, vérifier carrière actuelle et compatibilité de l’action ; la liste commune ne prouve pas chaque combinaison.
- #124 : Activer testingcheats true et sélectionner le Sim. Pour promotion/rétrogradation/retrait/retraite, vérifier carrière actuelle et compatibilité de l’action ; la liste commune ne prouve pas chaque combinaison.
- #126 : Montant entier de -100 à 100 pour les jauges de relation ; les sentiments nécessitent une qualification distincte. Sélectionner des noms valides.
- #129 : Sélectionner le Sim et respecter l’âge de la compétence. EA confirme Major_Photography et AdultMajor_EquestrianSkill ; Pot 3, autres compétences bambin 5, enfant 10, vampire 15 selon les guides. Les alias et compétences cachées restent à tester.
- #133 : Le guide indique aussi une forme sans argument. Les tags de packs ne prouvent pas la présence d’objets CAS verrouillés. Ne pas déclarer tous les tags fonctionnels.
- #142 : Montant entier ; sélectionner le Sim concerné. Bornes non documentées dans la source consultée.
- #143 : Activer testingcheats true ; 0 vert, 1 neutre, 2 industriel ; quartier courant.
- #146 : ID du cheval obtenu avec sims.get_sim_id_by_name si inconnu ; niveau entier 1 à 10 pour les quatre compétences. L’ID est une donnée requise, pas une commande à répéter si déjà connue.
- #59 : Hors catalogue natif qualifié : accès sans mod non établi, sources contradictoires ou famille de commandes signalée comme verrouillée. À isoler avant publication.
- #79 : Hors catalogue natif qualifié : accès sans mod non établi, sources contradictoires ou famille de commandes signalée comme verrouillée. À isoler avant publication.
- #86 : Hors catalogue natif qualifié : accès sans mod non établi, sources contradictoires ou famille de commandes signalée comme verrouillée. À isoler avant publication.
- #127 : Hors catalogue natif qualifié : accès sans mod non établi, sources contradictoires ou famille de commandes signalée comme verrouillée. À isoler avant publication.
- #128 : Hors catalogue natif qualifié : accès sans mod non établi, sources contradictoires ou famille de commandes signalée comme verrouillée. À isoler avant publication.
- #136 : Hors catalogue natif qualifié : accès sans mod non établi, sources contradictoires ou famille de commandes signalée comme verrouillée. À isoler avant publication.
- #138 : Hors catalogue natif qualifié : accès sans mod non établi, sources contradictoires ou famille de commandes signalée comme verrouillée. À isoler avant publication.
- #139 : Hors catalogue natif qualifié : accès sans mod non établi, sources contradictoires ou famille de commandes signalée comme verrouillée. À isoler avant publication.

## Arbitrages indispensables

- Les huit commandes signalées mod_ou_acces_natif_incertain doivent être écartées du catalogue publiable ; elles sont conservées dans le brouillon pour éviter une suppression irréversible sans validation PO.
- Les commandes internes ou à syntaxe incomplète ne sont pas déclarées natives faute de preuve. Le guide communautaire comprend aussi des commandes de debug et des commandes nécessitant des mods.
- Les compétences documentées ont des maxima 3, 5, 10 ou 15 ; les variantes techniques contradictoires restent à vérifier. Les 81 options de compétence ne sont pas toutes confirmées.
- Les carrières, sentiments, traits, avantages et statistiques exigent une qualification par valeur et, le cas échéant, par action. Les listes mutualisées ne sont pas une preuve de compatibilité universelle. Les bornes nulles signifient inconnues ou non applicables, jamais absence de limite garantie.
- Les avantages de célébrité, vampire et magie nécessitent une association conditionnelle entre avantage et monnaie, non exprimable par les seules surcharges numériques. Ne pas activer ces générateurs avant arbitrage. Les exemples documentés ne constituent pas une table exhaustive.
- Pour les ID, distinguer la récupération de l'identifiant (si inconnu) d'un prérequis obligatoire. Pour testingcheats, préciser true dans les notes ; une relation vers la fiche 91 ne suffit pas à préciser l'état. Une liste vide signifie non documenté sauf preuve d'absence.
- Ne pas considérer les sources ou plateformes comme entièrement vérifiées. Les anomalies historiques restent dans anomalies.csv ; ce rapport complète, ne remplace pas, leur suivi.

## Sources consultées

- [EA FAQ](https://www.ea.com/games/the-sims/the-sims-4/faq/cheats)
- [EA guide 2014](https://cdn-assets-ts4.pulse.ea.com/Guide/TheSims4_PlayersGuide_FRENCH.pdf#page=12)
- [EA photographie](https://help.ea.com/en/articles/the-sims/the-sims-4/photography-skill/)
- [EA équitation](https://help.ea.com/en/articles/the-sims/the-sims-4/horse-riding-skill/)
- [EA bambins](https://help.ea.com/en/articles/the-sims/the-sims-4/toddler-skills/)
- [Sims Community](https://simscommunity.info/sims-4-cheats/)
- [Sims Online](https://sims-online.com/sims-4-game-info/sims-4-game-cheats-codes/)
- [Carl](https://www.carls-sims-4-guide.com/cheats.php)

## Contrôles automatisés de structure

- [x] 142 IDs de commande uniques
- [x] Commandes uniques
- [x] Paramètres et placeholders concordants
- [x] Prérequis existants sans autoréférence
- [x] Prérequis sans cycle
- [x] Sources existantes
- [x] Bornes cohérentes
- [x] Surcharges référencées
- [x] Statuts Doute et dates nulles

## Limites

Cette passe ne garantit ni l'exhaustivité ni la disponibilité native sur la version installée. Les critères de #1 restent partiels. La validation en jeu sans mods, sur une sauvegarde dédiée, est indispensable pour lever les contradictions. Les fichiers de développement sont encore des brouillons.
