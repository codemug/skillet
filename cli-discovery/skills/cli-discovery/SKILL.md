---
name: cli-discovery
description: Discover the right CLI command for any use case, learn how to use it, and install missing tools using the native package manager. Use this skill whenever you need to find a terminal command for a task, don't know what command to use, encounter a "command not found" error, or need to install a CLI tool. Triggers on: "find a command for", "how do I do X in terminal", "what command should I use", "command not found", "install a tool for", "is there a CLI for", or any situation where the right terminal tool for a job is unknown.
---

# CLI Command Discovery

Use this skill to systematically find, learn, and install the right CLI tool for any given task. The process has three phases: **discover**, **learn**, and **install**.

---

## Phase 1: Discover

Start by searching what's already available on the system. Try these in order, stopping when you have strong candidates.

> **PowerShell note:** `apropos`, `whatis`, and `compgen` are Unix/bash tools. PowerShell equivalents are listed inline where they differ.

### 1a. Semantic search with `apropos` / `Get-Help`

`apropos` searches man page names and short descriptions using keywords. It's the best starting point because it maps intent to command names.

```bash
apropos <keyword>
# Example: apropos compress
# Example: apropos "network monitor"
```

```powershell
# PowerShell equivalent
Get-Help *<keyword>*
# Example: Get-Help *compress*
# Or search by verb/noun pattern
Get-Command -Verb <Verb>        # e.g. Get-Command -Verb Compress
Get-Command -Noun <Noun>        # e.g. Get-Command -Noun Archive
```

Try multiple keywords if the first returns nothing or too much. Narrow or broaden as needed.

### 1b. One-line descriptions with `whatis` / `Get-Command`

Once you have candidate names from `apropos`, confirm what each does:

```bash
whatis <command>
# Example: whatis tar
# Example: whatis gzip
```

```powershell
# PowerShell equivalent
(Get-Command <cmdlet>).CommandType
Get-Help <cmdlet> -Online   # opens full docs in browser
```

### 1c. Scan all available commands with `compgen` / `Get-Command`

`compgen -c` lists every command in the current shell's PATH. Grep it with relevant terms to surface commands that `apropos` might miss (scripts, aliases, vendor tools):

```bash
compgen -c | grep -i <keyword>
# Example: compgen -c | grep -i zip
```

```powershell
# PowerShell equivalent — lists all commands, filter by name pattern
Get-Command *<keyword>*
# Example: Get-Command *zip*
```

### 1d. Confirm a command exists and find its type

Before using a command, verify it's available and understand its nature (binary, alias, shell builtin, function):

```bash
type <command>       # preferred: shows type and location
which <command>      # path only, skips builtins
command -v <command> # POSIX-portable existence check
```

```powershell
# PowerShell equivalent
Get-Command <command> -ErrorAction SilentlyContinue
```

If the command is not found, proceed to Phase 3.

---

## Phase 2: Learn

Once you have a working command, understand it well enough to use it correctly. Use the fastest available resource first.

### 2a. Check for `tldr` (concise examples)

`tldr` gives practical, example-driven summaries. It's faster and more task-oriented than full man pages.

```bash
# Check if tldr is available
command -v tldr

# If available, use it
tldr <command>
```

```powershell
# PowerShell: tldr is available as a module on some systems
Get-Command tldr -ErrorAction SilentlyContinue
tldr <command>   # if available
```

If `tldr` is not installed, skip it — don't install it just to learn another command. Fall through to `man` / `Get-Help`.

### 2b. Read the man page / Get-Help

`man` is the authoritative reference on Unix/macOS. For learning a command, focus on:
- **SYNOPSIS** — the calling convention and flags
- **DESCRIPTION** — what it actually does
- **EXAMPLES** — concrete usage (not always present but invaluable when it is)
- **OPTIONS** — flag reference

```bash
man <command>
```

```powershell
# PowerShell equivalent
Get-Help <cmdlet>            # summary
Get-Help <cmdlet> -Full      # full reference (equivalent of man)
Get-Help <cmdlet> -Examples  # examples only — most useful for quick learning
```

### 2c. Quick inline help

For a fast flag overview without opening a pager:

```bash
<command> --help
<command> -h       # some tools use -h instead
```

```powershell
# PowerShell cmdlets don't use --help; use Get-Help instead
# For external executables installed on Windows:
<command> --help
<command> /?       # common Windows convention
```

This is best for confirming a specific flag rather than learning from scratch.

---

## Phase 3: Install

If the command is not found, locate the right package using the system's native package manager.

### 3a. Detect the OS and package manager

**On Unix-like systems (Linux, macOS, FreeBSD):**

```bash
uname -s
```

| `uname -s` output | OS |
|-------------------|----|
| `Darwin` | macOS |
| `Linux` | Linux (need distro detection) |
| `FreeBSD` | FreeBSD |

For Linux, detect the distro:

```bash
# Preferred: machine-readable
cat /etc/os-release

# Fallback
lsb_release -si 2>/dev/null
```

Map the distro `ID` or `ID_LIKE` field from `/etc/os-release` to a package manager:

| Distro | Package manager |
|--------|----------------|
| `ubuntu`, `debian`, `linuxmint`, `pop`, `elementary` | `apt` |
| `fedora`, `rhel`, `centos`, `rocky`, `alma` | `dnf` (or `yum` on older systems) |
| `arch`, `manjaro`, `endeavouros` | `pacman` |
| `opensuse`, `sles` | `zypper` |
| `alpine` | `apk` |
| FreeBSD | `pkg` |

