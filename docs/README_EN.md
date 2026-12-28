# Audion Setup for Total Commander

[English README](README_EN.md) | [Русский README](README_RU.md)

Version 3.2.1 installs Total Commander x64 with Audion panels, menus, keyboard shortcuts, editors and plugins. Setup downloads Total Commander from Ghisler and fetches the programs you select during installation.

## First installation

1. Extract the entire archive. Run `Setup_En.exe` for English or `Setup_Ru.exe` for Russian.
2. Choose a new writable folder such as `C:\Apps\Audion TC`. Avoid Program Files. Allow extra space for downloads and extraction.
3. Select a preset and review the checkboxes. You can change the programs, editors and plugins. Choose a menu language. German menus use English scripts.
4. If you have a personal licence, select your `WINCMD.KEY`. Without it Total Commander runs in trial mode. Use the proxy button at the top of the window if needed.
5. Wait for setup to finish, check the log and start `TOTALCMD64.EXE` from the chosen folder.

Back up your settings and panels before applying the configuration to an existing installation. This mode can replace entire configuration files. For regular updates use the control panel in the build or Audion TC Updater.

## Choosing a preset

| Preset | Programs |
| --- | ---: |
| Initial | 7 |
| Audion | 33 |
| Ultimate | 48 |
| Admin | 32 |
| Creator | 23 |
| Developer | 16 |

Plugins and support tools are counted separately. In a test with TC 11.58.1, Audion and Ultimate occupied about 2.1 and 4.5 GiB respectively. Each included 12 plugins. Sizes can change with new releases.

## Downloads and updates

When selected, PeaZip installs first so Setup can unpack TestMem5 and DDU even on a clean Windows system. Otherwise the loader looks for 7-Zip when it needs to open 7z or self-extracting archives. If necessary it downloads PeaZip temporarily and removes the temporary folder when finished.

Windows tools unpack TC itself. Version 3.2.1 recognises links such as `tcmd115801x64.exe` and the new KeePassXC x64 archive name. Save your work and close TC before updating. The update script may terminate the running process.

If a download fails, review the “Not installed” list, source availability and proxy settings. Retry just the missing programs from the control panel. Keep your working build until the new one is complete.

## Setup with an agent

Open `SKILL.md` in the package root. Tell the agent the destination, preset and menu language. The wizard and agent share the same installation plan. For example, run this PowerShell command from the setup folder using a new destination.

```powershell
.\Setup\Scripts\Invoke-AudionInstall.ps1 -TargetRoot 'C:\Apps\Audion TC' -Set audion -Menu en -Lang en
```

Exit code 0 means completion and 2 means partial installation. For a custom set replace `-Set audion` with `-ListFile` followed by the list path. See `USER_GUIDE.md`, `PROJECT.md` and `Apps.md` in `Payload\Docs` for usage, design and the program inventory.
