# P2-WIN01 Phase 0C Boundary Evidence

Date: 2026-06-21.

Scope: non-elevated Phase 0C boundary diagnosis for the Notepad TSF crash found
in Phase 0A. This evidence was captured before any new YuneHost, WebView2, or
product implementation work.

## Status

This slice proves a Yune-vs-TypeDuck candidate comment boundary mismatch for
`ngohaig`, and rules out a simple `RimeCandidate` stride mismatch between the
packaged Yune headers and the active TypeDuck-Windows adapter headers.

It does not yet include the required Application Verifier/PageHeap crash stack.
That step is still pending explicit approval because it requires verifier state
changes plus test IME registration.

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
compatibility / candidate-comment boundary bug** as a real blocker:

- Candidate layout/stride is compatible at the active Yune/TypeDuck-Windows
  boundary.
- Candidate text is close enough at the top of the `ngohaig` page to show the
  same logical candidates are being produced.
- Candidate comments are not byte-compatible with the TypeDuck fork oracle.
- The old native UI has rich-comment parsing debt, but the data reaching it from
  Yune is not the rich payload shape that TypeDuck-Windows historically expects.

The crash stack is still required before closing Phase 0C. Application Verifier
or PageHeap must still capture whether the observed `ntdll.dll` heap corruption
and `DWrite.dll` access violation are triggered by the mismatched comment
contract, renderer handling, or another adapter/UI fault.

## Pending Approval-Gated Work

The following were not run in this evidence slice because they require explicit
approval:

- Enable PageHeap/Application Verifier for `TypeDuckServer.exe`.
- Register/install the test IME.
- Reproduce the Notepad TSF crash.
- Capture first corrupting allocation/free stack or the strongest available
  substitute if debugger tools are unavailable.
- Disable verifier, uninstall/unregister the test IME, and verify no active
  TypeDuck layout/process remains.

Tool discovery found `appverif.exe` present. `gflags.exe`, WinDbg, and `cdb.exe`
were not found in PATH or standard Windows Kits debugger locations during the
non-elevated pass.
