# DOTUP Quick Start Implementation Guide

This guide will help you bootstrap the `dotup` project and start implementing.

## Step 1: Create New Repository

```bash
# Create new repository on GitHub
# Name: dotup
# Description: Bootstrap your dotfiles with ease
# Public/Private: Public (recommended)
# License: MIT

# Clone locally
git clone https://github.com/andreweick/dotup.git
cd dotup
```

## Step 2: Initialize Go Module

```bash
# Initialize Go module
go mod init github.com/andreweick/dotup

# Add initial dependencies
go get github.com/charmbracelet/bubbletea@v0.25.0
go get github.com/charmbracelet/bubbles@v0.18.0
go get github.com/charmbracelet/lipgloss@v0.9.1
go get github.com/spf13/cobra@v1.8.0
go get github.com/spf13/viper@v1.18.2
go get go.uber.org/zap@v1.26.0
go get filippo.io/age@v1.1.1
go get github.com/muesli/termenv@v0.15.2
go get golang.org/x/term@latest
```

## Step 3: Create Directory Structure

```bash
# Create main directories
mkdir -p cmd/dotup
mkdir -p internal/{ui,run,host,gitwrap,agekeys,chez,logx,util}
mkdir -p packaging/macos
mkdir -p .github/workflows

# Create initial files
touch cmd/dotup/main.go
touch internal/run/{orchestrator,state,notui}.go
touch internal/host/{detect,dirs,perms}.go
touch internal/gitwrap/{clone,ssh,remote}.go
touch internal/agekeys/{detect,input,save,cleanup}.go
touch internal/chez/{version,resolve,download,cache,run}.go
touch internal/logx/{logger,redact,file}.go
touch internal/util/{json,exec}.go
touch internal/ui/{program,welcome,repo,age,template,preview,apply,complete,common}.go

# Documentation
touch README.md
touch SECURITY.md
touch LICENSE
touch CHANGELOG.md

# Configuration
touch .goreleaser.yaml
touch .github/workflows/release.yaml
touch .gitignore
```

## Step 4: Create .gitignore

```bash
cat > .gitignore <<'EOF'
# Binaries
dotup
*.exe
*.dll
*.so
*.dylib

# Test files
*.test
*.out

# Go workspace
go.work
go.work.sum

# IDE
.vscode/
.idea/
*.swp
*.swo
*~

# Build artifacts
dist/
*.tar.gz
*.zip

# macOS
.DS_Store

# Logs
*.log

# Temporary files
tmp/
temp/
EOF
```

## Step 5: Implement main.go (Entry Point)

```bash
cat > cmd/dotup/main.go <<'EOF'
package main

import (
    "context"
    "fmt"
    "os"

    "github.com/andreweick/dotup/internal/run"
    "github.com/spf13/cobra"
)

var (
    version = "dev"
    commit  = "none"
    date    = "unknown"
)

func main() {
    if err := rootCmd.Execute(); err != nil {
        os.Exit(1)
    }
}

var rootCmd = &cobra.Command{
    Use:   "dotup",
    Short: "Bootstrap your dotfiles with ease",
    Long: `dotup is a TUI application that helps you set up your dotfiles
managed by chezmoi. It provides a beautiful interactive experience with
secure age key management and automatic SSH detection.`,
    Version: fmt.Sprintf("%s (commit: %s, built: %s)", version, commit, date),
    RunE: func(cmd *cobra.Command, args []string) error {
        ctx := context.Background()
        return run.Execute(ctx)
    },
}

func init() {
    // Core flags
    rootCmd.Flags().Bool("no-tui", false, "run in non-interactive mode")
    rootCmd.Flags().BoolP("yes", "y", false, "assume yes to all prompts")
    rootCmd.Flags().Bool("dry-run", false, "preview only, do not apply")
    rootCmd.Flags().Bool("ephemeral", false, "use temporary directories")

    // Repository
    rootCmd.Flags().String("repo-url", "https://github.com/andreweick/dotfiles.git", "git repository URL")
    rootCmd.Flags().String("source-dir", "", "where to clone dotfiles (default: $HOME/code/dotfiles)")
    rootCmd.Flags().Bool("skip-ssh-upgrade", false, "keep HTTPS even if SSH works")

    // Chezmoi
    rootCmd.Flags().String("chezmoi-version", "", "pin specific chezmoi version")
    rootCmd.Flags().String("chezmoi-path", "", "use specific chezmoi binary")
    rootCmd.Flags().Bool("keep-downloaded-chezmoi", true, "keep cached chezmoi binary")

    // Template data
    rootCmd.Flags().String("override-data", "", "JSON for chezmoi template data")

    // Logging
    rootCmd.Flags().String("log-level", "info", "log level (debug|info|warn|error)")
    rootCmd.Flags().String("log-file", "", "override log file location")
}
EOF
```

