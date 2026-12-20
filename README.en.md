[한국어](README.md)

# cc-wt-tab-focus

Notes on how to focus the right Windows Terminal tab when a Claude Code notification is clicked, and the pitfalls I hit along the way. This is a write-up, not a tool. It was verified on one personal Windows 11 PC.

## Summary
- Pin each tab's name as `cc-<name>` (`wt new-tab --title`). Set the profile's `suppressApplicationTitle: true` so the app cannot overwrite the title.
- When a response finishes, put `window-handle|tab-name` in the toast link. Only when there is no window handle, no tab name, and no desktop app window, put `sess-<session ID>` instead; the click finds the tab through the `tab-records` and `list-tab.txt`. If there is only a window handle, put just `claudefocus:<window handle>`. (Latest code; checked twice on this PC on 2026-12-19 by the user.)
- On click, find the tab's index by name with UI Automation, then call `wt -w 0 focus-tab -t N` directly.
- With no Windows Terminal ancestor but a desktop app window (for example, the Claude desktop app), bring that window to the front, found from the `WindowsApps\Claude_*` process. With neither, the `sess-<id>` link finds the tab.
- The launcher `open-cc-tab.ps1` opens a `cc-` tab at the `-Shell` (Git Bash, PowerShell, cmd, WSL) and `-Dir` (Windows path) you choose. A WSL path (`~/example`) given to `-Dir` ends with "folder not found" (`Test-Path` check, confirmed in code). WSL folders open through `open-git-tab.ps1`, which takes `\\wsl$` paths.

## Opening a tab per shell
- Windows shells: `wt -w new new-tab --title cc-<name> -d "<folder>" cmd /k "set CC_TAB_TITLE=cc-<name>&& <run>"`
- WSL: put `set WSLENV=CC_TAB_TITLE/u&& wsl.exe -d <distro> --cd <path>` inside the same `cmd /k`. The name must be set on the Windows side (in `cmd`) to reach the hook through WSL. Setting it only inside WSL does not pass it on.
- Claude Code inside WSL needs a Stop hook in the Claude Code settings file (`.claude/settings.json`) for the toast to appear. The hook command calls the Windows `toast-stop.ps1` through `powershell.exe`.

## Pitfalls
1. In `cmd`, `set X=val && ...` stores the space before `&&` in the value. Write `set X=val&& ...`.
2. Passing bash options (`-lc`, `--login`) directly to `wt` dropped the tab title. Go through `cmd /k`.
3. A `;` inside `wt` arguments is a command separator. Use `&&`.
4. Wrapping `wt -w 0 focus-tab` in `Start-Process` did not select the tab. Calling `wt.exe` directly worked.
5. A console-subsystem COM server shows a console window when Explorer starts it. Build it as a GUI app (winexe).
6. `Get-Process` returns one main window per process, so counting windows with it is wrong. It returns the last-active window. A "only one window" rule built on it was wrong, so it was removed.
7. On this PC, clicking a toast with a custom protocol link failed several times. The Windows built-in `ms-settings:` link opened. Launching the custom link directly (`Start-Process`) worked. The current setup uses the `claudefocus` protocol.
8. If another tool's install script overwrites or removes the same protocol registration, toast clicks break.
9. `Start-Process -ArgumentList` joins array items with spaces without quoting. A folder path with spaces (for example `C:\example\sample folder`) was split, so `wt` treated the word after the space as the program to run (0x80070002). Quote the `-d` value.
10. In older code, a session opened without a tab name (for example, a plain WSL tab) could not be picked by the toast click; only the window came forward. The latest code has `tag-tab.ps1` record `cc-<first 8 characters of the session ID>` as the tab name, and when no Windows Terminal window is found, the toast link is `sess-<id>`, which the click resolves to a tab (checked on this PC on 2026-12-19).
11. If a session opened without a tab name gets its answer from a different tab, the toast points at that session's tab. Pick the right tab when testing.
12. The `CC_TAB_TITLE` environment variable can be inherited and point to a tab that is already closed. `tag-tab.ps1` records the name only when a tab with that name actually exists, and records nothing otherwise. `toast-stop.ps1` does not read the environment variable; it reads only the record file. (Basis: tag-tab.ps1 lines 4-5, toast-stop.ps1 line 100.)
13. The completion notification sends a terminal bell (BEL) to the session console along with the toast, so the tab shows it. (Basis: toast-stop.ps1 after line 149.)

## Related files
The scripts below are not in this repository.
- `toast-stop.ps1`: Stop hook. Builds the toast. The Windows and WSL `settings.json` both call this file.
- `register-focus-protocol.ps1`: registers the `claudefocus:` protocol under HKCU.
- `focus-window.ps1`: receives the protocol click and brings the window forward. A `sess-<id>` link is resolved at click time in this order: `tab-records\<id>.front.txt`, `%USERPROFILE%\.claude\daemon\attach-journal`, then `list-tab.txt`.
- `focus-tab.ps1`: finds the tab by name with UI Automation and calls `wt focus-tab`.
- `open-cc-tab.ps1`: the launcher that opens a `cc-` tab.
- `tag-tab.ps1`: SessionStart hook. Records the session's tab name in `tab-records\<id>.txt` and the front tab at start in `<id>.front.txt`. This is a core hook for finding the tab.
- `new-claude-tab.ps1`, `open-git-tab.ps1`: helper scripts for opening tabs. `open-git-tab.ps1` also opens WSL `\\wsl$` paths.
- `list-tab.txt`: the tab name of the list window (last fallback). `%USERPROFILE%\.claude\sessions` and `%USERPROFILE%\.claude\daemon\attach-journal`: records that match sessions to tabs.

If something goes wrong, check `toast-stop.log`, `tag-tab.log`, `focus-window.log`, and `focus-tab.log` in the same folder as the scripts.

## Verified on this PC
- Pinned tab name + `focus-tab`: clicking the toast selected the right tab (confirmed by the user).
- Desktop app session: clicking the toast brought the desktop window to the front (confirmed by the user).
- Context menu package (sparse package + COM EXE): right-click a folder to open a named Git Bash tab in a new window.
- `C:\example`: Git Bash, PowerShell, cmd, and WSL tabs all opened with `cc-` names, and the toast click selected the right tab (confirmed by the user).
- A WSL path (`~/example/sample-repo`) opened as a `cc-` tab, and the toast click selected the right tab (confirmed by the user).

## Not yet verified
- Other PCs, other Windows versions, elevated (administrator) terminals.
- The exact cause of the custom-protocol toast failure is not determined. The current `claudefocus` setup works, so the feature does not need it. Investigate only if the protocol name changes or the method moves to another PC.
- Moving the WSL setup (hook, PATH) to another distro or another user.
