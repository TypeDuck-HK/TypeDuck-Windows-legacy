# Windows Next Audit

Status: Phase 0B draft, 2026-06-21. Audited on `dev` at `f3ffcfe` (`Force LF`).

This audit decides what to reuse from the existing TypeDuck-Windows codebase before any new YuneHost or WebView2 product code is written.

## Current Evidence

The current `dev` tree can be built, packaged, registered, and smoke-tested far enough to separate Yune generation readiness from the interactive frontend consumption path:

- Current Yune package copied into the existing Windows build slots: `include/rime*.h`, `include/rime_typeduck_profile_api.h`, `lib/rime.lib`, `output/rime.dll`.
- Explicit x64 MSBuild passed for `weasel.sln`, `RimeWithWeasel`, `WeaselIPCServer`, `WeaselServer`, `WeaselDeployer`, and `test/TestWeaselIPC`.
- Missing x86 Boost stage libraries were built locally, then the Win32 `WeaselTSF` and `WeaselIME` Traditional artifacts built successfully.
- `TypeDuckServer.exe` + `TestTypeDuckIPC.exe /console` reached Yune through IPC after first-run schema deployment. The smoke typed `ngohaig`, reported `status.schema_id=jyut6ping3`, and returned Cantonese candidate data. This proves the server can generate candidate data from Yune; it does not prove the native candidate UI consumes Yune candidate structs/comments correctly.
- The normal setup/deployer path registered the IME successfully after explicit approval.
- The real interactive Notepad TSF smoke did not pass. Notepad hung and Windows recorded `TypeDuckServer.exe` crashes in `ntdll.dll` (`0xc0000374`, heap corruption) and `DWrite.dll` (`0xc0000005`).
- The test registration was cleaned up after the failed smoke. One leftover `C:\Windows\System32\TypeDuck.dll.old.0` backup remains scheduled for deletion by Windows on reboot.

Evidence folder: `docs/evidence/p2-win01-phase0a-2026-06-21/`.

Phase 0C boundary evidence now adds a non-elevated candidate-contract finding:

- Active TypeDuck-Windows and packaged Yune headers agree on the upstream-shaped
  x64 `RimeCandidate` layout: `text`, `comment`, `reserved`, size `24`.
- The embedded TypeDuck fork oracle header is wider (`text`, `comment`,
  `quality`, `reserved`, size `32`), but that fork-shaped layout is not the
  active Yune-backed adapter boundary.
- For `ngohaig` on the Windows-facing `jyut6ping3` schema, Yune matches the
  TypeDuck v1.1.2 fork oracle for the first four candidate texts, but does not
  match candidate comment bytes. Yune emits display/simple comments such as
  `U+262F` or literal `\fngo5hai6`; the oracle emits rich dictionary payloads
  starting with actual `\f\r1,` bytes and row separators.
- Application Verifier/PageHeap crash-stack capture is still pending explicit
  approval for verifier state changes and test IME registration.

Phase 0C evidence folder:
`docs/evidence/p2-win01-phase0c-2026-06-21/`.

## Module Classification

