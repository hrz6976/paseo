# Handoff Note — 141128 · gpt · integrated-paseo

## Inherited context

The extension branch ended at `f597d23ea` on Paseo v0.11.4. The goal is a
sideloadable extension on the latest stable release, with local end-to-end proof.
There were no earlier handoff notes for this thread.

## Work done this session

- [x] Verified the GitHub release and npm latest version against the upstream v0.21.3 tag.
- [x] Integrated the fork's VS Code bridge, startup, layout, attachments, chat and native file navigation.
- [x] Built the server and VSIX, tested the changed paths and verified a fresh folder with a real daemon.
- [x] Excluded extension tags from the new upstream npm publication workflow.

## Current state

| File                                                                                     | Change                                                                                             |
| ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `package.json`, `package-lock.json`, `packages/vscode/package.json`                      | Registered the workspace on the updated dependency graph and set the VSIX version to 0.21.3.       |
| `packages/app/src/runtime/host-runtime.ts` and `packages/app/src/navigation/`            | Retained endpoint-pinned transport across host discovery and reconciliation.                       |
| `packages/app/src/screens/workspace/`, `packages/app/src/onboarding/onboarding-host.tsx` | Kept editor-owned controls hidden and recognized a new folder during the first directory snapshot. |
| `packages/vscode/src/webview/html-rewrite.ts` and `docs/vscode-extension.md`             | Supported WebAssembly and documented the extension-specific bundle.                                |
| `.github/workflows/npm-release.yml` and `scripts/ci-workflow.test.mjs`                   | Extended tag isolation to the sixth release workflow.                                              |

With Node 22.20.0 and npm 10.9.3, `npm ci`, `npm run build:server`,
`npm run build:vscode`, `npm run format`, `npm run lint` and `npm run typecheck`
passed. Focused app, webview and release workflow checks passed. The daemon,
client and protocol sources match the upstream tag.

## Open tasks for the next agent

1. Commit the installed-package test, CI invocation and reproduction instructions separately.
2. Verify the final VSIX in a clean profile and record the checksum and evidence.

## Key decisions

| Decision                                                                               | Reason                                                                                                                                                                  |
| -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Merge `78ce8ef31` using the previous release tree `dc5b02f7d` as the integration base. | The old release branch carried changes outside the fork. Comparing with its release tree isolates the extension work and keeps both histories.                          |
| Keep `hinnes.paseo-vscode` as the identifier.                                          | An existing installation can receive this sideloaded update under the same identity.                                                                                    |
| Disable split chunks only for VS Code and allow `wasm-unsafe-eval` in its webview.     | Lazy URLs bypass HTML rewriting, and a real installed webview blocked WebAssembly compilation. Inline scripts still require a nonce and JavaScript eval stays disabled. |

## Blockers

None. The main daemon on port 6767 was left running untouched.

## Suggested next step

Use the installed VSIX test with an isolated password-protected daemon on port 6788.
