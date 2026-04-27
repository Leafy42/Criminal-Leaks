# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository nature

This repository is a **data archive**, not a software project. There is no build system, no tests, no linter, no package manifest, and no application code. It is a curated collection of historical leaks (chat logs, credentials, BTC addresses, PGP keys, hidden-service keys, SQL dumps) sourced and parsed by the maintainer for public reference.

Because there is nothing to "build" or "run", typical software-engineering reflexes (adding code, scaffolding tooling, writing tests, linting) do not apply here. Treat tasks as content/data work: organizing files, fixing parsing artifacts, documenting datasets, or adding new leak directories.

## Layout

Each top-level directory is one self-contained leak. Datasets are independent — there is no cross-referencing schema between them. Per-leak `README.md` (or `readme.md`, or e.g. `Impotent.md` for ExposedForums_X_RansomedVC) gives the context, attribution, and date range for that specific dataset. The root `README.md` is the index and contains the "What's what?" rundown of each group.

Current leak directories and their data shapes (relevant when grepping or transforming):

- `BlackBasta/` — `blackbasta_chats.json` (~50 MB, Russian, Sept 2023 – Sept 2024, 196,045 messages). Note the JSON uses unquoted keys (`timestamp:`, `chat_id:`) — it is **not** strict JSON; expect a parser to fail unless you preprocess.
- `BlackMarketReloaded/` — `BTC_Addresses.txt` (one address per line) and `Emails.txt`.
- `COPP_NLCOPP/` — `COPP_Users.csv` (header: `Username,Rank,Registration time,Location`), `NLCOPP_DB_Parsed.csv`, `COPP_Emails_and_creds.txt`.
- `ExposedForums_X_RansomedVC/` — `Impotent.md` containing PGP public + private key blocks inline.
- `Lockbit/` — `paneldb_dump.sql` (phpMyAdmin MySQL dump, ~28 MB), `LB_BTC.txt`, `Timestamped_LB_Chats.txt` (lines prefixed with `[YYYY-MM-DD HH:MM:SS]`).
- `SiegedSec/` — Tor v3 hidden-service key material: `hostname`, `hs_ed25519_public_key`, `hs_ed25519_secret_key`. Treat as raw bytes; don't attempt to "fix" them.
- `URSNIF_Leaks/` — `Sample Leaks1.json`.
- `Yanluowang Leaks/` — `hello1.json` … `hello4.json` (room-keyed structure: `room_name`, `room_creator`, etc.) plus `Image Links.txt`. Note the directory name contains a space.
- `ZooVille/` — `Emails.txt`, `Usernames.txt`.

## Known data-quality caveats (from root README)

The maintainer flags these explicitly and does not want them "cleaned up" silently:

- **BlackMarketReloaded** and **ZooVille** were regex-parsed from forum dumps. Artifacts remain — e.g. uppercase `CONTACT{USER EMAIL}` fragments in BMR, repeated `2019` strings in ZooVille. The maintainer has stated they will not fix these further.
- The CSV/TXT outputs are the maintainer's work; the JSON files are imported as-is from their original sources and the maintainer is not interested in normalizing them. Don't refactor the JSON shapes unless explicitly asked.
- BlackBasta chats are entirely in Russian and intentionally untranslated.

## Adding a new leak

Per `README.md`, contributions are accepted via pull request and should include a link back to the source data. The conventional pattern (inferred from existing layout) is: a new top-level directory named after the group/site, the parsed data files alongside a `README.md` describing background and what's leaked.

## Working with the large files

Several files are large enough to be awkward for naive tooling:

- `BlackBasta/blackbasta_chats.json` ~50 MB
- `Lockbit/paneldb_dump.sql` ~28 MB
- `COPP_NLCOPP/COPP_Users.csv` ~16 MB

Stream them (`head`, `grep`, `awk`, `sed`, line-oriented Python) rather than loading whole-file into memory or pasting into context. Avoid `cat`-ing them in full.

## Git workflow

Default branch is `main`. The remote is `origin` pointing at `Leafy42/Criminal-Leaks`. Commit messages in history are short and descriptive of the data being added (e.g. `Lockbit's database`, `Lockbit Chats & BTC addresses added`); follow that style for additions.