## Step 6: Implement State (Shared Context)

```bash
cat > internal/run/state.go <<'EOF'
package run

type State struct {
    // Configuration
    Mode           Mode
    RepoURL        string
    SourceDir      string
    DestDir        string
    ChezmoiPath    string
    ChezmoiVersion string
    OverrideData   map[string]interface{}

    // Runtime state
    SSHCapable      bool
    UpgradeToSSH    bool
    AgeKeySource    string
    AgeKey          string
    NewlyCreatedKey bool
    TemplateData    map[string]string

    // Results
    DiffOutput    string
    DryRunOutput  string
    ApplyOutput   string
    FilesCreated  int
    FilesModified int
    FilesRemoved  int
}

type Mode int

const (
    ModeNormal Mode = iota
    ModeEphemeral
)

func (m Mode) String() string {
    if m == ModeNormal {
        return "normal"
    }
    return "ephemeral"
}
EOF
```

## Step 7: Implement Orchestrator (Skeleton)

```bash
cat > internal/run/orchestrator.go <<'EOF'
package run

import (
    "context"
    "fmt"

    "github.com/andreweick/dotup/internal/ui"
    "github.com/spf13/viper"
)

func Execute(ctx context.Context) error {
    // Load configuration
    state := &State{
        RepoURL: viper.GetString("repo-url"),
        // ... other config
    }

    // Detect no-tui mode
    if viper.GetBool("no-tui") {
        return runNoTUI(ctx, state)
    }

    // Run TUI
    return ui.Run(ctx, state)
}

func runNoTUI(ctx context.Context, state *State) error {
    fmt.Println("Running in non-interactive mode...")
    // TODO: Implement non-interactive flow
    return fmt.Errorf("not implemented yet")
}
EOF
```

## Step 8: Implement Minimal TUI (Proof of Concept)

```bash
cat > internal/ui/program.go <<'EOF'
package ui

import (
    "context"

    tea "github.com/charmbracelet/bubbletea"
    "github.com/andreweick/dotup/internal/run"
)

func Run(ctx context.Context, state *run.State) error {
    m := &model{
        ctx:   ctx,
        state: state,
    }

    p := tea.NewProgram(m)
    _, err := p.Run()
    return err
}

type model struct {
    ctx   context.Context
    state *run.State
}

func (m *model) Init() tea.Cmd {
    return nil
}

func (m *model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    switch msg := msg.(type) {
    case tea.KeyMsg:
        if msg.String() == "q" || msg.String() == "ctrl+c" {
            return m, tea.Quit
        }
    }
    return m, nil
}

func (m *model) View() string {
    return "Welcome to dotup!\n\nPress 'q' to quit.\n"
}
EOF
```

## Step 9: Test Initial Build

```bash
# Build
go build -o dotup ./cmd/dotup

# Test
./dotup --help

# Expected output:
# dotup is a TUI application that helps you set up your dotfiles
# ...

# Test TUI
./dotup

# Should show: "Welcome to dotup! Press 'q' to quit."
```

## Step 10: Set Up Version Variables

```bash
# Build with version info
go build -ldflags "\
  -X main.version=0.1.0-dev \
  -X main.commit=$(git rev-parse --short HEAD) \
  -X main.date=$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  -o dotup ./cmd/dotup

# Test version
./dotup --version
```

## Step 11: Create Initial README.md

