# git-workflow

A desktop app for Git that understands the components of your project: component-based staging, Conventional Commits, a branch tree, history and file history, stashes, worktrees, reflog recovery, interactive history editing, bisect, repository groups, automation (commands, pre-commit and pre-push checks, workflows, commit templates) and GitHub pull requests, issues, CI status and releases.

This repository only hosts the installers. Download them from **[Releases](../../releases/latest)**.

## Download

| System | File |
|---|---|
| macOS, Apple Silicon (M1 and later) | `git-workflow-<version>-macos-apple-silicon.dmg` |
| macOS, Intel | `git-workflow-<version>-macos-intel.dmg` |
| Windows 10/11, 64-bit | `git-workflow-<version>-windows-x64-setup.exe` |
| Ubuntu / Debian, 64-bit | `git-workflow-<version>-linux-amd64.deb` |
| Other Linux, 64-bit | `git-workflow-<version>-linux-x86_64.AppImage` |

`SHA256SUMS.txt` lists the checksum of every file. Check a download with `shasum -a 256 -c SHA256SUMS.txt --ignore-missing` (macOS, Linux) or `Get-FileHash <file>` (Windows PowerShell).

Git must be installed: the app runs your own `git`.

## Installing

- **macOS:** open the `.dmg` and drag **git-workflow** to Applications. The app is not signed with an Apple Developer ID, so the first time, right-click it in Applications and choose **Open**, then **Open** again. If macOS says the app is damaged or still refuses, run `xattr -cr /Applications/git-workflow.app` once in Terminal.
- **Windows:** run the setup `.exe`. The installer is not code-signed, so SmartScreen may warn about an unknown publisher: choose **More info → Run anyway**. It adds Start-menu and desktop shortcuts and an uninstaller.
- **Ubuntu / Debian:** `sudo apt install ./git-workflow-<version>-linux-amd64.deb`. Remove it with `sudo apt remove git-workflow-desktop`.
- **Other Linux:** `chmod +x git-workflow-<version>-linux-x86_64.AppImage` and run it. Some distributions need `libfuse2` for AppImages.

## Your data

Accounts, repositories and groups are kept on your computer in `~/.git-workflow` and the system's app-data folder. The app changes your repositories only when you ask, and asks for confirmation before anything that changes repository state or configuration.

## License

MIT
