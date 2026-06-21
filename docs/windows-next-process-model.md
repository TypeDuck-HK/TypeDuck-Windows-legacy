# Windows Next Process Model

Status: proposed Phase 0B decision, 2026-06-21.

## Decision

Use a shared Yune-backed host process with a narrow IPC/client contract first.

Do not embed Yune directly inside the TSF DLL for the first dogfood. Do not create a broad browser-to-engine bridge. Keep candidate windows and inline composition native.

Do not start real YuneHost or WebView2 product code until Phase 0A's interactive TSF blocker is reviewed and localized. The non-invasive IPC path is good, but the Notepad TSF path currently hangs/crashes before text can be committed.

Phase 0C has localized the current blocker to the Yune/frontend boundary. The
active TypeDuck-Windows adapter and packaged Yune headers agree on the x64
`RimeCandidate` layout, but Yune's `ngohaig` candidate comments do not match the
TypeDuck v1.1.2 rich comment payloads (`\f\r1,...`) that the existing UI parses
for dictionary-panel data. Under AppVerifier, Notepad blocks in the TSF DLL while
waiting for server IPC, and the server is stopped inside Yune-backed
`RimeCreateSession`; the same server hang reproduces through console IPC without
Notepad or DirectWrite rendering.

## Process Shape

```text
TSF DLL / client
  - key routing
  - focus and edit sinks
  - composition lifecycle
  - caret/input-position updates
  - native candidate-window coordination
        |
        | narrow local IPC
        v
YuneHost process
  - initialize Yune package
  - create/destroy sessions
  - switch schemas
  - process key events
  - expose context/status/commit data
  - enforce privacy/sensitive-context policy
  - expose default-off AI staging seam
        |
        | narrow settings/debug bridge only
        v
Settings surface
  - schema list and safe options
  - dictionary operations
  - diagnostics
```

## Why This First

- The current TypeDuck-Windows frontend already separates TSF clients from the server through IPC.
- The Phase 0A non-invasive smoke proved that the existing server path can load Yune and return `jyut6ping3` candidates through IPC.
- The Phase 0A interactive Notepad smoke proved the old frontend or Yune/frontend boundary still has a crash/hang path that must be fixed or isolated before dogfood.
- A shared host isolates the engine from TSF COM lifetime, process bitness, and host-app instability.
- A host process gives us a natural place for readiness, diagnostics, learning policy, sensitive-context suppression, and future default-off AI staging.
- Keeping candidate UI native avoids coupling real-time composition to WebView2 or browser timing.

## Contract Boundaries

The first YuneHost contract should be small:

- initialize/shutdown host
- list/switch schemas
- create/destroy sessions
- focus in/out
- process key
- read status/context/candidates/commit
- commit or clear composition
- set safe options
- report readiness and diagnostics

The contract must not require widening `RimeApi` unless a documented host requirement proves there is no stable alternative.

## Privacy From The Start

YuneHost must carry context sensitivity as first-class state:

- password fields and secure contexts suppress learning
- password fields and secure contexts suppress history capture
- password fields and secure contexts suppress AI staging
- default deterministic typing must be unchanged when AI staging is off

The AI seam can exist as a default-off internal stage, conceptually `stage_ai`, but it must not call network services or change normal typing in the first spike.

## Settings And WebView2

WebView2 is only a candidate for settings, dictionary, and diagnostics UI:

- schema list
- safe option toggles
- dictionary management
- debug/status panels

It is not the candidate window, not inline composition, and not a general browser control channel into the engine.

## Phase 0A Result

Current evidence supports this process model but does not clear it for implementation:

- Yune package load and server IPC passed.
- IME registration passed through the existing setup/deployer path.
- Real Notepad TSF activation failed with a Notepad hang plus `TypeDuckServer.exe` crashes in `ntdll.dll` and `DWrite.dll`.
- Phase 0C evidence verifies `RimeCandidate` layout compatibility, finds a real Yune-vs-TypeDuck fork candidate-comment mismatch for `ngohaig`, and shows an AppVerifier hang in Yune-backed `RimeCreateSession` before candidate rendering.
- The exact first corrupting allocation/free stack for the original crash remains missing because AppVerifier changed the failure mode to a pre-candidate hang. Phase 0C cleanup removed active verifier/IME state; only a reboot-pending `TypeDuck.dll.old.0` backup remains.

## Exit Criteria For This Model

Proceed past Phase 0 only when:

- the interactive TSF smoke proves the current frontend can type through Yune without crashing or hanging
- the Yune boundary blockers are fixed or explicitly ruled out as the crash cause; the struct layout boundary is already compatible in Phase 0C evidence
- the audit and repo decision are reviewed
- a console/test harness can exercise the YuneHost contract without TSF
- the host contract preserves deterministic behavior and ABI stability
