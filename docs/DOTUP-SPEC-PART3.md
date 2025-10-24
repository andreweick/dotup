# DOTUP Specification - Part 3: Technical Implementation

## Technology Stack

### Core Dependencies

```go
// go.mod
module github.com/andreweick/dotup

go 1.22

require (
    github.com/charmbracelet/bubbletea v0.25.0
    github.com/charmbracelet/bubbles v0.18.0
    github.com/charmbracelet/lipgloss v0.9.1
    github.com/spf13/cobra v1.8.0
    github.com/spf13/viper v1.18.2
    go.uber.org/zap v1.26.0
    filippo.io/age v1.1.1
    github.com/muesli/termenv v0.15.2
)
```

### Library Choices

- **Bubble Tea**: TUI framework (functional, composable)
- **Bubbles**: Pre-built TUI components (text input, viewport, spinner)
- **Lipgloss**: Styling and layout
- **Cobra**: CLI framework (flags, subcommands, help)
- **Viper**: Configuration management (flags + env vars)
- **Zap**: Structured logging (fast, redaction-friendly)
- **age**: Age encryption library (decrypt in-process, no external binary)
- **termenv**: Terminal capability detection

## Chezmoi Version Pinning

### Version Constants

```go
// internal/chez/version.go
package chez

const (
    // PinnedVersion is the chezmoi version dotup expects
    PinnedVersion = "2.47.0"
)

// Checksums maps OS/Arch to sha256 of chezmoi binary tarball
var Checksums = map[string]string{
    "darwin/amd64": "a1b2c3d4e5f6...",
    "darwin/arm64": "b2c3d4e5f6a1...",
    "linux/amd64":  "c3d4e5f6a1b2...",
    "linux/arm64":  "d4e5f6a1b2c3...",
}

// DownloadURL returns the GitHub release URL for the given OS/arch
func DownloadURL(goos, goarch string) string {
    // https://github.com/twpayne/chezmoi/releases/download/v2.47.0/chezmoi_2.47.0_darwin_arm64.tar.gz
    return fmt.Sprintf(
        "https://github.com/twpayne/chezmoi/releases/download/v%s/chezmoi_%s_%s_%s.tar.gz",
        PinnedVersion, PinnedVersion, goos, goarch,
    )
}
```

### Resolution Strategy

```go
// internal/chez/resolve.go
package chez

import (
    "os/exec"
    "strings"
)

// Resolve finds or downloads the correct chezmoi binary
func Resolve(ctx context.Context, opts Options) (string, error) {
    // 1. Check if user provided explicit path
    if opts.ChezmoiPath != "" {
        if version, err := getVersion(opts.ChezmoiPath); err == nil {
            if version == PinnedVersion {
                return opts.ChezmoiPath, nil
            }
            log.Warn("Provided chezmoi version mismatch",
                zap.String("found", version),
                zap.String("expected", PinnedVersion))
        }
    }

    // 2. Check PATH
    if pathBinary, err := exec.LookPath("chezmoi"); err == nil {
        if version, err := getVersion(pathBinary); err == nil {
            if version == PinnedVersion {
                log.Info("Using chezmoi from PATH", zap.String("path", pathBinary))
                return pathBinary, nil
            }
            log.Warn("PATH chezmoi version mismatch",
                zap.String("found", version),
                zap.String("expected", PinnedVersion))
        }
    }

    // 3. Check cache
    cachePath := CachePath(runtime.GOOS, runtime.GOARCH)
    if fileExists(cachePath) {
        if version, err := getVersion(cachePath); err == nil && version == PinnedVersion {
            log.Info("Using cached chezmoi", zap.String("path", cachePath))
            return cachePath, nil
        }
        // Cached version is wrong, delete it
        os.Remove(cachePath)
    }

    // 4. Download and verify
    log.Info("Downloading chezmoi", zap.String("version", PinnedVersion))
    if err := Download(ctx, runtime.GOOS, runtime.GOARCH); err != nil {
        return "", fmt.Errorf("download failed: %w", err)
    }

    return cachePath, nil
}

func getVersion(path string) (string, error) {
    out, err := exec.Command(path, "--version").Output()
    if err != nil {
        return "", err
    }
    // Output: "chezmoi version 2.47.0, commit abc123, built at 2024-01-15..."
    parts := strings.Fields(string(out))
    if len(parts) >= 3 {
        return strings.TrimSuffix(parts[2], ","), nil
    }
    return "", fmt.Errorf("unexpected version output")
}
```

