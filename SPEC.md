# AI-ReadyContext 0.3

Standard d’ingénierie de contexte pour les dépôts de code travaillés par des agents IA.

- **Version** : 0.3, décembre 2026.
- **Portée** : tout dépôt git modifié par un ou plusieurs agents de codage (Claude Code, Codex, Cursor, Gemini CLI, OpenCode, Copilot, agents maison).
- **Standard voisin** : AI-ReadyDoc pour l’arbre de documentation d’un dépôt.

## 1. Objet

Ce standard définit les règles minimales pour que le contexte d’un agent reste court, vrai et suffisant, quelle que soit la taille du dépôt ou la durée de la tâche. Il couvre le dépôt lui-même (fichiers d’instructions, documentation, outils) et les sessions de travail (plans, compaction, mémoire).

## 2. Le problème : la fenêtre est un budget, pas un stock

- La précision des modèles dégrade continûment dès que l’entrée s’allonge (« context rot »), bien avant de remplir la fenêtre.
- Un agent consomme 15 à 100 fois plus de jetons qu’une session de chat pour une tâche comparable.
- Élargir la fenêtre déplace le problème, il ne le supprime pas : les fournisseurs eux-mêmes plafonnent le contexte utile.

Règle zéro : viser le plus petit ensemble de jetons à fort signal permettant le résultat attendu.

Quatre modes de panne à diagnostiquer avant toute correction :

| Mode | Symptôme | Cause |
| --- | --- | --- |
| Poisoning | l’agent reproduit une erreur ancienne | une information fausse est restée en contexte |
| Collision | l’agent alterne entre deux comportements | deux sources se contredisent |
| Confusion | l’agent choisit le mauvais outil | outils trop nombreux ou trop proches |
| Clash | l’agent ignore une règle | instructions contradictoires ou noyées |

## 3. Vocabulaire normatif

- **OBLIGATOIRE** : un dépôt conforme respecte la règle ; y contrevenir est un défaut.
- **RECOMMANDÉ** : respecter la règle, sauf décision contraire notée par écrit.
- **OPTIONNEL** : au choix.

Chaque règle est numérotée (section.rang) pour être citée sans ambiguïté.

## 4. Fichiers d’instructions

La mémoire durable d’un agent vit dans des fichiers versionnés, jamais dans la conversation : les instructions tapées en chat disparaissent à la compaction, les fichiers survivent.

- 4.1. **OBLIGATOIRE.** La racine du dépôt contient un fichier `AGENTS.md` (ou l’équivalent propre à chaque outil).
- 4.2. **OBLIGATOIRE.** Le fichier racine fait au plus 150 lignes ; un fichier de sous-projet au plus 80.
- 4.3. **OBLIGATOIRE.** Il contient : le but du dépôt, les règles critiques, un tableau « avant de faire X, lire Y », les critères de fin de tâche. Rien d’autre.
- 4.4. **OBLIGATOIRE.** Une règle n’est écrite qu’à un seul endroit ; ailleurs, on la référence par son chemin.
- 4.5. **OBLIGATOIRE.** Chaque règle critique est vérifiable par une commande ou un test.
- 4.6. **RECOMMANDÉ.** Une sous-arborescence avec des règles propres a son fichier `AGENTS.md`, référencé par le parent.
- 4.7. **RECOMMANDÉ.** Les règles à périmètre (par chemin ou type de fichier) priment sur les règles globales.
- 4.8. **OBLIGATOIRE.** Un fichier d’instructions généré automatiquement est relu et élagué par un humain avant d’être versionné.

## 5. Divulgation progressive et références

- 5.1. **OBLIGATOIRE.** Les instructions et les pages citent des chemins, identifiants ou URL ; elles n’incluent pas le contenu cité.
- 5.2. **OBLIGATOIRE.** Chaque page de la documentation humaine porte un résumé d’une ligne : ce qu’elle contient et quand la lire.
- 5.3. **OBLIGATOIRE.** L’agent charge paresseusement : il cible via index, grep et glob ; jamais de lecture groupée d’un arbre de dossiers.
- 5.4. **RECOMMANDÉ.** La recherche lexicale (grep, glob, AST) prime sur l’index sémantique ; un index accélère, il ne fait pas foi.
- 5.5. **RECOMMANDÉ.** Les procédures récurrentes (vérifier, régénérer, publier) vivent dans des skills ou commandes à divulgation progressive, pas dans le fichier d’instructions.

