<!--
AI-ReadyContext 0.3 — entrée de journal : .agent-log/<date>-<scope>.md
Un fichier par activité, append-only pour les workers (SPEC 8.1).
L'Intégrateur-doc lit la file, trie, met à jour la doc, puis supprime le fichier traité (SPEC 8.6).
Entrée minimale : ne pas y déverser du contexte (SPEC 8.7).
-->

# Activité : [titre court]

- **Date** : [AAAA-MM-JJ]
- **Scope** : [glob de chemins touchés]
- **Modules** : [modules concernés]

## Ce qui a changé

[Une à trois phrases : quoi, et surtout pourquoi.]

## Impact documentaire possible

À cocher par le worker ; l'Intégrateur-doc tranche (SPEC 8.5).

- [ ] Rien — changement interne, sans effet visible.
- [ ] Contrat modifié → mettre à jour le `CONTRACT.md` du module.
- [ ] Comportement visible → doc humaine possible (guide, référence).
- [ ] Décision architecturale → ADR court (le « pourquoi » que le code ne dit pas).

## Références

- [Fichiers, PR, issues liées.]