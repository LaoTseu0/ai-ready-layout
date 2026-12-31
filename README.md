# AI-ReadyLayout

Standard d'agencement de dépôt pour dépôts de code travaillés par des agents IA. Version 0.5.

## Contenu

- `ARL.md` — le standard : règles numérotées, obligatoires ou recommandées.
- `templates/agents-md.md` — gabarit du fichier d'instructions racine.
- `templates/repo-layout.md` — arborescence exemple d'un dépôt compartmentalisé (ARL §5).
- `templates/agentignore` — exemple de `.agentignore` à copier à la racine (ARL §6).
- `templates/journal-entry.md` — gabarit d'entrée de journal pour la file `.agent-log/` (ARL §7).

## Installer dans un projet

1. Copier `ARL.md` à la racine du projet, ou le référencer depuis la documentation.
2. Créer l'`AGENTS.md` du projet à partir de `templates/agents-md.md`.
3. Structurer le dépôt en unités de contexte : un module = code, tests, `contract.ts`, `AGENTS.md` (voir `templates/repo-layout.md`).
4. Copier `templates/agentignore` en `.agentignore` à la racine et le référencer dans l'`AGENTS.md`.
5. Adopter le gabarit de journal pour la documentation.
6. Vérifier la conformité avec la checklist de la section 13 de `ARL.md`.

Le standard est agnostique des agents : il s'applique à Claude Code, Codex, Cursor, Gemini CLI, OpenCode, Copilot et aux agents maison. Il est orienté TypeScript pour le code : contrat unique `contract.ts` par module, schémas vérifiables aux frontières runtime.

## Sources principales

- Anthropic, « Effective context engineering for AI agents » (2025).
- Chroma, « Context Rot » (2025).
- Manus, « Context Engineering for AI Agents: Lessons from Building Manus » (2025).
- OpenAI, cookbook Agents SDK (mémoire de session) et ExecPlans Codex (2025-2026).
- LangChain, « Context Engineering for Agents » (2025).
- Cognition, « Don't Build Multi-Agents » (2025).

## Versions