### Download & Verify

```go
// internal/chez/download.go
package chez

import (
    "crypto/sha256"
    "encoding/hex"
    "io"
    "net/http"
    "os"
    "path/filepath"
)

func Download(ctx context.Context, goos, goarch string) error {
    url := DownloadURL(goos, goarch)
    expectedHash := Checksums[goos+"/"+goarch]

    // Create temp file
    tmpFile, err := os.CreateTemp("", "chezmoi-*.tar.gz")
    if err != nil {
        return fmt.Errorf("create temp file: %w", err)
    }
    defer os.Remove(tmpFile.Name())

    // Download
    resp, err := http.Get(url)
    if err != nil {
        return fmt.Errorf("http get: %w", err)
    }
    defer resp.Body.Close()

    if resp.StatusCode != 200 {
        return fmt.Errorf("download failed: HTTP %d", resp.StatusCode)
    }

    // Hash while downloading
    hasher := sha256.New()
    tee := io.TeeReader(resp.Body, hasher)

    if _, err := io.Copy(tmpFile, tee); err != nil {
        return fmt.Errorf("download: %w", err)
    }

    // Verify checksum
    actualHash := hex.EncodeToString(hasher.Sum(nil))
    if actualHash != expectedHash {
        return fmt.Errorf("checksum mismatch: expected %s, got %s", expectedHash, actualHash)
    }

    // Extract tarball
    tmpFile.Seek(0, 0)
    if err := extractTarGz(tmpFile, CacheDir(goos, goarch)); err != nil {
        return fmt.Errorf("extract: %w", err)
    }

    // Make executable
    cachePath := CachePath(goos, goarch)
    if err := os.Chmod(cachePath, 0755); err != nil {
        return fmt.Errorf("chmod: %w", err)
    }

    log.Info("Chezmoi downloaded successfully", zap.String("path", cachePath))
    return nil
}

func CacheDir(goos, goarch string) string {
    base := os.Getenv("XDG_CACHE_HOME")
    if base == "" {
        base = filepath.Join(os.Getenv("HOME"), ".cache")
    }
    return filepath.Join(base, "dotup", "chezmoi", PinnedVersion, goos, goarch)
}

func CachePath(goos, goarch string) string {
    return filepath.Join(CacheDir(goos, goarch), "chezmoi")
}
```

## Git Operations

### SSH Capability Probe

```go
// internal/gitwrap/ssh.go
package gitwrap

import (
    "context"
    "os/exec"
    "strings"
    "time"
)

type SSHStatus int

const (
    SSHUnknown SSHStatus = iota
    SSHAuthenticated
    SSHNotAuthenticated
    SSHTimeout
    SSHError
)

// ProbeSSH tests if GitHub SSH authentication works
func ProbeSSH(ctx context.Context) (SSHStatus, error) {
    ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
    defer cancel()

    cmd := exec.CommandContext(ctx,
        "ssh",
        "-o", "BatchMode=yes",
        "-o", "ConnectTimeout=5",
        "-o", "StrictHostKeyChecking=accept-new",
        "-T",
        "git@github.com",
    )

    output, err := cmd.CombinedOutput()
    outputStr := string(output)

    // GitHub SSH returns exit code 1 even on successful auth
    if strings.Contains(outputStr, "successfully authenticated") {
        return SSHAuthenticated, nil
    }

    if ctx.Err() == context.DeadlineExceeded {
        return SSHTimeout, nil
    }

    if err != nil {
        return SSHNotAuthenticated, nil
    }

    return SSHUnknown, nil
}
```

### Clone & Remote Upgrade

