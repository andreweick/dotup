# DOTUP Specification - Part 2: CLI Interface & User Flows

## Command-Line Interface

### Basic Usage

```bash
# Interactive TUI (default)
dotup

# Non-interactive with defaults
dotup --yes

# Ephemeral mode for testing
dotup --ephemeral

# Custom repository
dotup --repo-url https://github.com/user/my-dotfiles.git

# Dry run (preview only, no apply)
dotup --dry-run

# Custom source directory
dotup --source-dir ~/my-dotfiles
```

### Complete Flag Reference

```
dotup [flags]

Core Flags:
  --no-tui                     Run in non-interactive mode (no Bubble Tea UI)
  --yes                        Assume yes to all prompts (auto-confirm)
  --dry-run                    Show previews only, do not apply changes
  --ephemeral                  Use temporary directories, keep no traces

Repository:
  --repo-url <url>             Git repository URL
                               Default: https://github.com/andreweick/dotfiles.git
                               Env: DOTUP_REPO_URL

  --source-dir <path>          Where to clone dotfiles repository
                               Default: $HOME/code/dotfiles
                               Env: DOTUP_SOURCE_DIR

  --skip-ssh-upgrade           Keep HTTPS origin even if SSH auth works
                               Default: false

Chezmoi:
  --chezmoi-version <version>  Pin specific chezmoi version
                               Default: <compiled-in constant>
                               Env: DOTUP_CHEZMOI_VERSION

  --chezmoi-path <path>        Use specific chezmoi binary if version matches
                               Default: auto-detect from PATH
                               Env: DOTUP_CHEZMOI_PATH

  --keep-downloaded-chezmoi    Keep cached chezmoi binary after ephemeral run
                               Default: true

Template Data:
  --override-data <json>       JSON object for chezmoi template data
                               Example: '{"machineRole":"workstation","editor":"nvim"}'
                               Env: DOTUP_OVERRIDE_DATA

Logging:
  --log-level <level>          Set logging verbosity
                               Options: debug, info, warn, error
                               Default: info
                               Env: DOTUP_LOG_LEVEL

  --log-file <path>            Override log file location
                               Default: $XDG_STATE_HOME/dotup/bootstrap.log

Help:
  --help                       Show this help message
  --version                    Show version and build info
```

### Environment Variables

All flags can be set via environment variables:

```bash
# Repository configuration
export DOTUP_REPO_URL="https://github.com/user/dotfiles.git"
export DOTUP_SOURCE_DIR="$HOME/dotfiles"

# Operating mode
export DOTUP_MODE="ephemeral"  # or "normal"

# Chezmoi configuration
export DOTUP_CHEZMOI_VERSION="2.47.0"
export DOTUP_CHEZMOI_PATH="/usr/local/bin/chezmoi"

# Template data (JSON string)
export DOTUP_OVERRIDE_DATA='{"machineRole":"server","editor":"vim"}'

# Logging
export DOTUP_LOG_LEVEL="debug"

# Age key (if already available)
export AGE_SECRET_KEY="AGE-SECRET-KEY-1..."

# Then run
dotup --yes
```

### Priority Order

When the same setting is specified in multiple ways:

1. **Highest**: Command-line flags
2. **Medium**: Environment variables
3. **Lowest**: Compiled-in defaults

Example: If `DOTUP_REPO_URL` is set but `--repo-url` is passed, the flag wins.

## User Flows

### Flow 1: First Time Setup (Happy Path)

