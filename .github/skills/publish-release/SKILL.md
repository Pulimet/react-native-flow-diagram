---
name: publish-release
description: Publish a new version of react-native-flow-diagram (bump, docs, install, tag, GitHub release, corporate and public npm). Use when the user asks to publish, deploy or release a version.
---

# Publish a release

First ask which version (X.Y.Z). Run `git status` first.

1. Bump `version` only in `modules/react-native-flow-diagram/package.json` (root `package.json` stays 0.0.1).
2. Update MD files: in `CHANGELOG.md` rename `Unreleased` to `X.Y.Z (YYYY-MM-DD)` (add a fresh empty `Unreleased` if needed); update version mentions in root `README.md` title, `modules/react-native-flow-diagram/py/README.md` title and `docs/v2/MIGRATION.md` install line. Leave historical version mentions (e.g. "2.0.0" API sections) alone.
3. Copy root `README.md` to `modules/react-native-flow-diagram/README.md` and `diff` to validate.
4. Install (use the proxy exports, see user rules; pods need the proxy):
   `cd modules/react-native-flow-diagram && npm install && cd .. && cd .. && npm install && cd ios && pod update && cd ..`
5. Run `npm run lint`, `npx tsc --noEmit`, `npm test` and fix failures before pushing.
6. Review `git status` (expect lockfiles and `ios/Podfile.lock` changes), commit "Release X.Y.Z", push, merge to `main`, then tag `vX.Y.Z` and push the tag. Remote is the personal `github-personal` host, so plain git works.
7. GitHub release: `gh release create vX.Y.Z --target main --title vX.Y.Z -F <notes>` using the new CHANGELOG section as notes. Needs write access to `Pulimet/react-native-flow-diagram`; if the active `gh` account only has READ access, stop and ask the user to create the release as Pulimet. Publishing the release triggers `.github/workflows/publish.yml` (public npm, needs `NPM_TOKEN` secret). Verify the Actions run succeeds.
8. Corporate registry: `cd modules/react-native-flow-diagram && npm publish` (registry comes from `~/.npmrc`; add proxy exports).
9. Cleanup on request: delete release branches on the remote so only `main` remains.
