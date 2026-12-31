<!--
AI-ReadyContext 0.3 — arborescence exemple d'un dépôt compartmentalisé.
Illustre les sections 6, 7 et 8 de SPEC.md. Ce n'est pas un gabarit à remplir :
on adapte la profondeur au projet (un petit dépôt peut tenir en trois modules).
-->

# Arborescence exemple : dépôt compartmentalisé

Chaque module est une unité de contexte (SPEC 6.1). La racine route, les contrats délimitent, `.agentignore` borne la lecture, les tests exécutent les frontières.

```
repo/
├── AGENTS.md                      # racine : but, règles critiques, routage + note .agentignore
├── .agentignore                   # chemins exclus de la lecture agent (SPEC §7)
├── .agent-log/                    # file d'activité des agents — lue par l'Intégrateur-doc seul (SPEC §8)
├── harness/                       # configuration du harnais : permissions et allowlists par scope
│   ├── scopes.yaml                # scope -> chemins, outils autorisés, tests scopés
│   └── permissions.json           # axes Voir et Agir (SPEC §6)
├── packages/
│   ├── shared-contracts/          # interfaces uniquement, zéro comportement
│   │   ├── AGENTS.md
│   │   └── src/                   # types, événements, ports — aucune logique
│   ├── auth/                      # unité de contexte 1
│   │   ├── AGENTS.md              # règles propres à auth (<= 80 lignes)
│   │   ├── CONTRACT.md            # surface publique : API, événements, données possédées
│   │   ├── src/
│   │   └── test/                  # tests scopés : npm test --workspace auth
│   ├── billing/                   # unité de contexte 2
│   │   ├── AGENTS.md
│   │   ├── CONTRACT.md
│   │   ├── src/
│   │   └── test/
│   └── notifications/             # unité de contexte 3
│       ├── AGENTS.md
│       ├── CONTRACT.md
│       ├── src/
│       └── test/
└── docs/                          # documentation humaine — exclue de la lecture agent (SPEC §7)
    └── index.md                   # entrée humaine, « quoi / quand lire »
```

## Lire l'arborescence

- **`AGENTS.md` racine** : seul fichier toujours chargé. Il route vers les modules et porte la note `.agentignore` (SPEC 4.3, 7.3).
- **`.agentignore`** : liste les chemins exclus de la lecture agent par défaut (SPEC 7.2). Ne jamais y mettre tests ni contrats (SPEC 7.4).
- **`.agent-log/`** : file de journalisation, lue par l'Intégrateur-doc seul (SPEC 8.2).
- **`packages/*/AGENTS.md`** : chargés seulement quand le scope de la tâche couvre le module (SPEC 6.4).
- **`CONTRACT.md`** : seule surface inter-module. Un agent qui travaille sur `billing` lit le contrat d'`auth`, jamais son `src/` (SPEC 6.2).
- **`shared-contracts/`** : types et ports partagés, sans comportement — le lire ne fuite aucune implémentation.
- **`harness/`** : là où les axes Voir et Agir sont appliqués (SPEC 6.5, 6.6).
- **`docs/`** : documentation humaine, versionnée dans le dépôt mais exclue de la lecture des workers ; c'est l'Intégrateur-doc qui la lit et la met à jour (SPEC 7.1, 8.3).

## Règle de dépendance

Les dépendances pointent uniquement vers `shared-contracts/` ou vers un contrat.

- `billing` peut appeler le contrat d'`auth` ; il ne peut pas importer `auth/src/`.
- Le graphe de dépendances est acyclique : un test d'architecture le vérifie (SPEC 6.3).
- Une tâche qui touche deux modules se découpe aux contrats : on change le contrat d'abord, puis les implémentations en parallèle, chacune dans son scope (SPEC 6.7).

## Adapter la profondeur

- Petit dépôt (moins de 10 fichiers) : un seul module, pas de `packages/`. La compartmentalisation reste vraie via les règles à périmètre.
- Dépôt moyen : 3 à 7 modules, un `CONTRACT.md` chacun.
- Gros dépôt : modules + sous-contrats versionnés ; les contrats deviennent une API stable, référencée mais jamais recopiée.