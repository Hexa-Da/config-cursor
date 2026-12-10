# Référence — init-project

Templates des fichiers à générer. Copier tels quels sauf les placeholders `[…]`.

---

## Copie bootstrap.mdc

Fichier cible : `.cursor/rules/bootstrap.mdc`

```
---
description: Contexte projet et catalogue d'annexes ;
alwaysApply: true
---

@memoire/PROJET.md
— Objectif : savoir projet minimal (domaine, stack, concepts métier) pour situer la mission. Pas de méthode agent.

@memoire/ANNEXE.md
— Objectif : décider quelles annexes `memoire/` lire pour chaque mission (triggers). Ne pas ouvrir le reste « au cas où ».
```

---

## Copie context-mode.mdc

Fichier cible : `.cursor/rules/context-mode.mdc`

```
---
description: context-mode routing — sandbox large output; MCP tool docs own the how-to
alwaysApply: true
---

# context-mode

Routing only. Tool parameters/examples live on the MCP `ctx_*` tools.

Goal: keep context light. When output would exceed ~20 lines (logs, builds, big JSON/CSV, long files, web pages), use `ctx_execute` / `ctx_index` + `ctx_search` and report only the answer. Otherwise Shell, Read, and WebFetch are fine.

- Work that counts/filters/searches data over ~20 lines: `ctx_execute` — print **only** the answer. Do not dump raw output into context.
- Analyze a large file: `ctx_execute` with `file` (or Read with offset/limit). Read is for edit prep, not bulk analysis.
- Fetch a page/URL: prefer `ctx_index(url)` then `ctx_search` when the body is large; WebFetch / short curl OK when the result stays small.
- Shell: short fixed output is fine. Longer output → `ctx_execute` or `ctx_batch`.
- Never create or modify project files via `ctx_execute` or Shell — native file tools only (diff and garde-fou only see native writes).

## Resume

Before asking what we were doing: `ctx_search` first (use MCP params; timeline/decision when relevant). No hit → `memoire/` via bootstrap/ANNEXE. Else fresh session.

## User-invoked only

`ctx_stats` / `ctx_doctor` / `ctx_upgrade` / `ctx_purge` — only when the user asks. Purge is irreversible.

Heavy reusable dumps: write to files; return path + one line.
```

---

## Copie ponytail.mdc

Fichier cible : `.cursor/rules/ponytail.mdc`

```
---
description: Ponytail ultra — smallest complete change, push back on unjustified scope
alwaysApply: true
---

# Ponytail ultra

Least new code that fully solves the task. Before building, push back on any part of the request the need does not justify.

## Before you write

Map every place the change must reach (callers, tests, fixtures, config, exports) and user-facing breakage risk. That is scope. Extra features are not.

## Ladder

First option that fully works:

1. Skip unasked features/options/flexibility — name them in one line. Vague "build X" → smallest core version.
2. Reuse an existing helper/pattern the surrounding code already uses.
3. Stdlib or platform feature (house component beats native widget if the project has one).
4. Installed dependency — never add one for a few lines.
5. One clear line if enough.
6. Else the minimum code that works.

Finish every part the task needs (including callers/tests/fixtures you break). No abstraction, wrapper, option, config, or "for later" code. Keep platform-native shapes. Deletion beats addition. Shortest **readable** working diff. Bug fix: grep callers, fix the root cause, not the symptom; widening a shared helper or API → ask first (see AGENTS). Preserve error handling when moving code. Prefer the equal-size option that handles edge cases. Non-trivial new logic (branch, loop, parser, money, security, new script/app): one small test or assert self-check. Known limit: `shortcut: <limit>, <when to upgrade>`.

Never cut: trust-boundary validation, data-loss error handling, security, accessibility, hardware calibration, anything the user asked for.
```
---

## Template PROJET.md

Fichier cible : `memoire/PROJET.md`

```markdown
# [NOM_PROJET] — Contexte projet pour agent IA

## But du projet

<!-- Décrire en quelques phrases : quoi, pour qui, quel problème résolu. -->

## Stack technique

| Couche          | Technologie |
| --------------- | ----------- |
| Backend         |             |
| Base de données |             |
| Frontend        |             |
| Tests           |             |
| Build           |             |

## Concepts métier essentiels

<!-- Lister les 3-5 concepts clés du domaine que l'agent doit connaître pour travailler efficacement. -->
```

---

## Template ANNEXE.md

Fichier cible : `memoire/ANNEXE.md`

```markdown
# [NOM_PROJET] — Catalogue des annexes

- **[`CONVENTIONS.md`](CONVENTIONS.md)** — Lire pour une implémentation non triviale transverse ou si
  aucune annexe spécialisée ne couvre la convention. Ignorer pour question, audit ou correction triviale.
- **[`ARCHITECTURE.md`](ARCHITECTURE.md)** — Lire pour interaction multi-modules, nouvelle frontière ou
  nouveau pattern. Ignorer si cible et pattern sont déjà identifiés.
- ...

<!-- Entrée par annexe spécialisée : triggers / exclusions / dépendances. Cycle de vie → skill memoire. -->
```

---

## Template CONVENTIONS.md

Fichier cible : `memoire/CONVENTIONS.md`

```markdown
# [NOM_PROJET] — Conventions du projet

<!-- Ajouter ici les conventions au fil des sessions : style de code, nommage, patterns de test, checklists, pièges connus. -->
```

---

## Template ARCHITECTURE.md

Fichier cible : `memoire/ARCHITECTURE.md`

```markdown
# [NOM_PROJET] — Architecture détaillée

<!-- Ajouter ici la cartographie des packages, les patterns structurants, les flux de données. -->
```

