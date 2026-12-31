# AI-ReadyLayout 0.4

Standard d'agencement de dépôt pour les dépôts de code travaillés par des agents IA.

- **Version** : 0.4, décembre 2026.
- **Portée** : tout dépôt git modifié par un ou plusieurs agents de codage (Claude Code, Codex, Cursor, Gemini CLI, OpenCode, Copilot, agents maison).
- **Orientation** : TypeScript. Les conventions citées (`contract.ts`, schémas vérifiables, tests d'architecture) en découlent.
- **Standard voisin** : AI-ReadyDoc pour l'arbre de documentation d'un dépôt.

## 1. Objet

Définir les règles minimales pour que le contexte d'un agent reste court, vrai et suffisant, quelle que soit la taille du dépôt ou la durée de la tâche.

La fenêtre est un budget, pas un stock : la précision des modèles dégrade continûment dès que l'entrée s'allonge (« context rot »), bien avant de la remplir. Élargir la fenêtre déplace le problème, il ne le supprime pas. Règle zéro : viser le plus petit ensemble de jetons à fort signal permettant le résultat attendu.

Quatre pannes à diagnostiquer avant toute correction : **poisoning** (une erreur ancienne est reproduite), **collision** (deux sources se contredisent), **confusion** (trop d'outils ou trop proches), **clash** (une règle est ignorée ou noyée).

## 2. Vocabulaire normatif

- **OBLIGATOIRE** : un dépôt conforme respecte la règle ; y contrevenir est un défaut.
- **RECOMMANDÉ** : respecter la règle, sauf décision contraire notée par écrit.
- **OPTIONNEL** : au choix.

Chaque règle est numérotée (section.rang) pour être citée sans ambiguïté.

## 3. Fichiers d'instructions

La mémoire durable d'un agent vit dans des fichiers versionnés, jamais dans la conversation : les instructions tapées en chat disparaissent à la compaction, les fichiers survivent.

- 3.1. **OBLIGATOIRE.** La racine du dépôt contient un fichier `AGENTS.md` (ou l'équivalent propre à chaque outil) ; il fait au plus 150 lignes, un fichier de sous-projet au plus 80.
- 3.2. **OBLIGATOIRE.** Il contient : le but du dépôt, les règles critiques, un tableau « avant de faire X, lire Y », les critères de fin de tâche. Rien d'autre.
- 3.3. **OBLIGATOIRE.** Une règle n'est écrite qu'à un seul endroit ; ailleurs, on la référence par son chemin.
- 3.4. **OBLIGATOIRE.** Chaque règle critique est vérifiable par une commande ou un test.
- 3.5. **RECOMMANDÉ.** Une sous-arborescence avec des règles propres a son `AGENTS.md`, référencé par le parent ; les règles à périmètre priment sur les règles globales.

## 4. Divulgation progressive

- 4.1. **OBLIGATOIRE.** Les instructions et les pages citent des chemins, identifiants ou URL ; elles n'incluent pas le contenu cité.
- 4.2. **OBLIGATOIRE.** L'agent charge paresseusement : il cible via index, grep et glob ; jamais de lecture groupée d'un arbre de dossiers.
- 4.3. **RECOMMANDÉ.** La recherche lexicale (grep, glob, AST) prime sur l'index sémantique ; les procédures récurrentes vivent dans des skills ou commandes, pas dans le fichier d'instructions.

## 5. Layout et contrats

Principe : **l'unité de contexte doit être l'unité de travail.** Un agent qui travaille sur un sous-ensemble du dépôt ne voit, ne sait et ne fait que ce que ce sous-ensemble exige. Arborescence exemple : `templates/repo-layout.md`.

- 5.1. **OBLIGATOIRE.** Chaque module est une unité de contexte : son code, ses tests, son `contract.ts` et son `AGENTS.md` propre vivent ensemble.
- 5.2. **OBLIGATOIRE.** Chaque module n'expose que son contrat : `contract.ts` porte l'API publique typée, les ports et les événements émis ; son `AGENTS.md` déclare les données possédées et les invariants. Les autres parties lisent le contrat, jamais l'implémentation.
- 5.3. **OBLIGATOIRE.** Les frontières sont exécutables : des tests d'architecture vérifient qu'aucun import ne franchit un module hors de son `contract.ts` et que le graphe de dépendances est acyclique.
- 5.4. **OBLIGATOIRE.** À une frontière runtime (HTTP, file de messages), le contrat est un schéma vérifiable (zod, JSON Schema) dont les types sont dérivés : une seule source de vérité.
- 5.5. **OBLIGATOIRE.** Chaque tâche est scopée : un glob de chemins, les contrats référencés, des critères de fin scopés. Le harnais n'injecte que les fichiers d'instructions du scope.
- 5.6. **OBLIGATOIRE.** Chaque agent a exactement une zone d'écriture et n'accède qu'aux chemins et outils de son scope ; l'accès « au cas où » est interdit.
- 5.7. **RECOMMANDÉ.** Une tâche qui ne tient pas dans le contexte d'un seul module se découpe aux frontières de contrat : on change le contrat d'abord, puis les implémentations scopées. La coordination entre agents passe par le plan d'exécution, pas par un contexte partagé.

## 6. Documentation et `.agentignore`

Principe : **la documentation ne quitte pas le dépôt, elle quitte le contexte de l'agent.** Elle reste versionnée, reviewable et près du code ; elle est seulement exclue de l'ensemble de lecture par défaut des agents.

- 6.1. **OBLIGATOIRE.** La documentation humaine vit dans le dépôt (`docs/`) mais est exclue de l'ensemble de lecture par défaut des agents, par un fichier `.agentignore` à la racine.
- 6.2. **OBLIGATOIRE.** L'`AGENTS.md` racine porte la note : « Ne pas lire les chemins listés dans `.agentignore`. »
- 6.3. **OBLIGATOIRE.** Ne jamais ignorer : tests, `contract.ts`, `AGENTS.md` — ce sont des signaux à forte valeur.
- 6.4. **RECOMMANDÉ.** Conserver un noyau de rationnels d'architecture courts (type ADR) : le « pourquoi » que le code ne dit pas. `.agentignore` couvre aussi `.agent-log/`, les artefacts générés et les lockfiles.

## 7. Journal et Intégrateur-doc

Principe : **la documentation est une préoccupation séparée, intégrée de façon asynchrone par un agent dédié.** Ces règles s'appliquent dès que le dépôt adopte la journalisation.

- 7.1. **RECOMMANDÉ.** Les agents consignent leur activité dans `.agent-log/` : un fichier par activité (`<date>-<scope>.md`), append-only pour les workers. La file est exclue de leur lecture ; seul l'Intégrateur-doc la lit et met à jour la documentation humaine.
- 7.2. **OBLIGATOIRE.** Le déclencheur de l'intégration est explicite (fin de session, fusion, ou planifié) ; les critères de triage « cette activité change-t-elle la documentation ? » sont écrits dans les instructions de l'intégrateur.
- 7.3. **RECOMMANDÉ.** Entrée minimale (quoi, pourquoi, modules touchés) ; l'intégrateur met à jour la documentation, puis supprime le fichier traité : la file se vide, la doc à jour devient le durable.

## 8. Outils et sorties

- 8.1. **RECOMMANDÉ.** Ensemble d'outils actif minimal et sans chevauchement : au plus 20 outils ; tout serveur MCP ou skill ajouté justifie son coût en jetons par un gain mesuré.
- 8.2. **RECOMMANDÉ.** Les définitions d'outils ne changent pas en cours de session : on masque, on ne retire pas.

## 9. Sessions longues

- 9.1. **RECOMMANDÉ.** Toute tâche tenant de plusieurs dizaines d'appels d'outils reçoit un plan d'exécution auto-suffisant (gabarit `templates/execution-plan.md`) et un fichier de relais de session (gabarit `templates/session-handoff.md`).
- 9.2. **OBLIGATOIRE.** Un plan énonce but, critères de fin, contraintes, étapes, impasses ; un agent démarré dans un contexte frais doit pouvoir l'exécuter sans information supplémentaire.
- 9.3. **OBLIGATOIRE.** La compaction purge d'abord les vieilles sorties d'outils, puis résume en préservant décisions, bugs non résolus, tentatives échouées et étape suivante. Elle n'est acceptable que si elle est réversible : tout ce qui quitte le contexte reste atteignable par un chemin (fichier, URL, git). On compacte aux jalons, pas en pleine implémentation.
- 9.4. **RECOMMANDÉ.** La liste de tâches et l'objectif courant sont récités en fin de contexte pour contrer le biais positionnel.

## 10. Sous-agents

- 10.1. **RECOMMANDÉ.** L'exploration (lire beaucoup de fichiers pour répondre à une question) est déléguée à un sous-agent à fenêtre isolée, qui rend une synthèse bornée (environ 2 000 jetons). Les chaînes de sous-agents restent plates : un niveau.
- 10.2. **OBLIGATOIRE.** Pas de sous-agents parallèles sur une même zone d'écriture.

## 11. Erreurs et vérification

- 11.1. **RECOMMANDÉ.** Les tentatives échouées et les messages d'erreur restent en contexte : c'est le signal le moins cher pour ne pas refaire les mêmes pas. On injecte les vrais résultats de tests plutôt que leur description.
- 11.2. **OBLIGATOIRE.** « Terminé » se définit par des vérifications exécutables (tests, linters, builds), jamais par avis.
- 11.3. **RECOMMANDÉ.** Toute règle ajoutée aux instructions cite la panne observée qui la motive ou la commande qui la vérifie.

## 12. Mesure

- 12.1. **RECOMMANDÉ.** Avant de modifier le contexte (règle, skill, serveur MCP), identifier 3 à 5 tâches représentatives ; après, les rejouer et comparer : terminé sans correction, nombre de tours, jetons consommés. Les jetons par session et le taux de succès sont suivis dans le temps ; sans mesure, toute optimisation est une croyance.

## 13. Antipatterns

Interdits sans exception :

- Mettre une valeur volatile dans le préfixe stable du prompt : chaque changement casse le cache.
- Inclure un fichier entier quand un chemin et un résumé suffisent ; lire un arbre de documentation en mode groupé.
- Dupliquer une règle : une règle, un endroit, des références ailleurs.
- Faire confiance à une fenêtre « d'un million de jetons » ou croire que « le modèle sait » : la précision dégrade bien avant, et ce qui n'est pas dans la fenêtre n'existe pas.
- Purger les erreurs du contexte pour « nettoyer » : c'est du signal.
- Ajouter une règle sans panne observée ni commande de vérification.
- Créer un module central dont toutes les dépendances passent : la compartmentalisation devient impossible.
- Donner l'accès en lecture à tout le dépôt « au cas où » : l'agent finira par tout lire.
- Sortir la doc du dépôt « pour alléger le contexte » : elle pourrit et dérive du code ; on l'exclut de la lecture agent, on ne l'éloigne pas.
- Mettre les tests ou les contrats dans `.agentignore` : on coupe l'agent de sa meilleure source de signal.

## 14. Dépôt conforme : checklist

- [ ] `AGENTS.md` racine d'au plus 150 lignes, versionné, sans duplication, routé vers la documentation.
- [ ] Chaque module est une unité de contexte : code, tests, `contract.ts`, `AGENTS.md`.
- [ ] Des tests d'architecture vérifient les frontières et l'acyclicité du graphe de dépendances.
- [ ] Chaque tâche déclare un scope (glob), ses contrats référencés et ses tests scopés.
- [ ] `.agentignore` présent à la racine, référencé par l'`AGENTS.md` ; jamais de tests, `contract.ts` ni `AGENTS.md` dedans.
- [ ] Doc humaine centralisée dans `docs/`, exclue de la lecture agent ; chaque page a un résumé « quoi / quand lire ».
- [ ] (Si journalisation) File `.agent-log/` et Intégrateur-doc définis, avec déclencheur et critères de triage écrits.
- [ ] Gabarits de plan d'exécution et de relais de session disponibles.
- [ ] Critères de fin de tâche = commandes exécutables.
- [ ] Ensemble d'outils minimal et justifié.
- [ ] 3 à 5 tâches de référence identifiées pour mesurer les changements de contexte.

## 15. Versionnage

- 0.4 (décembre 2026) : renommage AI-ReadyLayout, orientation TypeScript ; contrat unique `contract.ts` par module ; refiltrage minimaliste (règles fusionnées, sections compressées).
- 0.3 (décembre 2026) : documentation hors contexte agent, journal et Intégrateur-doc, affinage de l'unité de contexte.
- 0.2 (décembre 2026) : ajout de la section Layout et contrats et du gabarit d'arborescence `templates/repo-layout.md`.
- 0.1 (décembre 2026) : première version.
- Toute modification lève la version mineure et se note dans `README.md`.
