---
name: check-context
description: >-
  Audits session-context compliance for the current mission: bootstrap,
  ANNEXE-triggered memoire docs, and other required sources (code, tickets,
  skills). Reports gaps and extras without remediating. Use when the user
  asks check-context, /check-context, docs chargés, or whether the right
  context is loaded. Not limited to memoire/. Does not audit long-term
  freshness of memoire/ on disk (see skill memoire).
disable-model-invocation: true
---

# check-context — audit conformité session

Vérifie que le **contexte requis pour la mission courante** a été chargé :
docs `memoire/` **et** sources hors `memoire/` (code, ticket, skill…).
**Pas** d’introspection du context window : conformité (requis vs lus),
pas contenu résiduel du prompt.

Lecture seule. **Ne comble pas les GAP** (ne pas ouvrir les docs / fichiers
manquants pour « corriger » la session). Aucune écriture sous `memoire/`
ni rapport de session. Distinct de `alignement` (repo ↔ machine) et de
`memoire` (fraîcheur / prune / annexes long terme sur le disque).

## Checklist

```
- [ ] 1. Prérequis harness
- [ ] 2. Toujours-on (PROJET / ANNEXE)
- [ ] 3. Mission courante
- [ ] 4. Attendus (memoire + hors memoire)
- [ ] 5. Écarts OK | GAP | EXTRA
- [ ] 6. Rapport
```

## Étapes

1. **Prérequis harness** — confirmer `memoire/`.
   Détecter le câblage bootstrap :
   - Cursor : `.cursor/rules/bootstrap.mdc`
   - OpenCode : `opencode.jsonc` → `instructions`
   Si harness / fichiers absents → **bloqué** ; proposer `init-project` /
   `init-project-opencode` selon le canal. Stop.

2. **Toujours-on** — `memoire/PROJET.md`, `memoire/ANNEXE.md`.
   S’ils n’existent pas → **bloqué**. S’ils n’ont pas encore été lus dans la
   session → **GAP** (ne pas relire pour combler). Méthode agent = User Rules
   (`AGENTS.md` / overlay), pas un fichier projet always-on.

3. **Mission** — déduire depuis le fil de discussion (et
   `memoire/session/` seulement si reprise explicite). Si ambiguë → **une**
   question, pas de guess.

4. **Attendus** — ensemble cumulatif, **pas seulement `memoire/`** :
   - **Annexes** : appliquer `ANNEXE.md` (triggers + exclusions). Ne pas
     inventer d’annexes hors catalogue. `memoire/session/` seulement si une
     annexe déclenchée y renvoie ou reprise explicite. Si `ANNEXE.md` est
     GAP → ne pas l’ouvrir ; annexes = indéterminées.
   - **Hors memoire** : tout fichier / skill **nécessaire** à la mission
     d’après le fil (ex. ticket XML `@`-mentionné, modules code du bug,
     skill explicitement invoqué par l’utilisateur). Déduire depuis la
     demande + indices ANNEXE (chemins `frontend/…`, `backend/…`) — pas
     un inventaire disque.
   - **Skills** : un skill n’est **attendu** que s’il a été nommé /
     invoqué par l’utilisateur (`/jira`, skill attaché) **ou** si sa
     `description` matche clairement la demande. Sinon lecture = EXTRA.

5. **Écarts** — pour chaque attendu : `OK` (déjà lu / suivi dans cette
   session) ou `GAP` (non lu — **ne pas ouvrir**).
   `EXTRA` = ouvert dans *cette* session **sans** être attendu :
   annexe hors trigger, skill hors description / hors demande, fichier
   code ou ticket hors périmètre mission. Grep / find sans Read ≠ lu.

6. **Rapport** — format ci-dessous. Une ligne de disclaimer suffit.

## Format de rapport

```text
check-context — <mission en 1 ligne>
Toujours-on : PROJET / ANNEXE  → OK|GAP
Attendues   : <path ou skill> → OK|GAP ; … | indéterminées (ANNEXE GAP)
Extra       : <path ou skill> ; … | —
Verdict     : conforme | écarts | bloqué (<raison>)
Conformité requis vs lus (memoire + hors memoire) — pas le context window ; pas la fraîcheur memoire/.
```

## Verdicts

| Verdict | Sens |
| --- | --- |
| **conforme** | Toujours-on + attendues OK, aucun GAP ni EXTRA bloquant |
| **écarts** | Au moins un GAP ou EXTRA (non comblé) |
| **bloqué** | Harness / fichiers manquants, ou mission trop ambiguë |
