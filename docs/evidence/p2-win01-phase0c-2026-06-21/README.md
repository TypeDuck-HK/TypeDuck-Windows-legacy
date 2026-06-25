# P2-WIN01 Phase 0C Boundary Evidence

Date: 2026-06-21.

Scope: Phase 0C boundary diagnosis for the Notepad TSF crash found in Phase 0A.
This evidence was captured before any new YuneHost, WebView2, or product
implementation work.

## Status

This slice proves a Yune-vs-TypeDuck candidate comment boundary mismatch for
`ngohaig`, rules out a simple `RimeCandidate` stride mismatch between the
packaged Yune headers and the active TypeDuck-Windows adapter headers, and adds
Application Verifier evidence from the interactive TSF path.

Application Verifier did not reproduce the original Phase 0A heap-corruption or
`DWrite.dll` crash stop. It changed the first observable failure into a hang:
Notepad waits in the TypeDuck TSF DLL for server IPC, while
`TypeDuckServer.exe` is stopped under verifier heap instrumentation inside the
Yune-backed `rime.dll` `RimeCreateSession` path. A console IPC warmup reproduces
the same server-side verifier hang without Notepad or the candidate renderer.

The exact first corrupting allocation/free stack for the original Phase 0A crash
therefore remains missing. The strongest current classification is still **1:
Yune TypeDuck-profile compatibility / boundary bug**, with the boundary now
broader than candidate comments alone: candidate comments are byte-incompatible,
and verifier exposes a Yune-backed session-creation blocker before candidate UI
rendering.

## Inputs

- Yune repo: `C:\Users\laubonghaudoi\Documents\GitHub\yune`
- Yune branch/revision: `main` at `40d5b2123eebecc3fc47f2f9fbd9fc0ebc24d405`
- TypeDuck-Windows repo: `C:\Users\laubonghaudoi\Documents\GitHub\TypeDuck-Windows`
- TypeDuck-Windows branch/revision: `dev` at `db1e493015ff4487ad90bdeaae4b056f3e7be427`
- Yune package output: `target\typeduck-windows-native\x86_64-pc-windows-msvc\dist`
- TypeDuck fork oracle: TypeDuck-HK/librime `v1.1.2`
  `74cb52b78fb2411137a7643f6c8bc6517acfde69`
- TypeDuck schema oracle data: `TypeDuck-HK/schema`
  `1bed1ae6a0ab48055f073774d7dfd152a171c548`

Both repos matched their upstream branch before the rebuild/capture work.

## Rebuild And Smoke

