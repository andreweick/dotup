# DOTUP Specification - Part 1: Overview & Architecture

## Project Identity

**Name**: `dotup`
**Tagline**: "Get your dots up in minutes"
**Bundle Identifier**: `com.eick.dotup`
**Binary Name**: `dotup`
**macOS App Bundle**: `DotUp.app`

## Mission

A polished, secure, reproducible first-run bootstrapper that makes setting up a new machine with your dotfiles effortless. Built with Go and Bubble Tea for a beautiful TUI experience.

## Core Principles

1. **Deterministic**: Pin chezmoi version, verify checksums, reproducible builds
2. **Minimal Dependencies**: Requires only git; ssh optional; no external age binary needed
3. **Safe by Default**: Preview before apply, clear prompts, explicit consent
4. **TUI-First**: Beautiful Bubble Tea interface with `--no-tui` fallback for CI
5. **Security-Focused**: Never log secrets, proper file permissions, encrypted storage
6. **Long Options**: Use `--verbose` not `-v` for clarity and self-documentation

## Target Platforms

### Primary
- **macOS**: darwin/arm64 (Apple Silicon), darwin/amd64 (Intel)
- **Linux**: linux/amd64, linux/arm64 (Raspberry Pi 64-bit)

### Distribution Formats
- **macOS**: Signed & notarized DMG with app bundle
- **Linux**: Signed tar.gz archives with cosign signatures
- **All**: Checksums file for verification

## High-Level Flow

```
┌─────────────────────────────────────────────────────────┐
│ 1. DETECT                                               │
│    - OS/arch/TTY capabilities                          │
│    - Existing tools (git, ssh-agent, chezmoi)         │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│ 2. MODE SELECTION                                       │
│    - Normal: persistent setup                          │
│    - Ephemeral: temporary, no traces                   │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│ 3. REPOSITORY SETUP                                     │
│    - Clone to ~/code/dotfiles (create if missing)      │
│    - HTTPS first, probe SSH capability                 │
│    - Offer upgrade to SSH if authenticated             │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│ 4. AGE IDENTITY                                         │
│    - Detect existing (~/.config/age/keys.txt or env)  │
│    - Secure paste with no-echo input                   │
│    - Normal: save to keys.txt (0600)                   │
│    - Ephemeral: memory only                            │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│ 5. TEMPLATE DATA                                        │
│    - Form: machineRole, editor, shell                  │
│    - Auto-detect: osFamily, arch                       │
│    - Validate JSON for --override-data                 │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│ 6. RESOLVE CHEZMOI                                      │
│    - Check PATH version vs pinned version              │
│    - Download if mismatch: verify sha256               │
│    - Cache: ~/.cache/dotup/chezmoi/<ver>/<os>/<arch>/  │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│ 7. PREVIEW                                              │
│    - Tab 1: chezmoi diff                               │
│    - Tab 2: chezmoi apply --dry-run                    │
│    - Tab 3: operation logs                             │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│ 8. APPLY                                                │
│    - First time: chezmoi init --apply                  │
│    - Subsequent: chezmoi apply                         │
│    - Real-time progress indicator                      │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│ 9. POST-APPLY CLEANUP                                   │
│    - Offer to remove newly created keys file           │
│    - Ephemeral: wipe temp dir, unset env vars          │
│    - Show summary and next steps                       │
└─────────────────────────────────────────────────────────┘
```

## Architecture

### Directory Structure

```
dotup/
├── cmd/
│   └── dotup/
│       └── main.go                 # Entry point, CLI setup
├── internal/
│   ├── ui/                         # Bubble Tea TUI
│   │   ├── welcome.go              # Welcome & mode selection
│   │   ├── repo.go                 # Repository clone/setup
│   │   ├── ssh.go                  # SSH capability screen
│   │   ├── age.go                  # Age identity management
│   │   ├── template.go             # Template data form
│   │   ├── preview.go              # Diff/dry-run tabs
│   │   ├── apply.go                # Apply confirmation & progress
│   │   ├── complete.go             # Post-apply summary
│   │   └── common.go               # Shared styles/components
│   ├── run/                        # Orchestration
│   │   ├── orchestrator.go         # Main state machine
│   │   ├── state.go                # Shared state struct
│   │   └── notui.go                # Non-interactive flow
│   ├── host/                       # System detection
│   │   ├── detect.go               # OS/arch/TTY detection
│   │   ├── dirs.go                 # XDG paths, directory creation
│   │   └── perms.go                # File permission helpers
│   ├── gitwrap/                    # Git operations
│   │   ├── clone.go                # Clone repository
│   │   ├── ssh.go                  # SSH capability probe
│   │   └── remote.go               # Update remote URL
│   ├── agekeys/                    # Age key management
│   │   ├── detect.go               # Find existing keys
│   │   ├── input.go                # Secure paste (no-echo)
│   │   ├── save.go                 # Write keys.txt with 0600
│   │   └── cleanup.go              # Remove keys file
│   ├── chez/                       # Chezmoi operations
│   │   ├── version.go              # Version constants & map
│   │   ├── resolve.go              # Find or download chezmoi
│   │   ├── download.go             # Download & verify checksums
│   │   ├── cache.go                # Cache management
│   │   └── run.go                  # Execute chezmoi commands
│   ├── logx/                       # Structured logging
│   │   ├── logger.go               # Main logger setup
│   │   ├── redact.go               # Secret redaction
│   │   └── file.go                 # Log file rotation
│   └── util/                       # Utilities
│       ├── json.go                 # JSON validation
│       └── exec.go                 # Command execution helpers
├── packaging/
│   └── macos/
│       ├── Info.plist              # macOS app bundle metadata
│       ├── icon.icns               # Application icon
│       └── dmg_background.png      # DMG installer background
├── .goreleaser.yaml                # GoReleaser Pro config
├── .github/
│   └── workflows/
│       └── release.yaml            # CI/CD for releases
├── go.mod
├── go.sum
├── README.md
├── LICENSE
└── SECURITY.md
```

