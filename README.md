# Awesome AI Games

A public discovery catalog of existing AI-assisted browser games, maintained by [Pewnio](https://pewnio.com).

**[Play games on Pewnio](https://pewnio.com)** · **[Browse the game dataset](games.json)** · **[Submit a game](https://github.com/Haizhilingyu/awesome-ai-games/issues/new)**

## Game collection

`games.json` is the single catalog for collecting and discovering publicly released AI games. Publishers, editors and other developers can select games from it. Inclusion is a discovery record, not an endorsement or an approval for the game to appear on Pewnio.

The initial import contains 679 distinct direct game URLs from public source directories and creator posts (including 133 ChatGPT Sites game URLs). This snapshot is not a comprehensive list of all AI games.

- `catalog_status: discovered` means a game was found in a public source, and may still need verification.
- `playtest: not_tested` means Pewnio has not independently played it.
- `embed_permission: unknown` means the creator's permission has not been verified. Do not embed it on that basis.
- HTTP checks, independent playtests and embedding permissions are separate fields. Unknown metadata stays null or unknown, rather than guessed.
- The original source URL, creator attribution where available, AI model/source evidence and genre/tags are recorded for downstream selection.

## Sources

- [Awesome GPT-6.3 Astra Games](https://github.com/momozi1996/awesome-gpt-6.3-astra-games) — community discovery list.
- [Frontier Games](https://github.com/theolundqvist/frontier-games) — public browser-game listings and creator evidence.
- Creator announcements, public ChatGPT Sites game links, and other public AI game directories.

This catalog records factual metadata and links. It does not clone the source directories' descriptions, game code, artwork or screenshots. All original games and assets belong to their respective rights holders.

## How games are collected

- An existing game that has a publicly listed browser play URL and evidence of AI-assisted creation.
- Prefer direct original play URLs with creator attribution. Deduplicate aliases and tracking links when possible.
- Exclude unrelated resources, source-code-only entries, download-only products and obvious non-game demonstrations.
- Independent gameplay and commercial embedding rights are checked separately before listing a game on Pewnio.

## Submit a game

[Open an issue](https://github.com/Haizhilingyu/awesome-ai-games/issues/new) or submit a pull request adding an entry to `games.json`. Include the game title, public play URL, creator, genre, original short description if available, evidence of AI-assisted creation, source link and any applicable embedding permission. Do not submit private, unpublished, or unauthorized material.

## Catalog format

Each entry has a stable unique `id`, `title`, `play_url`, `creator`, `genre`, optional `description`, `ai_evidence_url`, `source_url`, `catalog_status`, `playtest`, `verified_at`, and `embed_permission` (`permitted`, `prohibited`, or `unknown`). Preserve these fields when contributing. The selected games for publication should be reviewed by the destination site first.

## Attribution

Games belong to their creators. This repository links to games; it does not claim ownership, grant distribution rights, or host their files.