If `ID_LIKE` is set, prefer it over `ID` for mapping (e.g., a distro with `ID_LIKE=debian` uses `apt`).

**On Windows (PowerShell):**

`uname` is not available. Detect the environment using:

```powershell
# PowerShell 6+ (cross-platform)
$IsWindows

# Fallback for Windows PowerShell 5.x
$env:OS   # returns "Windows_NT" on Windows
```

---

### 3b. macOS: find the available package manager

Homebrew (`brew`) is the most common package manager on macOS but is **not pre-installed** — it must be installed separately. MacPorts (`port`) is a less common alternative. Neither is guaranteed to be present.

Check what's available:

```bash
command -v brew   # Homebrew
command -v port   # MacPorts
```

| Situation | Action |
|-----------|--------|
| `brew` found | Use Homebrew (see 3c) |
| `port` found, no `brew` | Use MacPorts (see 3c) |
| Neither found | Install Homebrew first (see below) |

**Installing Homebrew** (requires internet + user confirmation before running):

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/homebrew/install/HEAD/install.sh)"
```

After installation, follow any printed instructions to add `brew` to your PATH (especially on Apple Silicon Macs).

---

### 3c. Search for the package

Use the appropriate search command to find the package that provides the tool:

```bash
# macOS — Homebrew
brew search <tool-name>

# macOS — MacPorts
port search <tool-name>

# Debian/Ubuntu
apt search <tool-name>

# Fedora/RHEL
dnf search <tool-name>

# Arch
pacman -Ss <tool-name>

# openSUSE
zypper search <tool-name>

# Alpine
apk search <tool-name>

# FreeBSD
pkg search <tool-name>
```

```powershell
# Windows — winget (built-in on Windows 10/11)
winget search <tool-name>

# Windows — Chocolatey (if installed)
choco search <tool-name>

# Windows — Scoop (if installed)
scoop search <tool-name>
```

On Windows, check which package manager is available before searching:

```powershell
Get-Command winget -ErrorAction SilentlyContinue
Get-Command choco  -ErrorAction SilentlyContinue
Get-Command scoop  -ErrorAction SilentlyContinue
```

Prefer `winget` if available — it's the built-in option. Fall back to `choco` or `scoop` if installed.

Search by the tool name, not the use case. If unsure of the package name, try the command name directly first — packages are often named after the command they provide.

---

### 3d. Install the package

Once you've identified the right package:

```bash
# macOS — Homebrew
brew install <package>

# macOS — MacPorts
sudo port install <package>

# Debian/Ubuntu
sudo apt install <package>

# Fedora/RHEL
sudo dnf install <package>

# Arch
sudo pacman -S <package>

# openSUSE
sudo zypper install <package>

# Alpine
sudo apk add <package>

# FreeBSD
sudo pkg install <package>
```

```powershell
# Windows — winget
winget install <package>

# Windows — Chocolatey
choco install <package>

# Windows — Scoop
scoop install <package>
```

After installation, confirm the command is now available:

```bash
command -v <command>    # Unix/macOS
```
```powershell
Get-Command <command>   # Windows PowerShell
```

Then return to Phase 2 to learn it.

---

## Decision Flow

```
Given a use case:

  Unix/macOS/FreeBSD (bash/zsh):
    1. apropos <keywords>              → get candidate command names
    2. whatis / compgen -c | grep      → narrow down and confirm
    3. type <command>                  → is it installed?
       ├── YES → Phase 2 (learn it)
       └── NO  → Phase 3:
                   uname -s → Darwin?
                     → command -v brew → found? use brew
                     → command -v port → found? use MacPorts
                     → neither? install Homebrew first
                   uname -s → Linux?
                     → read /etc/os-release → map distro → package manager
                   uname -s → FreeBSD?
                     → pkg search → install → Phase 2

  Windows PowerShell:
    1. Get-Help *<keyword>* / Get-Command *<keyword>*  → candidates
    2. Get-Command <name> -ErrorAction SilentlyContinue → is it installed?
       ├── YES → Phase 2 (Get-Help -Examples)
       └── NO  → Phase 3:
                   Get-Command winget? → use winget search/install
                   Get-Command choco?  → use choco search/install
                   Get-Command scoop?  → use scoop search/install
                   None found? → prompt user to install winget or Chocolatey
```

---

## Tips

- **Combine keywords in `apropos`**: `apropos "disk usage"` works better than `apropos disk`.
- **`apropos` returns nothing?** Run `sudo mandb` (Linux) or `sudo makewhatis` (macOS) to rebuild the man page index.
- **Multiple candidates?** Pick the most commonly used one (often the shortest name or the one in `/usr/bin` rather than `/usr/local/bin`).
- **Package search returns too many results?** Narrow by appending `-cli` or `-tools` to the search term, or filter with `grep` (Unix) / `Select-String` (PowerShell).
- **macOS with no package manager:** Always ask for user confirmation before running the Homebrew install script — it requires sudo and an internet connection.
- **Windows: no package manager found?** `winget` ships with Windows 10 (1709+) and Windows 11 via the "App Installer" from the Microsoft Store. If it's missing, that's the first thing to install.
