# CLAUDE INSTRUCTIONS

General coding and process rules live in `~/.claude/CLAUDE.md` (global, loaded in every project). This file holds only dotfiles-specific guidance.

- **CLAUDE.md** (this file) lives in the user's home directory and is part of the dotfiles bare repository.
- **README.md** contains general instructions for working with the dotfiles.
- **DEVELOPING.md** contains agent instructions for changing the dotfiles. Follow it when the change is to the dotfiles themselves; this file also loads in every project under the home directory, where it does not apply.
- **AGENTS.md** only imports this file, for tools that read `AGENTS.md` instead of `CLAUDE.md`.
