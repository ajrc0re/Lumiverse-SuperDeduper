# Repository Instructions

## Project

Lumiverse SuperDeduper is a TypeScript Spindle extension with a browser frontend and Bun backend. Read `PLAN.md` before changing behavior and use the local `developer-docs/` documentation as the primary API reference when it is available.

## Development

- Use Bun for dependencies, tests, and builds.
- Keep shared request/response contracts in `src/types.ts`.
- Keep duplicate matching and ranking deterministic and dependency-free.
- Prefer straightforward DOM and TypeScript implementations over additional frameworks or abstractions.
- Preserve on-demand scanning; character-change events only mark results stale.

Run all of these before committing:

```bash
bun run typecheck
bun test
bun run build
git diff --check
```

## Versioning and bundles

- Bump `version` in `spindle.json` with every commit (patch for fixes and small changes, minor for features). Keep `package.json` and `EXTENSION_VERSION` in `src/backend.ts` in step. Lumiverse uses the manifest version to notice updates.
- Pushing a new `spindle.json` version to `main` publishes a `vX.Y.Z` GitHub release through `.github/workflows/release.yml`. It stops if the versions or the rebuilt `dist/backend.js` disagree. Update the release notes with every version bump, as described below.
- Lumiverse loads `dist/backend.js` and `dist/frontend.js` directly.
- Always run `bun run build` after source changes, including version bumps, and commit both generated bundles. Do not re-ignore `dist/`; stale installed bundles have previously caused updates to execute old code.

## Release notes

`.github/release-notes/` holds one file, named after the version in `spindle.json`: `vX.Y.Z.md`. The workflow publishes it as the release's description. If no file matches the version exactly, GitHub generates the notes instead.

With every version bump, in the same commit:

1. Rename the file to the new version, for example `git mv .github/release-notes/v1.1.1.md .github/release-notes/v1.2.0.md`.
2. Check whether the old version was released: look for its tag with `git ls-remote --tags origin`.
   - **Released:** replace the file's contents with notes for the new changes only.
   - **Not released:** keep the contents and add the new changes, so nothing unreleased is lost.
3. Update every version number and link in the file. The "Full changelog" link compares the last released tag with the new one: `https://github.com/ajrc0re/Lumiverse-SuperDeduper/compare/vOLD...vNEW`.

Write the notes for people who use SuperDeduper, not for developers:

- Start with one or two sentences on what matters most in the release.
- Then use only the sections that apply, in this order: `## New features`, `## Changes and fixes`, `## Upgrading`.
- Describe what people can now do or what they will notice, using the names shown in the app. Leave out code names, refactors, tests, and changes that only affect the repository.
- Under `## Upgrading`, list anything people must do, and any default or behavior that changed.
- If nothing changed for users, say so in one sentence.
- Leave out the version as a heading, because the workflow already sets the release title to "SuperDeduper vX.Y.Z".

## Spindle compatibility

- The extension may be installed operator-scoped and used by several clients. Forward the originating `userId` through every user-owned backend API call, modal, and targeted frontend response.
- Never broadcast character data or scan results between users.
- Keep frontend host-component integrations feature-detected and retain native-control fallbacks so older Lumiverse hosts can still register the drawer.
- LAN clients may run over insecure HTTP. Do not depend on secure-context-only browser APIs. Lumiverse rejects frontend bundles that call the secure-context crypto UUID API, so generate IDs with `createUuidV4Generator` in `src/uuid.ts` (`ctx.uuid.v4()` with a `crypto.getRandomValues()` fallback for older hosts).
- Scan responses must retain their `requestId` so stale or late responses cannot replace a newer scan.
- Keep scan cancellation scoped per user and suppress results after cancellation.

## Deletion safety

- Never delete a protected keeper.
- Require an explicit danger confirmation before individual, group, or global deletion.
- Re-fetch every character and compare its scanned `updated_at` before deletion. Bulk operations must also recheck after confirmation and skip missing or changed cards.
- Delete only character cards through `spindle.characters.delete()`.
- Do not separately delete lorebooks, images, scripts, chats, or extension metadata because those resources may be shared.

## UI behavior

- A blank filter means the scan covers the full character library; filtering only narrows displayed results after scanning.
- Keep optional enrichment failures labeled unavailable or partial rather than reporting false zero values.
- Preserve the recommended keeper explanation and allow the user to override the protected keeper per group.
- Keep long scans observable through measured progress and keep the red Stop search action available while scanning.
- New toolbar actions belong in the toolbar below the main title.

## Tests

- Add or update unit tests for matching, grouping, payload classification, keeper ordering, progress, cancellation, and deletion behavior when those areas change.
- Test operator-scoped message routing with a non-local `userId` when changing backend communication.
- Treat missing optional permissions, stale cards, partial failures, and insecure LAN-browser behavior as supported conditions rather than exceptional edge cases.
