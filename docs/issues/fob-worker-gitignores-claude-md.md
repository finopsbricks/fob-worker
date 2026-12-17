# Issue: fob-worker gitignores CLAUDE.md, so the file agents follow is in no one's history

## Status: OPEN
## Priority: P4: no user is affected; a change to the file cannot be reviewed or undone
## Project: cli
## App: fob-worker
## Role: sor-engineer

## Summary

`.gitignore` lists `CLAUDE.md`. The file exists on disk and every session reads it, but git
does not track it; it reaches the other machine only through a file sync.

## What We Hit

Found in the thin CLAUDE.md rollout, 2026-12-16 (standards-engineer, engineering-standards decision `0003`).

- `.gitignore`: `CLAUDE.md`. The thin CLAUDE.md written in the rollout is not committed;
  neither was the old one.
- Every other repo in the rollout commits its CLAUDE.md (engineering-standards decision `0003`).

## Why It Matters

A thin CLAUDE.md only points, so it holds nothing to hide. Untracked, its next change has no
review and no history.

## Workaround

None needed today.

## Proposal

sor-engineer: decide whether the line in `.gitignore` was meant to keep a fat, internal
CLAUDE.md out of a public repo; if so, it can go now and CLAUDE.md can be committed. The owner rules.
