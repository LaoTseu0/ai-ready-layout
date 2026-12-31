# AI-ReadyContext

Standard d’ingénierie de contexte pour dépôts de code travaillés par des agents IA. Version 0.3.

## Contenu

- `SPEC.md` — le standard : règles numérotées, obligatoires ou recommandées.
- `templates/agents-md.md` — gabarit du fichier d’instructions racine.
- `templates/repo-layout.md` — arborescence exemple d’un dépôt compartmentalisé (SPEC §6).
- `templates/agentignore` — exemple de `.agentignore` à copier à la racine (SPEC §7).
- `templates/journal-entry.md` — gabarit d’entrée de journal pour la file `.agent-log/` (SPEC §8).
- `templates/execution-plan.md` — gabarit de plan d’exécution auto-suffisant (tâches longues).
- `templates/session-handoff.md` — gabarit de relais de session (compaction, changement d’agent).

## Installer dans un projet

1. Copier `SPEC.md` à la racine du projet, ou le référencer depuis la documentation.
2. Créer l’`AGENTS.md` du projet à partir de `templates/agents-md.md`.
3. Structurer le dépôt en unités de contexte (voir `templates/repo-layout.md`).
4. Copier `templates/agentignore` en `.agentignore` à la racine et le référencer dans l’`AGENTS.md`.
5. Adopter les gabarits de plan, de relais et de journal pour les tâches longues et la documentation.
6. Vérifier la conformité avec la checklist de la section 15 de `SPEC.md`.

Le standard est volontairement agnostique des outils : il s’applique à Claude Code, Codex, Cursor, Gemini CLI, OpenCode, Copilot et aux agents maison.

## Sources principales

- Anthropic, « Effective context engineering for AI agents » (2025).
- Chroma, « Context Rot » (2025).
- Manus, « Context Engineering for AI Agents: Lessons from Building Manus » (2025).
- OpenAI, cookbook Agents SDK (mémoire de session) et ExecPlans Codex (2025-2026).
- LangChain, « Context Engineering for Agents » (2025).
- Cognition, « Don’t Build Multi-Agents » (2025).

## Versions

- **0.3** (décembre 2026) : documentation hors contexte agent (§7, `.agentignore`), journal et Intégrateur-doc (§8), affinage de 6.1, gabarits `agentignore` et `journal-entry`.
- **0.2** (décembre 2026) : ajout de la section Compartmentalisation (§6) et du gabarit d’arborescence `templates/repo-layout.md`.
- **0.1** (décembre 2026) : première version.