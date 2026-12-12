# Podcasting 2.0 Open Source / Public Software Updates: Data

This repository holds the weekly report data behind the Podcasting 2.0 Open Source / Public Software Updates page on OnlyBoosts. Each report summarizes one week of public activity for a set of Podcasting 2.0 apps, built from their public repositories and, for closed-source apps, their public changelogs.

## Layout

- `index.json` lists every report, newest first, with its period and update counts.
- `reports/<id>.json` is one week's report. The id is the Monday after the week it covers; a week runs Monday 00:00 to Sunday 23:59:59 UTC. For example, `2026-12-14` covers December 7 to December 13, 2026.

A correction overwrites the report under the same id. The format is schema 1, documented in the OnlyBoosts repository at `docs/pc20-dev.md`.

## Sources

Every update links to the commits, releases or changelog entries behind it. Commit messages are summarized, not copied.
