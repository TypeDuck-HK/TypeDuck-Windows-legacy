# P2-WIN01 Phase 0A Evidence

Date: 2026-06-21.

Scope: current TypeDuck-Windows `dev` built against the current Yune package, including approved IME registration and a real Notepad TSF smoke attempt.

## Build Inputs

- Windows repo: `C:\Users\laubonghaudoi\Documents\GitHub\TypeDuck-Windows`
- Windows revision: `f3ffcfe` (`Force LF`)
- Yune package output: `C:\Users\laubonghaudoi\Documents\GitHub\yune\target\typeduck-windows-native\x86_64-pc-windows-msvc\dist`
- Temporary smoke output: `C:\Users\laubonghaudoi\Documents\GitHub\yune\target\p2-win-phase0a-smoke\20260621-140757-current-build\output`
- Raw smoke logs: `C:\Users\laubonghaudoi\Documents\GitHub\yune\target\p2-win-phase0a-smoke\current-build-ipc-ready`

## Commands

Yune package:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File C:\Users\laubonghaudoi\Documents\GitHub\yune\scripts\package-typeduck-windows.ps1
```

Windows x64 build:

```powershell
& "C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe" weasel.sln /p:Configuration=Release /p:Platform=x64 /m
& "C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe" RimeWithWeasel\RimeWithWeasel.vcxproj /p:Configuration=Release /p:Platform=x64 /p:SolutionDir=C:\Users\laubonghaudoi\Documents\GitHub\TypeDuck-Windows\ /m
& "C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe" WeaselIPCServer\WeaselIPCServer.vcxproj /p:Configuration=Release /p:Platform=x64 /p:SolutionDir=C:\Users\laubonghaudoi\Documents\GitHub\TypeDuck-Windows\ /m
& "C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe" WeaselServer\WeaselServer.vcxproj /p:Configuration=Release /p:Platform=x64 /p:SolutionDir=C:\Users\laubonghaudoi\Documents\GitHub\TypeDuck-Windows\ /m
& "C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe" WeaselDeployer\WeaselDeployer.vcxproj /p:Configuration=Release /p:Platform=x64 /p:SolutionDir=C:\Users\laubonghaudoi\Documents\GitHub\TypeDuck-Windows\ /m
& "C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe" test\TestWeaselIPC\TestWeaselIPC.vcxproj /p:Configuration=Release /p:Platform=x64 /p:SolutionDir=C:\Users\laubonghaudoi\Documents\GitHub\TypeDuck-Windows\ /m
```

Win32 Traditional TSF/IME build:

```powershell
cd C:\b184
cmd.exe /c "call ""C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvarsall.bat"" x86 && b2 -j%NUMBER_OF_PROCESSORS% --with-thread --with-serialization --with-system --with-chrono --with-date_time --with-atomic define=BOOST_USE_WINAPI_VERSION=0x0603 toolset=msvc-14.3 link=static runtime-link=static architecture=x86 address-model=32 stage"

& "C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe" WeaselTSF\WeaselTSF.vcxproj /p:Configuration=ReleaseHant /p:Platform=Win32 /p:SolutionDir=C:\Users\laubonghaudoi\Documents\GitHub\TypeDuck-Windows\ /m
& "C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe" WeaselIME\WeaselIME.vcxproj /p:Configuration=ReleaseHant /p:Platform=Win32 /p:SolutionDir=C:\Users\laubonghaudoi\Documents\GitHub\TypeDuck-Windows\ /m
```

Non-invasive IPC smoke:

```powershell
$out = "C:\Users\laubonghaudoi\Documents\GitHub\yune\target\p2-win-phase0a-smoke\20260621-140757-current-build\output"
$p = Start-Process -FilePath "$out\TypeDuckServer.exe" -WorkingDirectory $out -PassThru -WindowStyle Hidden
"ngohaig`n" | & "$out\TestTypeDuckIPC.exe" /console
& "$out\TestTypeDuckIPC.exe" /stop
```

Approved install/register smoke:

```powershell
$out = "C:\Users\laubonghaudoi\Documents\GitHub\yune\target\p2-win-phase0a-smoke\20260621-140757-current-build\output"
Start-Process -FilePath "$out\TypeDuckSetup.exe" -ArgumentList "/t" -WorkingDirectory $out -Verb RunAs -Wait
Start-Process -FilePath "$out\TypeDuckDeployer.exe" -ArgumentList "/install" -WorkingDirectory $out -Verb RunAs -Wait
```

Interactive Notepad TSF smoke:

```powershell
# Activate TypeDuck TSF profile, open Notepad, type ngohaig, attempt to capture the committed text.
# The smoke failed before commit; see notepad-tsf-smoke.txt and notepad-tsf-smoke-windows-events.txt.
```

Cleanup:

```powershell
$out = "C:\Users\laubonghaudoi\Documents\GitHub\yune\target\p2-win-phase0a-smoke\20260621-140757-current-build\output"
Start-Process -FilePath "$out\TypeDuckSetup.exe" -ArgumentList "/u" -WorkingDirectory $out -Verb RunAs -Wait
# Followed by targeted registry/file cleanup for the test registration.
```

## Results

- `TypeDuckServer.exe` started and first-run Yune schema deployment completed.
- IPC readiness can take up to about one minute on a fresh user-data directory while schema artifacts are built.
- `TestTypeDuckIPC.exe /console` exited `0`.
- `TestTypeDuckIPC.exe /stop` exited `0`.
- The console response included `status.schema_id=jyut6ping3`, progressive preedit for `ngohaig`, and candidate payload rows including `ngo5hai6`, `ngo5hai6mai6`, `ngo5hai2`, and the composed `ngo5hai6go3`.
- `TypeDuckSetup.exe /t` exited `0`.
- `TypeDuckDeployer.exe /install` exited `0`.
- Installed file checks confirmed x64 files under `C:\Windows\System32` and Win32 files under `C:\Windows\SysWOW64` during the smoke.
- Keyboard-layout and TSF/TIP registry entries were present during the smoke.

## Blocker

The real interactive Notepad TSF smoke failed:

- The smoke attempted to activate the TypeDuck TSF profile, open Notepad, type `ngohaig`, and capture committed text.
- Notepad became unresponsive before a commit could be captured.
- `notepad-tsf-smoke.png` shows the hung Notepad state.
- `notepad-tsf-smoke.txt` records the empty clipboard capture and screenshot path.
- Windows event evidence records `TypeDuckServer.exe` crashes:
  - `ntdll.dll`, exception `0xc0000374` (heap corruption)
  - `DWrite.dll`, exception `0xc0000005`
- Windows event evidence also records a Notepad `MoAppHang`.

The non-invasive IPC path reached Yune and returned Cantonese candidates, so candidate generation works through the server IPC path. The failing path is interactive consumption/rendering of those candidates; candidate struct layout, ownership, and rich comment bytes must be ruled out before this is classified as pure frontend rendering debt.

## Cleanup

- `TypeDuckSetup.exe /u` exited `0`.
- Targeted cleanup removed the test TypeDuck registry keys and active TypeDuck files.
- No `TypeDuckServer.exe` or Notepad process remained after cleanup verification.
- No active keyboard layout entry referenced `TypeDuck.ime` after cleanup verification.
- `C:\Windows\System32\TypeDuck.dll.old.0` remained as a backup file, but Windows scheduled it for deletion through `PendingFileRenameOperations`; it should disappear after reboot.
