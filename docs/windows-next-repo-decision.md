# Windows Next Repo Decision

Status: proposed Phase 0B decision, 2026-06-21.

## Decision

Do not create a fresh repository yet.

Keep working in `TypeDuck-Windows` on `dev` for Phase 0 and the first Yune-backed TSF dogfood. Treat the current repo as the discovery and proof harness.

The current state is not ready for a fresh YuneHost/WebView2 product spike. Phase 0A found that the existing IME can register and the server IPC path can reach Yune, but the real Notepad TSF path hangs/crashes before text can be committed. Diagnose the Yune/frontend boundary first, then review the repo decision again before writing new product layers.

Phase 0C evidence narrows that boundary: the active candidate struct layout is
compatible, but Yune's `ngohaig` candidate comments are not byte-compatible with
the TypeDuck v1.1.2 rich `\f\r1,...` payloads consumed by the old UI. Under
AppVerifier, Notepad blocks in the TSF DLL waiting for server IPC, while the
server stops inside Yune-backed `RimeCreateSession`; the same server hang
reproduces through console IPC without the candidate renderer.

## Rationale

- The existing repo already has TSF registration, key routing, composition, candidate-list integration, installer/deployer entry points, and TypeDuck-specific UI behavior.
- The current `dev` tree can build x64 server/deployer/test artifacts and Win32 TSF/IME artifacts against Yune with narrow compatibility fixes.
- The repo is now the fastest place to reproduce the interactive crash because it contains the exact TSF, server, candidate UI, and setup path that failed.
- It is also the fastest place to verify the Yune session-creation and candidate-comment boundary fixes or prove an independent adapter/UI crash path, because `RimeWithWeasel`, `WeaselIPCServer`, and `WeaselUI` are the current consumers around that boundary.
- A fresh repo before TSF proof would force us to rediscover Windows IME registration and TSF lifecycle behavior before we know which pieces actually need to survive.
- The old architecture is not the target. Keeping this repo now is a risk-reduction move, not a promise to preserve every module.
- The repo decision must be re-evaluated immediately after the first passing interactive Notepad smoke. That is the natural point where TSF, IPC, installer, server, and candidate-rendering survival value is known.

## What Carries Forward

Carry forward as implementation or reference:

- TSF lifecycle and registration lessons from `WeaselTSF`
- key routing and edit-session behavior
- caret/input-position handling
- native candidate-window behavior and placement lessons
- existing IPC smoke harnesses
- installer/deployer lifecycle lessons
- TypeDuck dictionary panel, language/comment, and settings behavior as product requirements

## What Should Be Rewritten

Rewrite or replace for the Yune-first product:

- the broad `RimeWithWeasel` engine adapter, replaced by a narrow YuneHost contract
- settings/dictionary/debug UI, likely using the M24 React/Tailwind surface in WebView2 if the spike proves it is light enough
- candidate-window rendering if the current UI debt blocks modern UX
- release packaging and dependency bootstrap
- generated/manual engine package copy steps

## What Should Be Abandoned Unless Proven Needed

- embedded `librime/` as a production build input
- old Python bridge (`PyWeasel`)
- legacy `WeaselIME`/IMM path unless a concrete legacy-app requirement is proven
- unpinned install-time schema download behavior
- generated `output/` as source truth
- old integration branch cleanup plans as execution truth for the Yune product

## Fresh Repo Trigger

Re-evaluate the repo decision immediately after the first passing interactive Notepad smoke.

Create a fresh Yune-first Windows repo only if, after the Phase 0A blocker is resolved or explicitly abandoned with reviewer approval, at least one of these is true:

- current repo project/build structure becomes more expensive than copying the useful TSF/installer pieces
- the old Weasel architecture forces unsafe or broad Yune ABI changes
- WebView2/settings integration or native candidate UI work is cleaner as a new app shell
- cleanup of obsolete librime/Weasel/Python surfaces becomes more work than extraction

If a fresh repo is chosen later, this audit must be the copy list: TSF lifecycle, key routing, candidate positioning, installer lessons, tests, and TypeDuck behavior requirements. Everything else is rewritten or discarded deliberately.

Until then, the next action is not repo creation. It is to fix or explicitly
isolate the Yune session-creation and candidate-comment boundaries, then make
the current TSF smoke pass or produce a reviewed decision that the old native
server/UI path should be bypassed.

## Working Rules

- Target `dev` until a slice becomes invasive enough to justify a branch.
- Stage only explicit paths.
- Preserve existing untracked integration artifacts unless intentionally adopting them.
- Do not sweep generated build output, `.github`, or old integration plans into Yune-first commits by accident.
