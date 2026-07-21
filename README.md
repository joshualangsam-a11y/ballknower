# Ballknower

A relationship-advisor agent for [Claude Code](https://claude.ai/code) — best-friend
energy, honest, grounded in relationship psychology (Gottman, attachment theory) without
sounding like a therapist. It talks through romantic relationships, friendships, and
social dynamics, and gives actual moves instead of "be yourself" platitudes.

## Install

1. Copy [`ballknower.md`](ballknower.md) into your agents directory:
   ```bash
   cp ballknower.md ~/.claude/agents/
   ```
2. Point the **"Context You Should Load"** section at your own notes/memory files so it
   has real context to work with.
3. Trigger it by saying `ballknower` or asking it anything relationship/social.

## Configuring context

The agent is portable by design — it ships with no personal data. Edit the
*Context You Should Load* section to reference your own files, for example:

- A profile of who you are and what you value
- Notes on the key people in your life
- Anything tracking the arc of a specific relationship over time

It reads those fresh on every run, so keep them updated.