```bash
cat > README.md <<'EOF'
# dotup

Bootstrap your dotfiles with ease.

## Features

- 🎨 Beautiful TUI with Bubble Tea
- 🔒 Secure age key management
- 🔄 Automatic SSH capability detection
- 📦 Pinned chezmoi version for reproducibility
- ✅ Preview before apply

## Installation

```bash
# Download latest release
curl -LO https://github.com/andreweick/dotup/releases/latest/download/dotup_$(uname -s)_$(uname -m).tar.gz
tar xzf dotup_*.tar.gz
sudo mv dotup /usr/local/bin/
```

## Usage

```bash
# Interactive TUI
dotup

# Non-interactive
dotup --no-tui --yes
```

## Development

```bash
git clone https://github.com/andreweick/dotup.git
cd dotup
go build -o dotup ./cmd/dotup
./dotup
```

## License

MIT
EOF
```

## Step 12: Initial Commit & Push

```bash
# Stage all files
git add .

# Commit
git commit -m "Initial commit: project scaffold

- Go module initialization
- CLI framework with Cobra
- Basic TUI skeleton with Bubble Tea
- Project structure following spec
- README and documentation"

# Push
git push origin main
```

## Next Steps

Now that the project is scaffolded, implement features in this order:

### Phase 1: Infrastructure (Week 1)
1. **Logging** (`internal/logx/`): Set up structured logging with secret redaction
2. **Host Detection** (`internal/host/`): Detect OS, arch, TTY capabilities
3. **Configuration** (`internal/run/`): Wire up Viper to load flags + env vars

### Phase 2: Git Operations (Week 1-2)
4. **Clone** (`internal/gitwrap/clone.go`): Implement git clone
5. **SSH Probe** (`internal/gitwrap/ssh.go`): Test SSH authentication
6. **Remote Upgrade** (`internal/gitwrap/remote.go`): HTTPS → SSH conversion

### Phase 3: Age Keys (Week 2)
7. **Detection** (`internal/agekeys/detect.go`): Find existing keys
8. **Secure Input** (`internal/agekeys/input.go`): No-echo password prompt
9. **Save** (`internal/agekeys/save.go`): Write keys.txt with 0600

### Phase 4: Chezmoi (Week 2-3)
10. **Version** (`internal/chez/version.go`): Constants and checksum map
11. **Download** (`internal/chez/download.go`): Download & verify
12. **Run** (`internal/chez/run.go`): Execute diff/apply

### Phase 5: TUI Screens (Week 3-4)
13. **Welcome** (`internal/ui/welcome.go`)
14. **Repository** (`internal/ui/repo.go`)
15. **Age Identity** (`internal/ui/age.go`)
16. **Template Data** (`internal/ui/template.go`)
17. **Preview** (`internal/ui/preview.go`)
18. **Apply** (`internal/ui/apply.go`)
19. **Complete** (`internal/ui/complete.go`)

### Phase 6: Polish (Week 4-5)
20. **Error Handling**: Implement remediation for all error cases
21. **No-TUI Mode**: Complete `runNoTUI()` implementation
22. **Tests**: Add unit and integration tests
23. **Documentation**: Complete README, SECURITY.md

### Phase 7: Release (Week 5-6)
24. **GoReleaser**: Configure `.goreleaser.yaml`
25. **macOS Signing**: Set up certificates and notarization
26. **Linux Signing**: Configure cosign
27. **CI/CD**: GitHub Actions workflow
28. **First Release**: v0.1.0

## Development Tips

### Running During Development

```bash
# Watch mode (requires entr)
find . -name '*.go' | entr -r go run ./cmd/dotup

# With debug logging
go run ./cmd/dotup --log-level debug

# Test specific mode
go run ./cmd/dotup --ephemeral --dry-run
```

### Debugging TUI

```bash
# Log TUI events to file
go run ./cmd/dotup 2> debug.log

# In another terminal
tail -f debug.log
```

### Testing Without Dotfiles Repo

```bash
# Use a test repository
go run ./cmd/dotup --repo-url https://github.com/user/test-dotfiles.git
```

## Resources

- **Full Specification**: See `DOTUP-SPEC-INDEX.md`
- **Architecture**: See `DOTUP-SPEC-PART1.md`
- **Implementation Details**: See `DOTUP-SPEC-PART3.md`

## Questions?

- File issues: https://github.com/andreweick/dotup/issues
- Spec questions: See `DOTUP-SPEC-*.md` files in this repository

---

Happy coding! 🚀