| Area | Classification | Reason | Next action |
|---|---|---|---|
| `WeaselTSF` | reuse now | It owns TSF registration, key routing, focus/edit sinks, composition, language bar, and candidate-list integration. These are the highest-risk Windows-native lessons to preserve. | Keep it as the Phase 0A proof target, but first debug the Notepad hang/server crash path. |
| `WeaselIPC` | wrap temporarily | Existing TSF/client code already speaks this IPC protocol; current Yune-backed server smoke passed through it. | Keep for first dogfood. Later replace or version it only after YuneHost contract tests exist. |
| `WeaselIPCServer` | wrap temporarily | Existing named-pipe server works, but it hides startup failures and waits behind first-run deployment. The non-invasive smoke passed through it. | Keep initially; add readiness/logging if it remains in product code. |
| `WeaselServer` | wrap temporarily | It hosts the IPC server, tray menu, native candidate UI, and `RimeWithWeaselHandler`. Current x64 server can load Yune, but the interactive TSF smoke crashed in the native UI/server path. | Keep for Phase 0 debugging. Split engine hosting out into YuneHost only after the crash path is understood or isolated. |
| `RimeWithWeasel` | wrap temporarily | It is the current compatibility adapter from the Weasel frontend to a Rime-shaped engine. Phase 0C found the active `RimeCandidate` layout agrees with packaged Yune, but the Yune comment payload for `ngohaig` is not TypeDuck v1.1.2 rich-comment compatible. | Use as reference for session/status/context behavior; keep boundary tests before replacing it with a narrow YuneHost layer. |
| `WeaselUI` | reference now | It contains candidate-window rendering, positioning, dictionary panel, and TypeDuck layout lessons, but carries old rendering and layout debt. The `DWrite.dll` crash makes this a suspect area, and Phase 0C found fragile rich-comment parsing paths, but the input comment payload is not yet well-formed TypeDuck oracle data when Yune is the engine. | Mine positioning and feature behavior. Do not preserve the old UI architecture by default. |
| `WeaselDeployer` | wrap temporarily | It owns deploy/settings/about/dictionary UI and is needed by the current setup path. It needed a small Yune ABI compatibility fix for fork-only config list APIs. | Keep only for Phase 0. Move settings/dictionary/debug UI to the new settings surface if WebView2 proves acceptable. |
| `WeaselSetup` | wrap temporarily | It registered the current IME path successfully, but uninstall left state that required targeted cleanup and one pending reboot deletion. | Use for Phase 0 evidence only. Reassess installer technology after the repo/process decision. |
| `output/install.nsi` | reference now | It documents packaging and install lifecycle behavior, but generated output paths are fragile. | Use as install behavior reference; do not treat `output/` as source architecture. |
| `WeaselIME` | reference only | Legacy IMM path. The Yune Windows product should be TSF-first unless a concrete legacy-app requirement appears. | Default to drop later. Keep only if an explicit IMM32 requirement is proven. |
| `PyWeasel` | delete later | Python bridge is not on the Yune Windows product path and increases maintenance surface. | Do not port into the next architecture. |
| `librime/` submodule | reference only | Yune replaces the engine. Keeping a checked-out librime fork as a build input would keep old technical debt alive. | Stop building against it for Yune product slices; keep only as historical/reference input until removed safely. |
| `include/rime*.h`, `lib/rime.lib`, `output/rime.dll` | generated/package inputs | These should come from Yune packaging, not be maintained manually. | Automate package copy or consume a published Yune SDK/package. |
| `test/TestWeaselIPC` | reuse now | It is the fastest non-invasive proof that the server path reaches Yune. | Keep and extend into a stable Yune-backed IPC smoke harness. |
| `test/TestResponseParser` | reuse now | Useful for candidate/comment serialization and dictionary panel regressions. | Keep for wire-format and candidate-data compatibility tests. |

## Findings

- The existing TSF/server/IPC shell is valuable enough to keep for the first Yune-backed Windows dogfood.
- The old architecture should not constrain the next product architecture. Reuse should be tactical: TSF plumbing, installer lessons, caret/candidate positioning, and known TypeDuck settings/dictionary behavior.
- Current build inputs assume legacy dependencies. Missing x86 Boost was recoverable by building the needed Boost libraries locally, and the bundled WinSparkle library/DLL is x86, so x64 server builds required the x64 WinSparkle artifact from prior evidence.
- First-run Yune deployment can delay IPC readiness. A production host needs explicit readiness status and logs.
- `output/data` is not ignored. For Phase 0 smoke, schema data was staged in a temporary Yune target folder instead of copying it into the Windows repo.
- The current Windows frontend is not ready for product dogfooding: real TSF activation in Notepad exposed a crash before text could be committed.
- The crash remains a Yune/frontend boundary problem. Phase 0C rules out an active `RimeCandidate` stride mismatch, but finds a real candidate-comment byte mismatch: Yune's `ngohaig` comments do not match the TypeDuck v1.1.2 `\f\r1,...` rich dictionary payloads expected by the old TypeDuck UI path.
- The current installer/deployer path can register the IME, but cleanup is not robust enough to trust for repeated development loops without explicit verification.

## Phase 0A Blocker

The remaining acceptance proof is still the interactive TSF smoke:

- Type `ngohaig` in Notepad and confirm Yune-backed Cantonese candidates can be shown and committed without hanging Notepad or crashing `TypeDuckServer.exe`.
- Repeat in a Chromium/WebView-like text field after Notepad passes.

This no longer blocks on approval; approval was granted and the setup path ran. It now blocks on debugging or isolating the `TypeDuckServer.exe` crash path observed during the real TSF smoke.

## Required Boundary Diagnosis

Do these before any YuneHost or WebView2 product spike:

- Run `TypeDuckServer.exe` under PageHeap/Application Verifier, for example with `gflags /p /enable TypeDuckServer.exe /full`, and capture the first corrupting allocation/free stack.
- Confirm the frontend strides and owns the candidate array according to the exact `RimeCandidate` layout exported by the packaged Yune headers. Phase 0C non-elevated evidence confirms this layout is compatible.
- Diff the `ngohaig` candidate text/comment bytes emitted by Yune against the TypeDuck `librime` fork oracle for the same input, especially rich dictionary-panel comments using control bytes. Phase 0C non-elevated evidence confirms a comment-byte mismatch.
- Treat the current issue as a Yune TypeDuck-profile candidate-comment compatibility/contract bug unless the pending verifier crash stack proves an independent adapter/UI corruption path.
- Only after those checks pass should the remaining crash be attributed to pure WeaselUI/DirectWrite debt.