```
User runs: dotup

┌─────────────────────────────────────────────────────────┐
│                    Welcome to dotup!                     │
│                                                          │
│  Get your dotfiles up in minutes.                       │
│                                                          │
│  Select mode:                                            │
│  ● Normal - Set up this machine (persistent)            │
│  ○ Ephemeral - Temporary setup (no traces)              │
│                                                          │
│  [Normal mode will:]                                     │
│  • Clone to ~/code/dotfiles                             │
│  • Apply to your home directory                         │
│  • Save age keys to ~/.config/age/keys.txt              │
│                                                          │
│                     [Continue] [Quit]                    │
└─────────────────────────────────────────────────────────┘

Press Enter...

┌─────────────────────────────────────────────────────────┐
│                  Repository Setup                        │
│                                                          │
│  Repository URL:                                         │
│  https://github.com/andreweick/dotfiles.git             │
│                                                          │
│  Clone to:                                               │
│  /home/user/code/dotfiles                               │
│                                                          │
│  ⏳ Checking SSH capability...                          │
│  ✅ SSH key authenticated with GitHub                   │
│                                                          │
│  ☑ Upgrade to SSH remote after clone                    │
│  (recommended for easier push access)                   │
│                                                          │
│  ⏳ Cloning repository...                               │
│  [████████████████████░░░] 85% Receiving objects        │
│                                                          │
│                     [Continue] [Back]                    │
└─────────────────────────────────────────────────────────┘

Press Enter...

┌─────────────────────────────────────────────────────────┐
│                    Age Identity                          │
│                                                          │
│  Your dotfiles use age encryption for secrets.          │
│                                                          │
│  Status: No age key found                               │
│                                                          │
│  Please paste your age secret key:                      │
│  (input will be hidden)                                 │
│                                                          │
│  ┌────────────────────────────────────────────────────┐ │
│  │ ••••••••••••••••••••••••••••••••••••••••••••••••••│ │
│  └────────────────────────────────────────────────────┘ │
│                                                          │
│  ☑ Save to ~/.config/age/keys.txt                       │
│  (Will be created with 0600 permissions)                │
│                                                          │
│                     [Continue] [Back]                    │
└─────────────────────────────────────────────────────────┘

Press Enter...

┌─────────────────────────────────────────────────────────┐
│                   Template Data                          │
│                                                          │
│  Customize your dotfiles setup:                         │
│                                                          │
│  Machine Role:    [workstation    ▼]                    │
│  Editor:          [nvim           ▼]                    │
│  Shell:           [zsh            ▼]                    │
│                                                          │
│  Auto-detected:                                          │
│  • OS Family: linux                                     │
│  • Architecture: amd64                                  │
│                                                          │
│  Generated JSON:                                         │
│  {                                                       │
│    "machineRole": "workstation",                        │
│    "editor": "nvim",                                    │
│    "shell": "zsh",                                      │
│    "osFamily": "linux",                                 │
│    "arch": "amd64"                                      │
│  }                                                       │
│                                                          │
│                     [Continue] [Back]                    │
└─────────────────────────────────────────────────────────┘

Press Enter...

┌─────────────────────────────────────────────────────────┐
│                      Preview                             │
│                                                          │
│  [Diff] [Dry Run] [Logs]                                │
│  ─────  ────────  ─────                                 │
│                                                          │
│  Changes that will be applied:                          │
│                                                          │
│  + .zshrc                                               │
│  + .gitconfig                                           │
│  + .config/nvim/init.lua                                │
│  + .config/starship.toml                                │
│  + .ssh/config                                          │
│  ~ .bashrc (modified)                                   │
│                                                          │
│  147 files will be created                              │
│  3 files will be modified                               │
│  0 files will be removed                                │
│                                                          │
│              [Apply Changes] [Back] [Quit]              │
└─────────────────────────────────────────────────────────┘

Press Enter on "Apply Changes"...

┌─────────────────────────────────────────────────────────┐
│                   Applying Changes                       │
│                                                          │
│  ⏳ Running: chezmoi init --apply...                    │
│                                                          │
│  [██████████████████████████] 100%                      │
│                                                          │
│  ✅ Applied 147 files                                   │
│  ✅ Modified 3 files                                    │
│  ✅ Completed in 2.3s                                   │
│                                                          │
│                     [Continue]                           │
└─────────────────────────────────────────────────────────┘

Press Enter...

┌─────────────────────────────────────────────────────────┐
│                   Setup Complete! 🎉                     │
│                                                          │
│  Your dotfiles are now set up!                          │
│                                                          │
│  Summary:                                                │
│  • Repository: ~/code/dotfiles                          │
│  • Applied to: /home/user                               │
│  • Age keys: ~/.config/age/keys.txt (newly created)     │
│                                                          │
│  Security Note:                                          │
│  A new age key file was created. On shared machines,    │
│  consider removing it after setup.                      │
│                                                          │
│  ☐ Remove ~/.config/age/keys.txt now                    │
│                                                          │
│  Next Steps:                                             │
│  • Restart your shell: exec zsh                         │
│  • Update later: chezmoi update                         │
│  • Edit configs: chezmoi edit <file>                    │
│                                                          │
│                        [Done]                            │
└─────────────────────────────────────────────────────────┘
```

### Flow 2: Ephemeral Mode (Testing/Shared Machine)

