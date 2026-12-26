# felis-catus

A modular Minecraft mod (NeoForge 1.21.1) that adds real cat breeds as creatures to find and
tame, with a website that builds a jar holding only what was picked. Training and talents
come later.

- The spec is `docs/BRIEF.md`; decisions are in `docs/DECISIONS.md`.
- Read the `minecraft-mod` skill before designing or building any part of the mod.
- `docs/refs/research-list.md` is the first task's list and holds the rules for sources.

## Not doing

- Mixed-breed kittens that combine both parents' traits.
- A separately sculpted model for every breed.
- Publishing on CurseForge or Modrinth.

## Constraints

- Development costs $0 (workspace rule).
- Follows the `minecraft-mod` skill in claude-toolkit.
- Anthropic policy verdict (2026-12-26): **allowed, with limits**. The idea is free to use;
  other people's code and art are not. Original code, models, textures and sounds only.
- Better Dogs is all rights reserved. Doggy Talents Next is only partly LGPL: its own
  talents, skin system, models and textures are copyrighted. Copy nothing from either.
- No sounds taken from YouTube videos: they are other people's recordings, and copying them
  without permission is outside Anthropic's Usage Policy (third-party IP). Use recordings that
  are freely licensed, made by the owner, or used with the creator's permission, and record
  each one's source and licence.
