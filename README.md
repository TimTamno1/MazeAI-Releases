<div align="center">

<img src="images/icon.png" width="112" alt="Maze AI logo">

# Maze AI

**A coding agent for Windows that works in your own project folder.**<br>
Tell it what you want. It reads your code, makes the changes, runs the tests, and asks before it does anything that matters.

[![Newest version](https://img.shields.io/github/v/release/TimTamno1/MazeAI-Releases?label=newest%20version&color=ec4899)](https://github.com/TimTamno1/MazeAI-Releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/TimTamno1/MazeAI-Releases/Maze-AI-Setup.exe?label=downloads&color=ec4899)](https://github.com/TimTamno1/MazeAI-Releases/releases)
![Windows 11](https://img.shields.io/badge/Windows-11-0ea5e9)

### [⬇ Download for Windows](https://github.com/TimTamno1/MazeAI-Releases/releases/latest/download/Maze-AI-Setup.exe)

[Website](https://mazeai.10plusmedia.com) · [All versions](https://github.com/TimTamno1/MazeAI-Releases/releases) · [Support](mailto:support@10plusmedia.com)

<img src="images/working-on-code.png" width="820" alt="Maze AI adding a function, writing a test, fixing what the test found and running it again, with the task list and changed files beside it">

</div>

## What it does

- **Works on real projects.** Open a folder and it finds its way around, edits files and runs commands there.
- **Checks its own work.** It can run your tests, read what failed and fix it.
- **Shows every change.** Each edit is a clear before and after, with a list of the changed files.
- **Goes back when you want.** Rewind a conversation to an earlier point.
- **Does several things at once.** Start another conversation while the first one is still working.
- **Reads what you give it.** Attach pictures, PDFs and text files to a message.
- **Remembers how you work.** Keep notes about a project in `MAZE.md`, and it starts every conversation with them.
- **Grows with you.** Add skills, subagents, hooks and MCP servers in Settings.

## You stay in charge

By default, Maze AI asks before it changes a file or runs a command. Allow something once or always, or say no.

<img src="images/asks-first.png" width="820" alt="Maze AI showing an edit as a before and after, with the buttons Allow once, Always allow and Deny">

Want to agree on the approach first? In **Plan** mode it looks around, writes a plan and waits for your approval.

<img src="images/plan-first.png" width="820" alt="Maze AI asking whether to go ahead with a three-step plan">

## Install it

1. **[Download the installer](https://github.com/TimTamno1/MazeAI-Releases/releases/latest/download/Maze-AI-Setup.exe)** and open it. It installs for you only, so it doesn't need an administrator.
2. **If Windows says "Windows protected your PC"**, choose **More info**, then **Run anyway**. Windows says this because the installer isn't signed with a certificate yet.
3. **Sign in.** Maze AI opens your browser to do it.
4. **Open a project folder** and type what you want done.

You need Windows 11 (64-bit), an internet connection and a Maze AI account. The download is about 120 MB. You can start on the free plan, and the [website](https://mazeai.10plusmedia.com) shows the others.

## Updates

Maze AI looks for a new version when it starts and every hour after that. It downloads the update in the background and then shows **Update ready, restart to install**. It never restarts by itself.

To look right away, open **Settings** and choose **Check for updates**.

## Questions

<details>
<summary><b>What can I type?</b></summary>
<br>

Anything, in your own words. Some shortcuts:

| Type | To |
| --- | --- |
| `/` | See all commands |
| `@` | Point at a file |
| `#` | Add a line to the project's notes |
| `/plan` | Turn plan mode on or off |
| `/rewind` | Go back to an earlier point |
| `/usage` | See how much of your limits is used |
| `/doctor` | Check that everything works |

</details>

<details>
<summary><b>Does my code leave my computer?</b></summary>
<br>

Your project stays in its folder. To answer you, Maze AI sends your messages and the parts of files and command results it needs to the Maze AI service. The [privacy page](https://mazeai.10plusmedia.com/privacy) has the details.

</details>

<details>
<summary><b>How do I check that my download is the real one?</b></summary>
<br>

Each release lists the installer's SHA-256. In PowerShell, run this and compare the two:

```powershell
Get-FileHash "$HOME\Downloads\Maze-AI-Setup.exe"
```

Updates are checked automatically before they install.

</details>

<details>
<summary><b>How do I uninstall it?</b></summary>
<br>

Open Windows **Settings**, then **Apps**, then **Installed apps**. Find **Maze AI** and choose **Uninstall**. Your settings and conversations stay in `%APPDATA%\Maze AI` and `%USERPROFILE%\.maze` in case you come back. Delete those folders to remove them too.

</details>

<details>
<summary><b>Is there a version for Mac or Linux?</b></summary>
<br>

Not yet.

</details>

## Something wrong?

Type `/doctor` in the app to check your setup, or write to [support@10plusmedia.com](mailto:support@10plusmedia.com). Include your version number, which is at the bottom of **Settings**.

---

<div align="center">
<sub>This repository holds only the installers. © 10+ Studio</sub>
</div>