```
User runs: dotup --ephemeral

┌─────────────────────────────────────────────────────────┐
│                 Ephemeral Mode Warning                   │
│                                                          │
│  You've selected ephemeral mode.                        │
│                                                          │
│  This means:                                             │
│  ⚠️  Repository cloned to temporary directory           │
│  ⚠️  Files applied to temporary directory                │
│  ⚠️  Age key kept in memory only (not saved)            │
│  ⚠️  Everything deleted on exit                          │
│                                                          │
│  Use ephemeral mode for:                                │
│  • Testing dotfiles changes                             │
│  • Shared/public computers                              │
│  • CI/Docker environments                               │
│                                                          │
│  Do NOT use for regular machine setup!                  │
│                                                          │
│               [I Understand] [Switch to Normal]         │
└─────────────────────────────────────────────────────────┘

... (similar flow but with temp paths) ...

┌─────────────────────────────────────────────────────────┐
│              Ephemeral Cleanup Complete                  │
│                                                          │
│  ✅ Removed /tmp/dotup-ab12cd34/                        │
│  ✅ Unset AGE_SECRET_KEY                                │
│  ✅ Cleared ephemeral cache                             │
│                                                          │
│  No traces left on this system.                         │
│                                                          │
│                        [Exit]                            │
└─────────────────────────────────────────────────────────┘
```

### Flow 3: Non-Interactive Mode (CI/Automation)

```bash
# Headless server setup
export DOTUP_REPO_URL="https://github.com/company/server-dotfiles.git"
export DOTUP_OVERRIDE_DATA='{"machineRole":"server","editor":"vim"}'
export AGE_SECRET_KEY="$(cat /secure/age-key.txt)"

dotup --no-tui --yes

# Output:
# [INFO] dotup v0.1.0 starting in non-interactive mode
# [INFO] Cloning https://github.com/company/server-dotfiles.git
# [INFO] Clone completed: /root/code/dotfiles
# [INFO] SSH probe: not authenticated (continuing with HTTPS)
# [INFO] Age key: found in environment
# [INFO] Resolving chezmoi v2.47.0 for linux/amd64
# [INFO] Using cached: /root/.cache/dotup/chezmoi/2.47.0/linux/amd64/chezmoi
# [INFO] Preview: 52 files will be created, 0 modified, 0 removed
# [INFO] Applying changes...
# [INFO] Applied successfully in 1.2s
# [INFO] Setup complete!

echo $?
# 0 (success)
```

### Flow 4: Error Recovery Example

```
┌─────────────────────────────────────────────────────────┐
│                     Error Occurred                       │
│                                                          │
│  ❌ Failed to clone repository                          │
│                                                          │
│  Error: fatal: could not read Username for             │
│  'https://github.com': terminal prompts disabled        │
│                                                          │
│  Possible causes:                                        │
│  • Repository is private and requires authentication    │
│  • Network connectivity issues                          │
│  • Invalid repository URL                               │
│                                                          │
│  Suggestions:                                            │
│  • Check your network connection                        │
│  • Verify the repository URL                            │
│  • For private repos, ensure SSH key is added           │
│                                                          │
│              [Retry] [View Logs] [Change URL] [Quit]    │
└─────────────────────────────────────────────────────────┘
```

## Screen-by-Screen Details

### 1. Welcome & Mode Selection

**Purpose**: Set expectations, choose operating mode

**Inputs**:
- Mode: Normal (radio) | Ephemeral (radio)

**Validations**:
- None required (both modes valid)

**Next**: Repository Setup

---

### 2. Repository Setup

**Purpose**: Clone dotfiles repository, configure git remote

**Inputs**:
- Repository URL (text, pre-filled from flag/env/default)
- Source directory (text, pre-filled)
- Upgrade to SSH (checkbox, enabled if SSH probe succeeds)

**Background Tasks**:
- SSH capability probe: `ssh -o BatchMode=yes -o ConnectTimeout=5 -T git@github.com`
- Git clone: `git clone --depth 1 <url> <dir>`
- Remote upgrade: `git remote set-url origin <ssh-url>`

**Validations**:
- Repository URL is valid git URL
- Source directory parent exists or is creatable
- Clone succeeds

**Error Handling**:
- Clone failure → Retry | Change URL | Quit
- SSH probe timeout → Continue with HTTPS
- Permission denied → Show remediation

**Next**: Age Identity

---

### 3. Age Identity

**Purpose**: Obtain age secret key for decrypting secrets