Yune package:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File C:\Users\laubonghaudoi\Documents\GitHub\yune\scripts\package-typeduck-windows.ps1
```

Result: packaged TypeDuck profile smoke passed through
`rime_get_typeduck_profile_api()`.

TypeDuck-Windows artifacts rebuilt without IME registration:

```powershell
& "C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe" weasel.sln /p:Configuration=Release /p:Platform=x64 /m
& "C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe" RimeWithWeasel\RimeWithWeasel.vcxproj /p:Configuration=Release /p:Platform=x64 /p:SolutionDir=C:\Users\laubonghaudoi\Documents\GitHub\TypeDuck-Windows\ /m
& "C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe" WeaselIPCServer\WeaselIPCServer.vcxproj /p:Configuration=Release /p:Platform=x64 /p:SolutionDir=C:\Users\laubonghaudoi\Documents\GitHub\TypeDuck-Windows\ /m
& "C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe" WeaselServer\WeaselServer.vcxproj /p:Configuration=Release /p:Platform=x64 /p:SolutionDir=C:\Users\laubonghaudoi\Documents\GitHub\TypeDuck-Windows\ /m
& "C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe" WeaselDeployer\WeaselDeployer.vcxproj /p:Configuration=Release /p:Platform=x64 /p:SolutionDir=C:\Users\laubonghaudoi\Documents\GitHub\TypeDuck-Windows\ /m
& "C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe" test\TestWeaselIPC\TestWeaselIPC.vcxproj /p:Configuration=Release /p:Platform=x64 /p:SolutionDir=C:\Users\laubonghaudoi\Documents\GitHub\TypeDuck-Windows\ /m
& "C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe" WeaselTSF\WeaselTSF.vcxproj /p:Configuration=ReleaseHant /p:Platform=Win32 /p:SolutionDir=C:\Users\laubonghaudoi\Documents\GitHub\TypeDuck-Windows\ /m
& "C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe" WeaselIME\WeaselIME.vcxproj /p:Configuration=ReleaseHant /p:Platform=Win32 /p:SolutionDir=C:\Users\laubonghaudoi\Documents\GitHub\TypeDuck-Windows\ /m
```

The x64 server build required the x64 WinSparkle import library and DLL as a
local generated build input. The repository's checked-in/generated
`lib\WinSparkle.lib` and `output\WinSparkle.dll` are x86.

Non-invasive IPC smoke:

```powershell
$out = "C:\Users\laubonghaudoi\Documents\GitHub\TypeDuck-Windows\output"
$test = "C:\Users\laubonghaudoi\Documents\GitHub\TypeDuck-Windows\x64\Release\TestTypeDuckIPC.exe"
$server = Start-Process -FilePath "$out\TypeDuckServer.exe" -WorkingDirectory $out -PassThru -WindowStyle Hidden
"ngohaig`n" | & $test /console
& $test /stop
```

Result: exit code `0`; `status.schema_id=jyut6ping3`; candidate data returned.

## AppVerifier TSF Reproduction

Captured files:

- `appverifier-notepad-tsf-hang-stack-excerpt.txt`
- `appverifier-server-rime-create-session-stack-excerpt.txt`
- `appverifier-ipc-rime-create-session-stack-excerpt.txt`
- `cleanup-status.txt`

Setup:

- WER LocalDumps was enabled for `TypeDuckServer.exe`.
- Application Verifier was enabled for `TypeDuckServer.exe` using the installed
  `appverif.exe`.
- The test IME was registered through the existing setup/deployer path.
- The active profile was switched to TypeDuck with
  `ITfInputProcessorProfileMgr::ActivateProfile`.

Notepad reproduction result:

- Notepad did not reach a visible candidate-rendering stack.
- The target Notepad process was blocked in `TypeDuck.dll`:
  `WeaselTSF::ActivateEx` -> `_EnsureServerConnected` ->
  `weasel::ClientImpl::_SendMessage` -> `ReadFile`.
- The paired `TypeDuckServer.exe` process had verifier modules loaded and was
  stopped under `RtlAllocateHeap` / verifier frames inside Yune-backed
  `rime.dll`: `RimeCreateSession` -> `RimeSelectSchema` ->
  `rime_levers_get_api` frames.

Console IPC reproduction result:

- `TestTypeDuckIPC.exe /console` with `ngohaig` timed out under the same
  verifier setup.
- The server stack again stopped under verifier heap instrumentation inside
  Yune-backed `RimeCreateSession`.
- This reproduction does not involve Notepad, `WeaselTSF`, `WeaselUI`, or
  DirectWrite candidate rendering, so pure renderer debt is not the first
  verifier-observed blocker.

Cleanup status:

- User-level WER dump state was removed.
- The user input list was restored to `en-US` / `0409:00000409`.
- No `TypeDuckServer.exe`, `TestTypeDuckIPC.exe`, or Notepad smoke process
  remained active after the smoke.
- Application Verifier was disabled for `TypeDuckServer.exe`, and machine-level
  TypeDuck TIP/layout registration was removed.
- Active TypeDuck files were removed from `System32` and `SysWOW64`; only
  `C:\Windows\System32\TypeDuck.dll.old.0` remains as a reboot-pending backup
  deletion. See `cleanup-status.txt`.

## Candidate Layout

Mechanical layout probe:

- `rime-candidate-layout-probe.txt`

Findings:

- Active TypeDuck-Windows `include\rime_api.h`: x64 `RimeCandidate` size `24`;
  offsets `text=0`, `comment=8`, `reserved=16`.
- Packaged Yune `dist\include\rime_api.h`: x64 `RimeCandidate` size `24`;
  offsets `text=0`, `comment=8`, `reserved=16`.
- Embedded TypeDuck fork `librime\src\rime_api.h`: x64 `RimeCandidate` size
  `32`; offsets `text=0`, `comment=8`, `quality=16`, `reserved=24`.

Conclusion: the current Yune-backed TypeDuck-Windows build is not using a
fork-shaped `RimeCandidate` stride at the active adapter boundary. The packaged
Yune header and active TypeDuck-Windows header agree.

## Ownership And Consumption

Source inspection found:

- `RimeWithWeasel\RimeWithWeasel.cpp` copies `ctx.menu.candidates[i].text` and
  `ctx.menu.candidates[i].comment` into `weasel::CandidateInfo` before
  `RimeFreeContext`.
- Raw `RimeCandidate` arrays do not cross IPC. They are converted to
  `CandidateInfo` vectors and serialized as `ctx.cand=`.
- `WeaselUI` parses rich comments directly. Relevant sites include
  `WeaselUI\WeaselPanel.cpp`, `WeaselUI\VerticalLayout.cpp`, and
  `WeaselUI\MultiHintPanel.cpp`.
- The renderer has fragile assumptions around rich comment rows, including
  unchecked split entries and dictionary-row parsing. These remain renderer
  debt, but they are exercised only when rich comment payloads are present.

## Candidate Bytes

Captured files:

- `yune-direct-jyut6ping3-ngohaig.json`
- `typeduck-v112-direct-jyut6ping3-ngohaig.json`
- `typeduck-v112-mobile-ngohaig.json`
- `ngohaig-candidate-boundary-diff-summary.json`

For Windows-facing `jyut6ping3`, Yune and the TypeDuck v1.1.2 oracle agree on
the first four candidate texts for `ngohaig`:

- candidate 0: `U+6211 U+4FC2 U+500B`
- candidate 1: `U+6211 U+4FC2`
- candidate 2: `U+6211 U+55BA`
- candidate 3: `U+6211`

They do not agree on candidate comments:

- Yune candidate 0 comment: display marker `U+262F` surrounded by spaces.
- TypeDuck v1.1.2 candidate 0 comment: rich payload starting with bytes
  `0c 0d 31 2c` (`\f\r1,`) and carrying multiple dictionary rows.
- Yune candidates 1-3 comments: literal text like `\fngo5hai6` with no actual
  form-feed byte and no carriage-return row separators.
- TypeDuck v1.1.2 candidates 1-3 comments: rich payloads starting with actual
  `\f\r1,` bytes.

The mobile oracle capture confirms the same TypeDuck v1.1.2 rich-comment shape
for `ngohaig` when the mobile schema is active.

## Current Classification

Current evidence supports classification **1: Yune TypeDuck-profile
compatibility / boundary bug** as the blocking bucket:

- Candidate layout/stride is compatible at the active Yune/TypeDuck-Windows
  boundary.
- Candidate text is close enough at the top of the `ngohaig` page to show the
  same logical candidates are being produced.
- Candidate comments are not byte-compatible with the TypeDuck fork oracle.
- The old native UI has rich-comment parsing debt, but the data reaching it from
  Yune is not the rich payload shape that TypeDuck-Windows historically expects.
- Under AppVerifier, the first reproducible blocker is in the Yune-backed
  `RimeCreateSession` path and can be reproduced through console IPC without
  Notepad, `WeaselUI`, or DirectWrite rendering.

This does not prove that the original Phase 0A `DWrite.dll` crash was caused by
`RimeCreateSession`; it proves that verifier finds an earlier Yune boundary
blocker before candidate rendering. The first corrupting allocation/free stack
for the original crash remains the main missing evidence.

## Remaining Work

- Fix or isolate the Yune TypeDuck-profile boundary blockers, then rerun the
  interactive Notepad smoke without verifier to determine whether the original
  Phase 0A `ntdll.dll`/`DWrite.dll` crash is gone or remains as separate UI debt.

Tool discovery found `appverif.exe` present. `gflags.exe`, WinDbg, and `cdb.exe`
were not found in PATH or standard Windows Kits debugger locations during this
slice.
