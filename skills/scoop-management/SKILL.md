---
name: scoop-management
description: Use when installing or managing software on Windows, setting up a development environment, or needing portable app installations without admin privileges
---

# Scoop

## Overview

Command-line package manager for Windows. Installs software to user directories (`$HOME/scoop`) without admin prompts, silent background installations, clean PATH management, and automatic dependency handling.

**Core principle:** Linux-like package management on Windows — `apt-get` or `brew` equivalent.

## When to Use

- Installing dev tools (git, python, nodejs, vscode) on Windows
- Setting up a new Windows development environment
- Need portable software without `Program Files` pollution
- Want clean uninstalls without registry leftovers
- Managing multiple versions of the same tool

**Skip when:**
- On macOS or Linux (use Homebrew or apt instead)
- Installing complex software requiring GUI wizards
- Need system-wide installation (Scoop is user-level by default)

## Install Scoop

```powershell
# Set execution policy (one-time)
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser -Force

# Install
irm get.scoop.sh | iex
```

**China mirror:**
```powershell
irm https://ghproxy.com/raw.githubusercontent.com/ScoopInstaller/Install/master/install.ps1 | iex
```

**Custom directory:**
```powershell
irm get.scoop.sh -outfile 'install.ps1'
.\install.ps1 -ScoopDir 'D:\Scoop' -ScoopGlobalDir 'D:\ScoopGlobal'
```

## Essential Commands

| Command | Description |
|---------|-------------|
| `scoop install <pkg>` | Install package |
| `scoop uninstall <pkg>` | Remove package |
| `scoop update` | Update Scoop itself and manifests |
| `scoop update <pkg>` | Update specific package |
| `scoop list` | List installed packages |
| `scoop search <keyword>` | Search for packages |
| `scoop info <pkg>` | Show package details |
| `scoop status` | Check outdated packages |
| `scoop cleanup *` | Remove old versions |
| `scoop cache rm` | Clear download cache |

## Buckets

Scoop uses buckets (repositories of package manifests):

```powershell
# Add common buckets
scoop bucket add extras      # GUI apps (Chrome, VLC)
scoop bucket add versions    # Historical versions
scoop bucket add java        # JDK/JRE
scoop bucket add nerd-fonts  # Coding fonts

# List installed
scoop bucket list

# See available community buckets
scoop bucket known
```

## Common Workflows

### Setup dev environment
```powershell
scoop install git 7zip vscode python nodejs pnpm
```

### Search and install
```powershell
scoop search python
scoop install python
```

### Version switching
```powershell
# Install specific version (requires versions bucket)
scoop install python@3.10

# Switch between installed versions
scoop reset python310
scoop reset python311
```

### Prevent auto-update
```powershell
scoop hold <pkg>
scoop unhold <pkg>
```

### Backup and restore
```powershell
scoop export > scoopfile.json    # Backup
scoop import scoopfile.json      # Restore
```

## Advanced Config

```powershell
# Proxy
scoop config proxy 127.0.0.1:7890

# Faster downloads with aria2
scoop install aria2
scoop config aria2-enabled true

# Custom path via env vars
$env:SCOOP='D:\Scoop'
[Environment]::SetEnvironmentVariable('SCOOP', $env:SCOOP, 'User')
```

## Quick Reference

| Task | Command |
|------|---------|
| Install | `scoop install <pkg>` |
| Update all | `scoop update; scoop update *` |
| Clean old versions | `scoop cleanup *` |
| Find app | `scoop search <keyword>` |
| Show details | `scoop info <pkg>` |
| Add bucket | `scoop bucket add <name>` |
| Backup | `scoop export > file.json` |
| Restore | `scoop import file.json` |

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| `scoop install` fails | Check execution policy: `Get-ExecutionPolicy` |
| Package not found | Add bucket: `scoop bucket add extras` |
| Old version conflicts | `scoop cleanup *` then reinstall |
| Slow downloads | Enable aria2 or set proxy |
| Global install | Use `-g` flag (requires admin) |

## Resources

- [Scoop homepage](https://scoop.sh)
- [Main bucket repo](https://github.com/ScoopInstaller/Scoop)
- [Extras bucket](https://github.com/ScoopInstaller/Extras)
