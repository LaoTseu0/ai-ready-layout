<!--
AI-ReadyLayout 0.4 — arborescence exemple d'un dépôt compartmentalisé.
Illustre les sections 5, 6 et 7 de SPEC.md. Ce n'est pas un gabarit à remplir :
on adapte la profondeur au projet (un petit dépôt peut tenir en trois modules).
-->

# Arborescence exemple : dépôt compartmentalisé

Chaque module est une unité de contexte (SPEC 5.1). La racine route, les contrats délimitent, `.agentignore` borne la lecture, les tests exécutent les frontières.

```
repo/
├── AGENTS.md                      # racine : but, règles critiques, routage + note .agentignore
├── .agentignore                   # chemins exclus de la lecture agent (SPEC §6)
├── .agent-log/                    # file d'activité des agents — lue par l'Intégrateur-doc seul (SPEC §7)
├── harness/                       # configuration du harnais : permissions et allowlists par scope
│   ├── scopes.yaml                # scope -> chemins, outils autorisés, tests scopés
│   └── permissions.json           # axes Voir et Agir (SPEC §5)
├── packages/
│   ├── shared-contracts/          # types et ports partagés, zéro comportement
│   │   ├── AGENTS.md
│   │   └── src/                   # aucune logique — le lire ne fuite aucune implémentation
│   ├── auth/                      # unité de contexte 1
│   │   ├── AGENTS.md              # règles propres à auth (<= 80 lignes) ; données possédées, invariants
│   │   ├── contract.ts            # contrat exécutable : API publique typée, ports, événements émis
│   │   ├── src/
│   │   └── test/                  # tests scopés : npm test --workspace auth
│   ├── billing/                   # unité de contexte 2
│   │   ├── AGENTS.md
│   │   ├── contract.ts
│   │   ├── src/
│   │   └── test/
│   └── notifications/             # unité de contexte 3
│       ├── AGENTS.md
│       ├── contract.ts
│       ├── src/
│       └── test/
└── docs/                          # documentation humaine — exclue de la lecture agent (SPEC §6)
    └── index.md                   # entrée humaine, « quoi / quand lire »
```

## Lire l'arborescence

- **`AGENTS.md` racine** : seul fichier toujours chargé. Il route vers les modules et porte la note `.agentignore` (SPEC 3.2, 6.2).
- **`.agentignore`** : liste les chemins exclus de la lecture agent par défaut (SPEC 6.1). Ne jamais y mettre tests ni contrats (SPEC 6.3).
- **`.agent-log/`** : file de journalisation, lue par l'Intégrateur-doc seul (SPEC 7.1).
- **`packages/*/AGENTS.md`** : chargés seulement quand le scope de la tâche couvre le module (SPEC 5.5) ; le module y déclare ses données possédées et ses invariants (SPEC 5.2).
- **`contract.ts`** : seule surface inter-module, vérifiée par le compilateur et les tests d'architecture. Un agent qui travaille sur `billing` lit le contrat d'`auth`, jamais son `src/` (SPEC 5.2, 5.3).
- **`shared-contracts/`** : types et ports partagés, sans comportement.
- **`harness/`** : là où les axes Voir et Agir sont appliqués (SPEC 5.6).
- **`docs/`** : documentation humaine, versionnée dans le dépôt mais exclue de la lecture des workers ; c'est l'Intégrateur-doc qui la lit et la met à jour (SPEC 6.1, 7.1).

## Règle de dépendance

Les dépendances pointent uniquement vers `shared-contracts/` ou vers un `contract.ts`.

- `billing` peut appeler le contrat d'`auth` ; il ne peut pas importer `auth/src/`.
- Le graphe de dépendances est acyclique : un test d'architecture le vérifie (SPEC 5.3).
- Une tâche qui touche deux modules se découpe aux contrats : on change le contrat d'abord, puis les implémentations en parallèle, chacune dans son scope (SPEC 5.7).

## Adapter la profondeur

- Petit dépôt (moins de 10 fichiers) : un seul module, pas de `packages/`. La compartmentalisation reste vraie via les règles à périmètre.
- Dépôt moyen : 3 à 7 modules, un `contract.ts` chacun.
- Gros dépôt : modules + sous-contrats versionnés ; les contrats deviennent une API stable, référencée mais jamais recopiée.
