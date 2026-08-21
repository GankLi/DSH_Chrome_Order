# Agent Note: Locally-maintained bridge plugin (no npm publishing)

Status: implemented

English | [中文](2026-08-20-local-only-bridge-plugin.zh.md)

## Problem

`@yuxianglin/dsh-bridge-browser` is a personal, locally developed and maintained
plugin. Agents or tooling must not attempt to publish it to npm, bump it via a
registry update, or treat it as a versioned external dependency.

## Decision

- The bridge package stays **unpublished**: `private: true`, never `npm publish`.
- The `web` profile installs it as a **local `link:` dependency** pointing at
  `~/workspace/AI/Harness/work/dsh-browser/packages/browser/bridge-browser`
  (source of truth: the local workspace checkout).
- The upgrade/reload path is entirely local: edit source → `pnpm build`
  (tsc + tsdown) → restart `dsh web` if the running server must reload it.
- Recompiling produces the current `lib/` (e.g. `lib/index.js`); npm registry
  state is irrelevant and must not be consulted for this package's freshness.
- Publishing later is possible only after an explicit decision: drop `private`,
  `npm adduser` against the official registry (the local `.npmrc` points at
  npmmirror and carries no credentials), and confirm the `files`/`exports` set.

## Alternatives considered

**Publish to npm and consume it as a normal dependency.** Rejected: the author
maintains this plugin locally and does not want the overhead of registry
releases, version management, or external consumers.

## Verification

- `npm view @yuxianglin/dsh-bridge-browser` → registry returns "Not found".
- `package.json` → `"private": true`, `"version": "0.0.2"`.
- `~/.dsh/profiles/web/package.json` → installed via
  `link:/Users/gank/workspace/AI/Harness/work/dsh-browser/packages/browser/bridge-browser`.
