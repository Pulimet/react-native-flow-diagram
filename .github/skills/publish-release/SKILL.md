---
name: publish-release
description: Publish a new version of react-native-flow-diagram (bump, docs, install, tag, GitHub release, corporate and public npm). Use when the user asks to publish, deploy or release a version.
---

# Publish a release

If the user did not specify a version, ask which version (X.Y.Z). Run `git status` first.

1. Bump `version` only in `modules/react-native-flow-diagram/package.json` (root `package.json` stays 0.0.1).
2. Update MD files: in `CHANGELOG.md` rename `Unreleased` to `X.Y.Z (YYYY-MM-DD)` (add a fresh empty `Unreleased` if needed); update version mentions in root `README.md` title, `modules/react-native-flow-diagram/py/README.md` title and `docs/v2/MIGRATION.md` install line. Leave historical version mentions (e.g. "2.0.0" API sections) alone.
3. Copy root `README.md` to `modules/react-native-flow-diagram/README.md` and `diff` to validate.
4. Install (use the proxy exports, see user rules; pods need the proxy):
   `cd modules/react-native-flow-diagram && npm install && cd .. && cd .. && npm install && cd ios && pod update && cd ..`
5. Run `npm run lint`, `npx tsc --noEmit`, `npm test` and fix failures before pushing.
6. Review `git status` (expect lockfiles and `ios/Podfile.lock` changes), commit "Release X.Y.Z", push/merge to `main`, then tag `vX.Y.Z` and push the tag. Use `git@github-personal:Pulimet/react-native-flow-diagram.git` for these Git operations, for example `git push git@github-personal:Pulimet/react-native-flow-diagram.git HEAD:main`; do not force-push. If remote `main` moved, stop and reconcile before pushing.
7. Check `gh repo view Pulimet/react-native-flow-diagram --json viewerPermission` before creating the GitHub Release. Git SSH access and the active `gh` account can have different permissions: a READ-only `gh` account may still be able to push through `github-personal`, but cannot create the release. In that case, finish the Git push and tag only if authorized and successful, then stop before `gh release create` and ask the user to create the release as Pulimet. Resume after it is published. Otherwise run `gh release create vX.Y.Z --target main --title vX.Y.Z -F <notes>` using the new CHANGELOG section as notes. Publishing the release triggers `.github/workflows/publish.yml` (public npm, needs `NPM_TOKEN` secret). Verify the Actions run succeeds.
8. Corporate registry: `cd modules/react-native-flow-diagram && npm publish` (registry comes from `~/.npmrc`; add proxy exports).
9. Cleanup on request: delete release branches on the remote so only `main` remains.