**Inputs**:
- Age secret key (secure text, no-echo)
- Save to file (checkbox, checked by default in Normal mode)

**Detection Priority**:
1. Check `$AGE_SECRET_KEY` → Skip this screen if found
2. Check `~/.config/age/keys.txt` → Skip if found
3. Prompt for paste

**Validations**:
- Key format: starts with `AGE-SECRET-KEY-1`
- Decryption test: try to decrypt a known encrypted file from repo

**File Creation** (if "Save to file" checked):
- Create `~/.config/age` with 0700
- Write `keys.txt` with 0600
- Single key per line

**Ephemeral Mode**:
- Checkbox disabled (forced to memory only)
- Set `$AGE_SECRET_KEY` in subprocess environment

**Error Handling**:
- Invalid format → Show example format
- Decryption test fails → Key may be wrong, retry?
- File write fails → Show permissions issue

**Next**: Template Data

---

### 4. Template Data Form

**Purpose**: Collect variables for chezmoi templates

**Inputs** (dropdowns/text):
- Machine Role: workstation | server | laptop | desktop
- Editor: nvim | vim | emacs | code
- Shell: zsh | bash | fish

**Auto-Detected** (read-only):
- OS Family: darwin | linux
- Architecture: amd64 | arm64

**JSON Preview**:
- Live-updated as user edits
- Validated JSON syntax
- Merged with `--override-data` if provided

**Validations**:
- All required fields filled
- Valid JSON output

**Override Behavior**:
- If `--override-data` provided, show it read-only
- Else show interactive form

**Next**: Preview

---

### 5. Preview (Tabbed View)

**Purpose**: Show changes before applying

**Tabs**:

**Tab 1: Diff**
- Command: `chezmoi diff --no-tty --source <src> --destination <dst>`
- Display: Syntax-highlighted diff
- Scrollable viewport

**Tab 2: Dry Run**
- Command: `chezmoi apply --dry-run --no-tty --source <src> --destination <dst>`
- Display: File-by-file change list
- Summary: X created, Y modified, Z removed

**Tab 3: Logs**
- Display: Real-time log output from all operations
- Scrollable, auto-scroll to bottom
- Color-coded by level

**Actions**:
- Apply Changes (primary)
- Back (return to template data)
- Quit (abandon setup)

**Warnings**:
- If > 100 files modified: "Large change set, please review carefully"
- If any deletions: "⚠️ Files will be deleted, confirm you have backups"

**Next**: Apply

---

### 6. Apply & Progress

**Purpose**: Execute chezmoi apply with real-time feedback

**Display**:
- Current command being run
- Progress bar (if determinable)
- Live output stream
- Elapsed time

**Commands**:

**First Run**:
```bash
chezmoi init --apply --no-tty \
  --source "$SOURCE_DIR" \
  --destination "$DEST_DIR" \
  --override-data "$JSON"
```

**Subsequent Runs**:
```bash
chezmoi apply --no-tty \
  --source "$SOURCE_DIR" \
  --destination "$DEST_DIR"
```

**Error Handling**:
- Non-zero exit → Show command, exit code, last 20 lines
- Timeout (>5min) → Offer to continue waiting or abort
- Partial failure → Show which files failed

**Next**: Complete

---

### 7. Post-Apply Summary & Cleanup

**Purpose**: Confirm success, offer cleanup, show next steps

**Display**:
- ✅ Success message
- Summary stats (files created/modified)
- Time taken
- Locations (repo, destination, keys file)

**Cleanup Options**:

**If age keys file was newly created**:
- [ ] Remove ~/.config/age/keys.txt
- Rationale: "On shared machines, consider removing for security"

**If Ephemeral mode**:
- Auto-cleanup temp directories
- Unset `$AGE_SECRET_KEY`
- Show what was cleaned

**Next Steps** (informational):
- Restart shell: `exec zsh`
- Update later: `chezmoi update`
- Edit configs: `chezmoi edit <file>`

**Exit**: Done

---

## Keyboard Navigation

All TUI screens support:
- `Tab` / `Shift+Tab`: Navigate between fields
- `Enter`: Confirm / Next
- `Esc`: Back / Cancel
- `Ctrl+C`: Quit (with confirmation)
- `Arrow keys`: Navigate dropdowns/lists
- `Space`: Toggle checkboxes

---

**Next**: [Part 3: Technical Implementation](DOTUP-SPEC-PART3.md)