### Key Components

#### 1. UI Layer (`internal/ui`)
- **Bubble Tea Models**: Each screen is a self-contained model
- **State Transitions**: Models return next screen to orchestrator
- **Shared Styles**: Consistent lipgloss styling across screens
- **Validation**: Inline validation with helpful error messages

#### 2. Orchestration (`internal/run`)
- **State Machine**: Manages flow between screens
- **Shared State**: Context passed between all screens
- **Non-TUI Mode**: Alternative code path for `--no-tui`
- **Error Recovery**: Graceful handling with retry options

#### 3. System Interface (`internal/host`)
- **Platform Detection**: GOOS, GOARCH, TTY capabilities
- **XDG Compliance**: Respect XDG_CONFIG_HOME, XDG_CACHE_HOME, XDG_STATE_HOME
- **Directory Creation**: Ensure parent directories exist with correct perms
- **Permission Helpers**: Cross-platform chmod wrappers

#### 4. Git Operations (`internal/gitwrap`)
- **Clone Strategy**: HTTPS first for maximum compatibility
- **SSH Probing**: Test `ssh -T git@github.com` to detect authentication
- **Remote Upgrade**: Convert HTTPS → SSH URL if authenticated
- **Error Context**: Clear error messages with remediation steps

#### 5. Age Key Management (`internal/agekeys`)
- **Detection Priority**:
  1. `$AGE_SECRET_KEY` environment variable
  2. `~/.config/age/keys.txt` file
  3. Prompt for secure paste
- **Secure Input**: Terminal raw mode, no echo, no history
- **File Creation**: Ensure `~/.config/age` dir with proper perms
- **Cleanup**: Offer removal on shared machines

#### 6. Chezmoi Management (`internal/chez`)
- **Version Pinning**: Embedded constant for reproducibility
- **Checksum Map**: Embedded sha256 for each OS/arch
- **Download Strategy**: Official GitHub releases
- **Cache Location**: `~/.cache/dotup/chezmoi/<version>/<os>/<arch>/chezmoi`
- **Invocation**: Always use `--no-tty` to prevent hangs

#### 7. Logging (`internal/logx`)
- **Structured Logs**: JSON-formatted for parsing
- **Secret Redaction**: Automatically redact AGE_SECRET_KEY patterns
- **File Location**: `$XDG_STATE_HOME/dotup/bootstrap.log`
- **Rotation**: Keep last 3 files, 1MB max each
- **Levels**: debug, info, warn, error

## Operating Modes

### Normal Mode (Default)
- **Purpose**: Regular machine setup, persistent configuration
- **Characteristics**:
  - Clone to `~/code/dotfiles`
  - Apply to `$HOME`
  - Save age keys to `~/.config/age/keys.txt`
  - Keep chezmoi cache
  - Write logs to standard location
- **Use Case**: Personal machines, primary workstations

### Ephemeral Mode (`--ephemeral`)
- **Purpose**: Temporary environments, testing, shared machines
- **Characteristics**:
  - Clone to temp directory
  - Apply to temp directory
  - Age key in memory only (`$AGE_SECRET_KEY`)
  - Optional: remove downloaded chezmoi after
  - Clear warning about temporary nature
- **Use Case**: Docker containers, CI, public/shared computers

## Success Criteria

A successful `dotup` run means:
1. ✅ Repository cloned and accessible
2. ✅ Age keys available and working (decryption succeeds)
3. ✅ Chezmoi binary resolved and correct version
4. ✅ Preview shown and user confirmed
5. ✅ All files applied without errors
6. ✅ Cleanup completed (if requested)
7. ✅ No secrets logged or leaked
8. ✅ User knows what to do next

## Non-Goals

What `dotup` explicitly does NOT do:
- ❌ Install system packages (that's for your dotfiles' scripts)
- ❌ Modify system settings beyond dotfiles
- ❌ Manage multiple dotfiles repositories
- ❌ Replace chezmoi (it orchestrates chezmoi)
- ❌ Provide a daemon or background service
- ❌ Auto-update itself (user-initiated updates only)

---

**Next**: [Part 2: CLI Interface & User Flows](DOTUP-SPEC-PART2.md)
