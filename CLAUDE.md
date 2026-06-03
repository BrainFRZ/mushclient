# MUSHclient — build & development notes

MUSHclient is a Windows MUD client: a 32-bit **MFC** C++ desktop application (MDI),
with embedded **Lua 5.1** scripting and a COM/ActiveX automation interface (luacom).
This repo is the source for version **5.07** (see `version.h`). There is no public 5.07
installer — the only released installer is 5.06; 5.07 is built from this source.

## Toolchain

- **Visual Studio 2022 Build Tools** (or full VS 2022) with:
  - C++ workload (MSVC **v143**, x86/Win32)
  - **MFC/ATL** component (`VC.ATLMFC`) — the project uses **static MFC** (`UseOfMfc=Static`)
  - A Windows 10/11 SDK
- MSBuild: `C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\MSBuild\Current\Bin\MSBuild.exe`

The project is **Win32 only** (no x64 configuration), MultiByte character set.

## Build

From the repo root:

```powershell
$msb = 'C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\MSBuild\Current\Bin\MSBuild.exe'

# Release
& $msb MUSHclient_2022.sln /t:Build /p:Configuration=Release /p:Platform=Win32 /m

# Debug
& $msb MUSHclient_2022.sln /t:Build /p:Configuration=Debug /p:Platform=Win32 /m
```

Outputs (both git-ignored):

| Config  | Output exe                |
|---------|---------------------------|
| Release | `WinRel\MUSHclient.exe`   |
| Debug   | `WinDebug\MUSHclient.exe` |

The build compiles the vendored libraries from source too: `pcre/`, `png/`, `sqlite3/`,
`zlib/` (so `sqlite3.c`, ~9.5 MB, makes a clean build take a few minutes; incremental
rebuilds are fast).

## Running

MUSHclient looks for its support files **next to the .exe**. These are NOT all in source
control (they come from the distribution release — see `README.md` "To run"), so after a
build copy them into the output dir (`WinRel\` or `WinDebug\`):

- Files: `lua5.1.dll`, `mushclient.hlp`, `mushclient.cnt`, `tips.txt`, `spellchecker.lua`
- Dirs:  `locale\` (contains `en.dll`, the menus/dialogs resource), `spell\`, `lua\`

Prefs are stored in `mushclient_prefs.sqlite` next to the exe (portable mode), or the
registry under `HKCU\Software\Gammon Software Solutions\MUSHclient` if absent.

Open a world at launch by passing its file as an argument:
`MUSHclient.exe worlds\MyWorld.MCL`.

## Vendored libraries

`pcre/`, `png/`, `sqlite3/`, `zlib/` each contain full upstream source plus a `readme.txt`
documenting the exact upstream version and the MUSHclient-specific edits (e.g. `png.h` has
pragma patches; `pngstruct.h` includes `../zlib/zlib.h`; `zconf.h` undefs `ZLIB_DLL`). When
updating a library, follow its `readme.txt` and re-apply those edits.

## Resources (en.dll)

`locale\en.dll` (menus, dialogs, strings) is built from a separate repo,
`mushclient_resources` (https://github.com/nickgammon/mushclient_resources). You only need
to rebuild it if you change menus/dialogs; otherwise the shipped `en.dll` is fine.

## Conventions

- This is an old, long-lived MFC codebase. Match the surrounding style of whatever file you
  edit (Hungarian-ish naming, MFC idioms) rather than imposing modern conventions.
- Keep changes Win32-buildable; don't introduce x64-only or non-MFC assumptions.