```go
// internal/gitwrap/clone.go
package gitwrap

import (
    "context"
    "os/exec"
    "regexp"
)

// Clone clones a git repository
func Clone(ctx context.Context, url, destDir string) error {
    cmd := exec.CommandContext(ctx,
        "git", "clone",
        "--depth", "1",
        "--no-single-branch",
        url, destDir,
    )

    output, err := cmd.CombinedOutput()
    if err != nil {
        return fmt.Errorf("git clone failed: %w\nOutput: %s", err, output)
    }

    return nil
}

// UpgradeToSSH converts HTTPS remote to SSH
func UpgradeToSSH(ctx context.Context, repoDir, httpsURL string) error {
    sshURL := ConvertToSSH(httpsURL)

    cmd := exec.CommandContext(ctx,
        "git", "-C", repoDir,
        "remote", "set-url", "origin", sshURL,
    )

    if err := cmd.Run(); err != nil {
        return fmt.Errorf("failed to set SSH remote: %w", err)
    }

    log.Info("Upgraded remote to SSH", zap.String("url", sshURL))
    return nil
}

var githubHTTPSRegex = regexp.MustCompile(`https://github\.com/([^/]+)/([^/]+?)(\.git)?$`)

// ConvertToSSH converts GitHub HTTPS URL to SSH
func ConvertToSSH(httpsURL string) string {
    matches := githubHTTPSRegex.FindStringSubmatch(httpsURL)
    if len(matches) >= 3 {
        return fmt.Sprintf("git@github.com:%s/%s.git", matches[1], matches[2])
    }
    return httpsURL // Return unchanged if pattern doesn't match
}
```

## Age Key Management

### Detection

```go
// internal/agekeys/detect.go
package agekeys

import (
    "os"
    "path/filepath"
)

// Detect finds existing age keys
func Detect() (source string, key string, err error) {
    // 1. Check environment variable
    if envKey := os.Getenv("AGE_SECRET_KEY"); envKey != "" {
        return "environment", envKey, nil
    }

    // 2. Check standard keys file
    keysPath := KeysFilePath()
    if data, err := os.ReadFile(keysPath); err == nil {
        // Parse first non-comment line
        for _, line := range strings.Split(string(data), "\n") {
            line = strings.TrimSpace(line)
            if line != "" && !strings.HasPrefix(line, "#") {
                if strings.HasPrefix(line, "AGE-SECRET-KEY-") {
                    return keysPath, line, nil
                }
            }
        }
    }

    return "", "", nil // No key found
}

func KeysFilePath() string {
    configDir := os.Getenv("XDG_CONFIG_HOME")
    if configDir == "" {
        configDir = filepath.Join(os.Getenv("HOME"), ".config")
    }
    return filepath.Join(configDir, "age", "keys.txt")
}
```

### Secure Input

```go
// internal/agekeys/input.go
package agekeys

import (
    "fmt"
    "golang.org/x/term"
    "os"
    "strings"
)

// PromptForKey prompts user to paste age key securely (no echo)
func PromptForKey() (string, error) {
    fmt.Fprint(os.Stderr, "Paste your age secret key (input hidden): ")

    // Read password (no echo)
    keyBytes, err := term.ReadPassword(int(os.Stdin.Fd()))
    fmt.Fprintln(os.Stderr) // Newline after hidden input

    if err != nil {
        return "", fmt.Errorf("read password: %w", err)
    }

    key := strings.TrimSpace(string(keyBytes))

    // Validate format
    if !strings.HasPrefix(key, "AGE-SECRET-KEY-") {
        return "", fmt.Errorf("invalid format: must start with AGE-SECRET-KEY-")
    }

    return key, nil
}
```

### Save to File

```go
// internal/agekeys/save.go
package agekeys

import (
    "fmt"
    "os"
    "path/filepath"
)

