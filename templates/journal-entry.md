<!--
AI-ReadyLayout 0.4 — entrée de journal : .agent-log/<date>-<scope>.md
Un fichier par activité, append-only pour les workers (SPEC 7.1).
L'Intégrateur-doc lit la file, trie, met à jour la doc, puis supprime le fichier traité (SPEC 7.3).
Entrée minimale : ne pas y déverser du contexte (SPEC 7.3).
-->

# Activité : [titre court]

- **Date** : [AAAA-MM-JJ]
- **Scope** : [glob de chemins touchés]
- **Modules** : [modules concernés]

## Ce qui a changé

[Une à trois phrases : quoi, et surtout pourquoi.]

## Impact documentaire possible

À cocher par le worker ; l'Intégrateur-doc tranche (SPEC 7.2).

- [ ] Rien — changement interne, sans effet visible.
- [ ] Contrat modifié → mettre à jour le `contract.ts` du module.
- [ ] Comportement visible → doc humaine possible (guide, référence).
- [ ] Décision architecturale → ADR court (le « pourquoi » que le code ne dit pas).

## Références

- [Fichiers, PR, issues liées.]