## 6. Compartmentalisation

Principe : **l’unité de contexte doit être l’unité de travail.** Un agent qui travaille sur un sous-ensemble du dépôt ne voit, ne sait et ne fait que ce que ce sous-ensemble exige. Arborescence exemple : `templates/repo-layout.md`.

La « vision de la codebase » se décompose en trois axes, chacun avec son mécanisme :

| Axe | Question | Mécanisme |
| --- | --- | --- |
| **Voir** | quels fichiers et outils il peut atteindre | allowlist de chemins, sandbox, permissions |
| **Savoir** | quelle connaissance il reçoit | `AGENTS.md` scopés, contrats, brief de tâche |
| **Agir** | ce qu’il peut modifier ou déclencher | zone d’écriture, outils autorisés, critères de fin scopés |

Règles :

- 6.1. **OBLIGATOIRE.** Chaque module est une unité de contexte : son code, ses tests, son `CONTRACT.md` et son `AGENTS.md` propre vivent ensemble. La prose documentaire humaine, elle, est centralisée et exclue de la lecture agent (§7).
- 6.2. **OBLIGATOIRE.** Chaque module n’expose qu’un contrat : API publique, événements émis, données possédées. Les autres parties lisent le contrat, jamais l’implémentation.
- 6.3. **OBLIGATOIRE.** Les frontières sont exécutables : des tests d’architecture vérifient qu’aucun import ne franchit un module hors de son contrat et que le graphe de dépendances est acyclique.
- 6.4. **OBLIGATOIRE.** Chaque tâche est scopée : un glob de chemins, les contrats référencés, des critères de fin scopés. Le harnais n’injecte que les fichiers d’instructions du scope.
- 6.5. **OBLIGATOIRE.** Chaque agent a exactement une zone d’écriture ; il ne modifie aucun fichier hors de son scope.
- 6.6. **RECOMMANDÉ.** L’accès en lecture et aux outils est limité aux chemins du scope ; l’accès « au cas où » est interdit.
- 6.7. **RECOMMANDÉ.** Une tâche qui ne tient pas dans le contexte d’un seul module se découpe aux frontières de contrat : on change le contrat d’abord, puis les implémentations scopées.
- 6.8. **RECOMMANDÉ.** La coordination entre agents passe par le plan d’exécution, pas par un contexte partagé.

## 7. Documentation et `.agentignore`

Principe : **la documentation ne quitte pas le dépôt, elle quitte le contexte de l’agent.** Elle reste versionnée, reviewable et près du code ; elle est seulement exclue de l’ensemble de lecture par défaut des agents.

Deux types de documentation, deux destinations :

| Type | Exemples | Où elle vit | Lue par l’agent worker ? |
| --- | --- | --- | --- |
| Doc agent | `CONTRACT.md`, `AGENTS.md`, README court | Dans le module | Oui, à la demande, scopée |
| Doc humaine | tutos, guides, rationnels | Centralisée (`docs/`) | Non — exclue par `.agentignore` |

Règles :

- 7.1. **OBLIGATOIRE.** La documentation humaine vit dans le dépôt — versionnée, reviewable, près du code — mais est exclue de l’ensemble de lecture par défaut des agents.
- 7.2. **OBLIGATOIRE.** Un fichier `.agentignore` à la racine liste les chemins exclus de la lecture agent.
- 7.3. **OBLIGATOIRE.** L’`AGENTS.md` racine porte la note : « Ne pas lire les chemins listés dans `.agentignore`. »
- 7.4. **OBLIGATOIRE.** Ne jamais ignorer : tests, `CONTRACT.md`, `AGENTS.md` — ce sont des signaux à forte valeur.
- 7.5. **OBLIGATOIRE.** La doc agent (contrat, `AGENTS.md`, README court) reste dans le module ; la prose humaine est centralisée.
- 7.6. **RECOMMANDÉ.** Conserver un noyau de rationnels d’architecture courts (type ADR) : le « pourquoi » que le code ne dit pas.
- 7.7. **RECOMMANDÉ.** `.agentignore` couvre aussi `.agent-log/`, les artefacts générés et les lockfiles.

