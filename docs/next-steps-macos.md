# Next steps: Paratext 9.5+ on macOS via Wine (written 2026-12-06, untested)

Nothing in this file has been run on a Mac. It is a plan: what the Linux work should carry
over, what it cannot, and the order to test things in so that a failure tells you something.
Statements are marked **verified** (in this repo, on Linux), **inferred**, or **unknown**.

SIL's own position (Mac FAQ, 2023): no CrossOver/Wine setup known to work; use a Windows VM
(https://paratext.org/ufaqs/paratext-on-a-mac/). That stays the supported fallback --
Parallels or similar with Windows 11 on ARM. This plan is about whether Wine can now do better,
given that the startup crash's cause is known and fixed upstream.

## What should transfer

- **The startup-crash diagnosis.** Both Wine bugs live in platform-independent code:
  - Bug 40435: fixed in `dlls/win32u/sysparams.c`, commit `3d3a95f474`, wine-11.2
    (**verified** from source; see `docs/research-2026-09-14-culture-error.md`).
  - Bug 47439: the `HKLM\SYSTEM\CurrentControlSet\Control\Keyboard Layouts` keys, added by
    wine-staging's registry template (**verified** on Linux: 202 keys after `wineboot -u`).
  - So a macOS **staging** build >= 11.2 should clear the culture crash (**inferred**).
- **`tools/InputLangCheck.cs`** grades any Wine build in seconds. It is the first test.
- **The Paratext-side requirements:** 64-bit prefix, `dotnet48`, `gdiplus` (**verified** on
  Linux via Bottles' own recipe; winetricks' recipe is **unknown** on any platform here).
- **Logging approach:** `WINEDEBUG=+seh,+loaddll`, `ShowCrashDialog=0`, stderr captured.
  `tools/launch-paratext-logged.sh` and `tools/analyze-paratext-log.sh` assume Bottles paths
  and GNU tools; they need adapting (**inferred**).

## What does not transfer

| Linux piece | macOS status |
|---|---|
| Bottles (Flatpak) | Linux-only. Use a plain prefix + winetricks, or CrossOver, or a front-end such as Kegworks. |
| Kron4ek staging runner | Linux-only. Candidate: Gcenx's macOS builds, https://github.com/Gcenx/macOS_Wine_builds/releases. The Homebrew `wine@staging` / `wine-stable` casks are deprecated and were scheduled to be disabled 2026-09-01 for failing Gatekeeper; download from the releases page instead. |
| `X11 Driver` keys (`Decorated=N`, `UseTakeFocus=N`) | Do not apply. macOS uses `winemac.drv`, configured under `HKCU\Software\Wine\Mac Driver`. Whether the hidden main menu and focus stealing happen at all is **unknown**. |
| Negative-coordinate mouse bug (WineHQ #51166) | Filed against `winex11.drv`. The Mac driver is separate code; whether it has the same bug is **unknown**. Test only if a second display is used. |
| DXVK off | Different D3D stack (wined3d, or D3DMetal in CrossOver). The Gecko/D3D11 crash seen on Linux may or may not recur (**unknown**). The `d3d11/dxgi/d3d9/d3d10core=builtin` overrides are still the right first setting (**inferred**). |
| KWin, Wayland, XWayland scaling | Irrelevant. |

## New risks specific to the Mac

1. **Apple Silicon.** Wine runs x86-64 Windows code under Rosetta 2. Paratext 9.5 is 64-bit
   only, which avoids 32-bit-on-Rosetta problems. `dotnet48` installing cleanly under Rosetta +
   Wine is the step most likely to fail (**unknown**).
2. **Gatekeeper.** Downloaded Wine builds are unsigned or not notarized; expect to clear the
   quarantine attribute (`xattr -dr com.apple.quarantine <app>`). Do this only for a build you
   downloaded from the source named above.
3. **CrossOver.** Works only if its Wine base is >= 11.2 **and** it carries the
   `Keyboard Layouts` keys. CrossOver is not a staging build, so it may need
   `tools/keyboard-layouts-00000409.reg` (**unknown**; the probe answers it). CodeWeavers' entry
   rates Paratext "Installs, Will Not Run" on Mac, last tested on CrossOver 21.2, which predates
   the fix.

## Test plan, in order

Each step has a pass condition. Stop at the first failure and record it; the failure is the
finding.

### 1. Get a staging Wine >= 11.2

Download a staging build from the Gcenx releases page, clear quarantine, find its `bin/`
directory (inside the `.app` bundle; exact path depends on the release -- check, do not assume),
and confirm:

```bash
W="/path/to/wine/bin"              # the directory containing wine and wineserver
"$W/wine" --version                # pass: wine-11.x (Staging) with x >= 2
```

### 2. New prefix, then the probe -- before installing anything else

```bash
export WINEPREFIX="$HOME/.wine-paratext" WINEARCH=win64 PATH="$W:$PATH"
wineboot -u
grep -c 'Keyboard Layouts' "$WINEPREFIX/system.reg"   # pass: ~200 (202 on Linux)
```

The probe needs the .NET Framework compiler, so it can only run after step 3 installs
`dotnet48`. The `Keyboard Layouts` count above already tells you about bug 47439 now.

### 3. dotnet48 + gdiplus

```bash
curl -LO https://raw.githubusercontent.com/Winetricks/winetricks/master/src/winetricks
chmod +x winetricks
./winetricks -q dotnet48 gdiplus     # slow; the step most likely to fail
```

Pass: exits 0 and `drive_c/windows/Microsoft.NET/Framework64/v4.0.30319/csc.exe` exists.
If it fails, keep the full output -- that is the most useful report this plan can produce.

### 4. Run the probe

Use `.bat` files as on Linux (backslash paths get mangled on the command line):

```bash
mkdir -p "$WINEPREFIX/drive_c/probe"
cp tools/InputLangCheck.cs "$WINEPREFIX/drive_c/probe/"
printf '@echo off\r\ncd /d C:\\probe\r\nC:\\windows\\Microsoft.NET\\Framework64\\v4.0.30319\\csc.exe /nologo /r:System.Windows.Forms.dll /out:InputLangCheck.exe InputLangCheck.cs\r\n' > "$WINEPREFIX/drive_c/probe/build.bat"
printf '@echo off\r\ncd /d C:\\probe\r\nInputLangCheck.exe\r\n' > "$WINEPREFIX/drive_c/probe/run.bat"
wine cmd /c 'C:/probe/build.bat'
wine cmd /c 'C:/probe/run.bat'
```

Pass: `SPI_GETDEFAULTINPUTLANG ok=True hkl=0x4090409` and `PASS`
(`layout=Unknown layout` is expected; see `docs/verified-recipe-fedora.md` step 4).
`hkl=0x0` means the Wine build predates 11.2. A `NullReferenceException` from `LayoutName`
means the `Keyboard Layouts` keys are missing: import `tools/keyboard-layouts-00000409.reg`.

### 5. Install and launch Paratext with logging

```bash
for d in d3d11 dxgi d3d9 d3d10core; do
  wine reg add 'HKCU\Software\Wine\DllOverrides' /v $d /t REG_SZ /d builtin /f
done
wine reg add 'HKCU\Software\Wine\WineDbg' /v ShowCrashDialog /t REG_DWORD /d 0 /f
wine /path/to/ParatextInstaller.exe
WINEDEBUG=+seh,+loaddll wine "C:/Program Files/Paratext 9/Paratext.exe" 2> ~/paratext-wine.log
```

Pass: project-selection form shown, a resource downloads and opens. Compare against the
Linux checks: main menu visible, splash-screen crash after display changes, focus behaviour
alongside another Wine app.

### 6. Fix what breaks, Mac-side

For display and focus issues, look in `dlls/winemac.drv` (the `Mac Driver` registry options are
read in `macdrv_main.c`) instead of reusing the X11 settings. Read the source for the option
names; do not guess them.

### 7. Write it up

If it works: `docs/verified-recipe-macos.md` in the style of the Fedora recipe (expected output
at each step, harmless errors), a macOS branch in `setup-paratext-linux.sh` or a separate
script, and a README status line. Record the Mac model, chip, macOS version and Wine build.
If it fails: record the step, the exact output, and the Wine build, here.

## Out of scope for the first pass

Paratext <-> Logos verse sync (`docs/next-steps.md` C): Logos has a native Mac build, and
cross-process COM between a native Mac app and a Wine app does not exist, so the Linux plan
for this does not apply.

## Sources

- SIL Paratext Mac FAQ: https://paratext.org/ufaqs/paratext-on-a-mac/
- CodeWeavers compatibility entry: https://www.codeweavers.com/compatibility/crossover/paratext
- Gcenx macOS Wine builds: https://github.com/Gcenx/macOS_Wine_builds/releases
- Gcenx wine-on-mac notes: https://github.com/Gcenx/wine-on-mac
- Homebrew cask deprecation: https://formulae.brew.sh/cask/wine@staging and WineHQ bug 58946
  (https://list.winehq.org/archives/list/wine-bugs@list.winehq.org/thread/YCF5B2H2GCDUR6MSYIA2VFVQIJIOY7PM)