// Save writes age key to ~/.config/age/keys.txt with 0600 permissions
func Save(key string) error {
    keysPath := KeysFilePath()
    keysDir := filepath.Dir(keysPath)

    // Create directory with 0700
    if err := os.MkdirAll(keysDir, 0700); err != nil {
        return fmt.Errorf("create age directory: %w", err)
    }

    // Write file with 0600
    content := fmt.Sprintf("# created by dotup on %s\n%s\n", time.Now().Format(time.RFC3339), key)
    if err := os.WriteFile(keysPath, []byte(content), 0600); err != nil {
        return fmt.Errorf("write keys file: %w", err)
    }

    log.Info("Age key saved", zap.String("path", keysPath))
    return nil
}
```

## Logging with Redaction

### Logger Setup

```go
// internal/logx/logger.go
package logx

import (
    "go.uber.org/zap"
    "go.uber.org/zap/zapcore"
    "path/filepath"
)

// New creates a logger with file output and secret redaction
func New(level string) (*zap.Logger, error) {
    logPath := LogFilePath()
    if err := os.MkdirAll(filepath.Dir(logPath), 0755); err != nil {
        return nil, err
    }

    // Rotating file sink
    sink, err := NewRotatingFileSink(logPath, 1*MB, 3)
    if err != nil {
        return nil, err
    }

    cfg := zap.NewProductionConfig()
    cfg.Level = zap.NewAtomicLevelAt(parseLevel(level))
    cfg.OutputPaths = []string{sink}

    logger, err := cfg.Build(zap.WrapCore(func(core zapcore.Core) zapcore.Core {
        return &redactingCore{Core: core}
    }))

    return logger, err
}

func LogFilePath() string {
    stateDir := os.Getenv("XDG_STATE_HOME")
    if stateDir == "" {
        stateDir = filepath.Join(os.Getenv("HOME"), ".local", "state")
    }
    return filepath.Join(stateDir, "dotup", "bootstrap.log")
}
```

### Secret Redaction

```go
// internal/logx/redact.go
package logx

import (
    "go.uber.org/zap/zapcore"
    "regexp"
)

var secretPatterns = []*regexp.Regexp{
    regexp.MustCompile(`AGE-SECRET-KEY-\w+`),
    regexp.MustCompile(`(age|AGE)_SECRET_KEY=\S+`),
}

type redactingCore struct {
    zapcore.Core
}

func (c *redactingCore) Write(entry zapcore.Entry, fields []zapcore.Field) error {
    // Redact message
    entry.Message = redactString(entry.Message)

    // Redact fields
    for i := range fields {
        if fields[i].Type == zapcore.StringType {
            fields[i].String = redactString(fields[i].String)
        }
    }

    return c.Core.Write(entry, fields)
}

func redactString(s string) string {
    for _, pattern := range secretPatterns {
        s = pattern.ReplaceAllString(s, "[REDACTED]")
    }
    return s
}
```

## Bubble Tea TUI Structure

### Main Program

```go
// internal/ui/program.go
package ui

import (
    tea "github.com/charmbracelet/bubbletea"
)

// Run starts the TUI
func Run(ctx context.Context, state *run.State) error {
    // Create initial model
    m := &model{
        ctx:     ctx,
        state:   state,
        screen:  welcomeScreen,
    }

    p := tea.NewProgram(m, tea.WithAltScreen())

    finalModel, err := p.Run()
    if err != nil {
        return err
    }

    // Extract final state
    if fm, ok := finalModel.(*model); ok {
        *state = *fm.state
    }

    return nil
}

type model struct {
    ctx     context.Context
    state   *run.State
    screen  screenType
    current tea.Model  // Current screen's model
}

type screenType int

const (
    welcomeScreen screenType = iota
    repoScreen
    ageScreen
    templateScreen
    previewScreen
    applyScreen
    completeScreen
)
```

### Screen Transitions

```go
func (m *model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    switch msg := msg.(type) {
    case tea.KeyMsg:
        if msg.String() == "ctrl+c" {
            return m, tea.Quit
        }

    case screenTransitionMsg:
        m.screen = msg.next
        m.current = m.createScreen(msg.next)
        return m, m.current.Init()
    }

    // Delegate to current screen
    var cmd tea.Cmd
    m.current, cmd = m.current.Update(msg)
    return m, cmd
}