## 8. Journal et Intégrateur-doc

Principe : **la documentation est une préoccupation séparée, intégrée de façon asynchrone par un agent dédié.** Ces règles s’appliquent dès que le dépôt adopte la journalisation.

- 8.1. **RECOMMANDÉ.** Les agents consignent leur activité dans `.agent-log/` : un fichier par activité (`<date>-<scope>.md`), append-only pour les workers.
- 8.2. **OBLIGATOIRE.** Les fichiers de journal sont exclus de la lecture des workers par `.agentignore` (7.2) ; seul l’Intégrateur-doc les lit.
- 8.3. **OBLIGATOIRE.** L’agent Intégrateur-doc est exempté de `.agentignore` : lire et mettre à jour la doc humaine est son métier.
- 8.4. **OBLIGATOIRE.** Le déclencheur de l’intégration est explicite (fin de session, fusion, ou planifié) ; une file non relue gonfle sans borne.
- 8.5. **OBLIGATOIRE.** Les critères de triage « cette activité change-t-elle la documentation ? » sont écrits dans les instructions de l’intégrateur.
- 8.6. **RECOMMANDÉ.** L’intégrateur met à jour la documentation, puis supprime le fichier de journal traité : la file se vide, la doc à jour devient le durable.
- 8.7. **RECOMMANDÉ.** Une entrée de journal reste minimale : quoi, pourquoi, modules touchés, impact documentaire possible.

## 9. Outils et sorties

- 9.1. **RECOMMANDÉ.** Ensemble d’outils actif minimal et sans chevauchement : au plus 20 outils.
- 9.2. **OBLIGATOIRE** (outils maison). Chaque outil renvoie le minimum utile : pas de déversement brut, pas de log verbeux.
- 9.3. **RECOMMANDÉ.** Toute sortie d’outil dépassant environ 10 000 jetons est écrite sur disque ; l’historique ne garde qu’une prévisualisation bornée et le chemin de relecture.
- 9.4. **RECOMMANDÉ.** Les définitions d’outils ne changent pas en cours de session : on masque, on ne retire pas.
- 9.5. **RECOMMANDÉ.** Chaque serveur MCP ou skill ajouté justifie son coût en jetons par un gain mesuré.

## 10. Sessions longues : plans, relais, compaction

- 10.1. **RECOMMANDÉ.** Toute tâche tenue de plusieurs dizaines d’appels d’outils reçoit un plan d’exécution auto-suffisant (gabarit `templates/execution-plan.md`).
- 10.2. **OBLIGATOIRE** (plan écrit). Un plan énonce but, critères de fin, contraintes, étapes, impasses ; un agent démarré dans un contexte frais doit pouvoir l’exécuter sans information supplémentaire.
- 10.3. **RECOMMANDÉ.** Un fichier de relais de session (gabarit `templates/session-handoff.md`) tient à jour : objectif courant, décisions, questions ouvertes, chemins morts, étape suivante.
- 10.4. **OBLIGATOIRE** (compaction configurable). La compaction purge d’abord les vieilles sorties d’outils, puis résume en préservant décisions, bugs non résolus, tentatives échouées et étape suivante.
- 10.5. **OBLIGATOIRE.** La compression n’est acceptable que si elle est réversible : tout ce qui quitte le contexte reste atteignable par un chemin (fichier, URL, git).
- 10.6. **RECOMMANDÉ.** On compacte aux jalons, pas en pleine implémentation.
- 10.7. **RECOMMANDÉ.** La liste de tâches et l’objectif courant sont récités en fin de contexte pour contrer le biais positionnel.

## 11. Sous-agents

- 11.1. **RECOMMANDÉ.** L’exploration (lire beaucoup de fichiers pour répondre à une question) est déléguée à un sous-agent à fenêtre isolée, qui rend une synthèse bornée (environ 2 000 jetons).
- 11.2. **RECOMMANDÉ.** Les chaînes de sous-agents restent plates : un niveau.
- 11.3. **OBLIGATOIRE.** Pas de sous-agents parallèles sur une même zone d’écriture : les conflits d’actions sont interdits.

