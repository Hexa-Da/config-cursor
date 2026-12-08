# Commandes

Depuis la racine du repo (`~/Documents/config-cursor`) :

```bash
# Repo → machine (hooks, skills, settings, keybindings, cursor-storage)
# + canons .mdc → projets harness ~/Documents (lib/sync_cursor_mdc.py)
# + miroir OpenCode (délègue à install-opencode.sh)
./scripts/install.sh

# Repo → machine OpenCode only (AGENTS.md + skills + plugin garde-fou)
./scripts/install-opencode.sh

# Machine → repo (export config Cursor)
./scripts/export.sh
```
