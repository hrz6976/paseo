# Handoff Note — 141135 · gpt · verified-vsix

## Inherited context

[The integration](141128-gpt-integrated-paseo.md) updated the extension to
Paseo v0.21.3 in `18a98e945`. [The startup fix](141133-gpt-fixed-startup.md)
in `7131b058f` addressed a cold connection timeout. This check covers the
rebuilt VSIX, including the startup fix.

## Work done this session

- [x] Added an installed-package mode to the existing Playwright test and enabled it in the VS Code CI job.
- [x] Installed the same VSIX into disposable profiles on two macOS arm64 VS Code builds.
- [x] Checked the real password prompt, sidebar and panel folder, editing shortcuts, file URI drop, chat submission, streaming diagram, fullscreen diagram and native file navigation to line 3.
- [x] Ran the development-host chat flow and the authenticated extension-host smoke test.
- [x] Verified the archive, manifest, bundled assets and SHA-256 checksum.

## Current state

| File                                                                                       | Change                                                                              |
| ------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------- |
| `packages/vscode/scripts/vscode-e2e.mjs`, `scripts/lib/cdp-harness.mjs` under that package | Install the VSIX, isolate profiles and check both webviews.                         |
| `packages/vscode/src/test/run-vscode-smoke.mjs`                                            | Support a local VS Code executable and use disposable extension and secret storage. |
| `packages/app/src/composer/index.tsx`                                                      | Identify the active Stop control independently of the UI language.                  |
| `.github/workflows/vscode.yml`, `docs/vscode-ci.md`, `docs/vscode-extension.md`            | Use the packaged artifact in CI and document the local commands.                    |

| Host            | Result                                                                |
| --------------- | --------------------------------------------------------------------- |
| VS Code 1.150.0 | Installed VSIX, development extension and authenticated smoke passed. |
| VS Code 1.124.2 | Installed VSIX passed on the version pinned by the chat harness.      |

Both installed runs used an isolated Paseo v0.21.3 daemon on port 6788 and
the deterministic mock agent provider. There were no relevant CSP errors.
Windows, Linux, remote extension hosts and paid model providers were outside
the local test run. The full repository suite was excluded per project guidance.

The deliverable is the ignored local file `artifacts/paseo-vscode-0.21.3.vsix`.
Its SHA-256 is `e288355b132ae6055358c716d6082b223b04cec2d3f3355802572733b9b37586`.
Installation instructions and screenshots are under `artifacts/`. The build
writes `packages/vscode/paseo.vsix`. A new build can have a different archive hash.

## Open tasks for the next agent

None for the local upgrade and sideload. No push or Marketplace publication was requested.

## Key decisions

| Decision                                                                             | Reason                                                                                                   |
| ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| Keep the real extension host, daemon and composer in the test and seed a mock agent. | Streaming output and the file target are deterministic and need no external credentials.                 |
| Close the sidebar before opening the command palette.                                | A delayed composer autofocus could intercept the workbench shortcut.                                     |
| Keep the existing extension identifier and ship a universal VSIX.                    | The file can be installed in another VS Code workspace host without the repository or Node dependencies. |

## Blockers

None.

## Suggested next step

For a future update, follow the [local verification commands](../../docs/vscode-extension.md#developer-notes)
and retain the checksum of the package actually tested.