## 12. Erreurs et vérification

- 12.1. **RECOMMANDÉ.** Les tentatives échouées et les messages d’erreur restent en contexte : c’est le signal le moins cher pour ne pas refaire les mêmes pas.
- 12.2. **RECOMMANDÉ.** On injecte les vrais résultats de tests plutôt que leur description.
- 12.3. **OBLIGATOIRE.** « Terminé » se définit par des vérifications exécutables (tests, linters, builds), jamais par avis.
- 12.4. **RECOMMANDÉ.** Toute règle ajoutée aux instructions cite la panne observée qui la motive ou la commande qui la vérifie.

## 13. Mesure

- 13.1. **RECOMMANDÉ.** Avant de modifier le contexte (règle, skill, serveur MCP), identifier 3 à 5 tâches représentatives du dépôt.
- 13.2. **RECOMMANDÉ.** Après la modification, rejouer ces tâches et comparer : terminé sans correction, nombre de tours, jetons consommés.
- 13.3. **RECOMMANDÉ.** Les jetons par session et le taux de succès sont suivis dans le temps ; sans mesure, toute optimisation est une croyance.

## 14. Antipatterns

Interdits sans exception :

- Mettre un horodatage ou une valeur volatile dans le préfixe stable du prompt : chaque changement casse le cache.
- Inclure un fichier entier quand un chemin et un résumé suffisent.
- Dupliquer une règle : une règle, un endroit, des références ailleurs.
- Faire confiance à une fenêtre « d’un million de jetons » : la précision dégrade bien avant.
- Laisser un agent lire un arbre de documentation en mode groupé.
- Purger les erreurs du contexte pour « nettoyer » : c’est du signal.
- Ajouter une règle sans panne observée ni commande de vérification.
- Croire que « le modèle sait » : ce qui n’est pas dans la fenêtre n’existe pas.
- Créer un module central dont toutes les dépendances passent : la compartmentalisation devient impossible.
- Donner l’accès en lecture à tout le dépôt « au cas où » : l’agent finira par tout lire.
- Sortir la doc du dépôt « pour alléger le contexte » : elle pourrit et dérive du code ; on l’exclut de la lecture agent, on ne l’éloigne pas.
- Mettre les tests ou les contrats dans `.agentignore` : on coupe l’agent de sa meilleure source de signal.

## 15. Dépôt conforme : checklist

- [ ] `AGENTS.md` racine d’au plus 150 lignes, versionné, sans duplication, routé vers la documentation.
- [ ] Un `AGENTS.md` par sous-projet à règles propres.
- [ ] Chaque module est une unité de contexte : code, tests, `AGENTS.md`, contrat.
- [ ] Chaque tâche déclare un scope (glob), ses contrats référencés et ses tests scopés.
- [ ] `.agentignore` présent à la racine et référencé par l’AGENTS.md.
- [ ] Doc humaine centralisée et exclue de la lecture agent ; doc agent (contrats, AGENTS.md) dans les modules.
- [ ] (Si journalisation) File `.agent-log/` et Intégrateur-doc définis, avec déclencheur et critères de triage écrits.
- [ ] Chaque page de documentation humaine a un résumé « quoi / quand lire ».
- [ ] Gabarits de plan d’exécution et de relais de session disponibles.
- [ ] Critères de fin de tâche = commandes exécutables.
- [ ] Ensemble d’outils et serveurs MCP minimal et justifié.
- [ ] 3 à 5 tâches de référence identifiées pour mesurer les changements de contexte.

## 16. Versionnage

- 0.3 (décembre 2026) : documentation hors contexte agent (§7), journal et Intégrateur-doc (§8), affinage de 6.1.
- 0.2 (décembre 2026) : ajout de la section Compartmentalisation (§6) et du gabarit d’arborescence `templates/repo-layout.md`.
- 0.1 (décembre 2026) : première version.
- Toute modification lève la version mineure et se note dans `README.md`.