func (m *model) createScreen(screen screenType) tea.Model {
    switch screen {
    case welcomeScreen:
        return newWelcomeModel(m.state)
    case repoScreen:
        return newRepoModel(m.state)
    case ageScreen:
        return newAgeModel(m.state)
    // ... etc
    }
    return nil
}
```

### Example Screen: Welcome

```go
// internal/ui/welcome.go
package ui

import (
    "github.com/charmbracelet/bubbles/key"
    tea "github.com/charmbracelet/bubbletea"
    "github.com/charmbracelet/lipgloss"
)

type welcomeModel struct {
    state     *run.State
    modeIndex int // 0=Normal, 1=Ephemeral
}

func newWelcomeModel(state *run.State) *welcomeModel {
    return &welcomeModel{
        state:     state,
        modeIndex: 0,
    }
}

func (m *welcomeModel) Init() tea.Cmd {
    return nil
}

func (m *welcomeModel) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    switch msg := msg.(type) {
    case tea.KeyMsg:
        switch msg.String() {
        case "up", "k":
            m.modeIndex = 0
        case "down", "j":
            m.modeIndex = 1
        case "enter":
            // Save selection and transition
            if m.modeIndex == 0 {
                m.state.Mode = run.ModeNormal
            } else {
                m.state.Mode = run.ModeEphemeral
            }
            return m, func() tea.Msg {
                return screenTransitionMsg{next: repoScreen}
            }
        }
    }
    return m, nil
}

func (m *welcomeModel) View() string {
    var s strings.Builder

    title := titleStyle.Render("Welcome to dotup!")
    s.WriteString(title + "\n\n")

    s.WriteString("Select mode:\n\n")

    // Mode options
    if m.modeIndex == 0 {
        s.WriteString(selectedStyle.Render("● Normal"))
    } else {
        s.WriteString(unselectedStyle.Render("○ Normal"))
    }
    s.WriteString(" - Set up this machine (persistent)\n")

    if m.modeIndex == 1 {
        s.WriteString(selectedStyle.Render("● Ephemeral"))
    } else {
        s.WriteString(unselectedStyle.Render("○ Ephemeral"))
    }
    s.WriteString(" - Temporary setup (no traces)\n\n")

    // Description
    if m.modeIndex == 0 {
        desc := normalModeDesc.Render(
            "Normal mode will:\n" +
            "• Clone to ~/code/dotfiles\n" +
            "• Apply to your home directory\n" +
            "• Save age keys to ~/.config/age/keys.txt\n",
        )
        s.WriteString(desc + "\n")
    } else {
        desc := ephemeralModeDesc.Render(
            "⚠️  Ephemeral mode will:\n" +
            "• Use temporary directories\n" +
            "• Keep age key in memory only\n" +
            "• Delete everything on exit\n",
        )
        s.WriteString(desc + "\n")
    }

    s.WriteString("\n" + helpStyle.Render("↑/↓: choose • enter: continue • ctrl+c: quit"))

    return boxStyle.Render(s.String())
}
```

## State Management

### Shared State

```go
// internal/run/state.go
package run

import (
    "context"
)

type State struct {
    // Configuration
    Mode            Mode
    RepoURL         string
    SourceDir       string
    DestDir         string
    ChezmoiPath     string
    ChezmoiVersion  string
    OverrideData    map[string]interface{}

    // Runtime state
    SSHCapable      bool
    UpgradeToSSH    bool
    AgeKeySource    string // "env", "file", "paste"
    AgeKey          string // NEVER LOG THIS
    NewlyCreatedKey bool   // Track if we created keys.txt
    TemplateData    map[string]string

    // Results
    DiffOutput      string
    DryRunOutput    string
    ApplyOutput     string
    FilesCreated    int
    FilesModified   int
    FilesRemoved    int
}

type Mode int

const (
    ModeNormal Mode = iota
    ModeEphemeral
)
```

---

**Next**: [Part 4: Security & Error Handling](DOTUP-SPEC-PART4.md)
