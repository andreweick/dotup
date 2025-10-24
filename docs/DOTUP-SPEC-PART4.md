# DOTUP Specification - Part 4: Security & Error Handling

## Security Principles

### Defense in Depth

1. **No Secret Logging**: Age keys never appear in logs (redacted automatically)
2. **Secure Input**: No-echo terminal input for key paste
3. **File Permissions**: Keys files created with 0600, directories with 0700
4. **Checksum Verification**: All downloads verified against embedded sha256
5. **No Secret Arguments**: Never pass secrets via CLI args (use env or stdin)
6. **Subprocess Isolation**: Use `--no-tty` to prevent interactive prompts
7. **Cleanup on Failure**: Remove partial files on error

### Threat Model

**In Scope**:
- ✅ Accidental secret disclosure in logs
- ✅ Man-in-the-middle download attacks (checksums)
- ✅ Unauthorized file access (permissions)
- ✅ Process inspection leaking secrets (env var duration)
- ✅ Shared machine hygiene (cleanup prompts)

**Out of Scope**:
- ❌ Root/kernel-level adversaries
- ❌ Hardware keyloggers
- ❌ Compromised dependencies (supply chain)
- ❌ Side-channel attacks

**Assumptions**:
- User's dotfiles repository is trusted
- GitHub release infrastructure is trusted
- Go standard library crypto is sound
- File system permissions are enforced by OS

## Secret Handling

### Age Key Lifecycle

```
┌─────────────────────────────────────────────────────────┐
│ 1. DETECTION                                            │
│    Priority: env var → file → prompt                    │
└─────────────────────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────────────────────┐
│ 2. VALIDATION                                           │
│    • Format: AGE-SECRET-KEY-*                          │
│    • Length: ~74 characters                             │
│    • Test: decrypt a known encrypted file               │
└─────────────────────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────────────────────┐
│ 3. STORAGE (Mode-Dependent)                             │
│    Normal: Save to ~/.config/age/keys.txt (0600)       │
│    Ephemeral: Set $AGE_SECRET_KEY (subprocess only)     │
└─────────────────────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────────────────────┐
│ 4. USAGE                                                │
│    Pass to chezmoi via $AGE_SECRET_KEY env var          │
│    (chezmoi subprocess inherits environment)             │
└─────────────────────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────────────────────┐
│ 5. CLEANUP                                              │
│    Normal: Offer to remove file (user choice)          │
│    Ephemeral: Unset env var, no file created           │
└─────────────────────────────────────────────────────────┘
```

### Never Log Secrets

```go
// internal/logx/redact.go

// Secret patterns to redact
var secretPatterns = []*regexp.Regexp{
    // Age secret keys
    regexp.MustCompile(`AGE-SECRET-KEY-[0-9A-Z]{58}`),

    // Environment variable assignments
    regexp.MustCompile(`(?i)(AGE_SECRET_KEY|age_secret_key)=[^\s]+`),

    // Common password patterns (defensive)
    regexp.MustCompile(`(?i)(password|passwd|pwd|token|secret)[\s]*[=:]['"]?[^\s'"]+`),
}

func redactString(s string) string {
    for _, pattern := range secretPatterns {
        s = pattern.ReplaceAllString(s, "[REDACTED]")
    }
    return s
}

// Example log outputs:
// ✅ "Age key source: file"
// ✅ "Age key source: environment"
// ✅ "Age key: [REDACTED]"
// ✅ "Export AGE_SECRET_KEY=[REDACTED]"
```

### Secure Input (No Echo)

```go
// internal/agekeys/input.go

func PromptForKey() (string, error) {
    // Save terminal state
    oldState, err := term.GetState(int(os.Stdin.Fd()))
    if err != nil {
        return "", fmt.Errorf("get terminal state: %w", err)
    }
    defer term.Restore(int(os.Stdin.Fd()), oldState)

    // Disable echo
    fmt.Fprint(os.Stderr, "Paste your age secret key: ")
    keyBytes, err := term.ReadPassword(int(os.Stdin.Fd()))
    fmt.Fprintln(os.Stderr) // Newline after hidden input

    if err != nil {
        return "", err
    }

    key := strings.TrimSpace(string(keyBytes))

    // Validate immediately
    if !isValidAgeKey(key) {
        return "", fmt.Errorf("invalid age key format")
    }

    return key, nil
}

func isValidAgeKey(key string) bool {
    // Format: AGE-SECRET-KEY-1 followed by 58 base64 chars
    return regexp.MustCompile(`^AGE-SECRET-KEY-1[0-9A-Z]{58}$`).MatchString(key)
}
```

### File Permissions

```go
// internal/agekeys/save.go

func Save(key string) error {
    keysPath := KeysFilePath()
    keysDir := filepath.Dir(keysPath)

    // Create directory with restrictive permissions
    if err := os.MkdirAll(keysDir, 0700); err != nil {
        return fmt.Errorf("create age dir: %w", err)
    }

    // Create temp file in same directory (atomic rename)
    tmpFile, err := os.CreateTemp(keysDir, ".keys.txt.tmp.*")
    if err != nil {
        return fmt.Errorf("create temp file: %w", err)
    }
    tmpPath := tmpFile.Name()
    defer os.Remove(tmpPath) // Cleanup on error

    // Set permissions before writing
    if err := tmpFile.Chmod(0600); err != nil {
        tmpFile.Close()
        return fmt.Errorf("chmod temp file: %w", err)
    }

    // Write content
    content := fmt.Sprintf("# created by dotup on %s\n%s\n",
        time.Now().Format(time.RFC3339), key)

    if _, err := tmpFile.WriteString(content); err != nil {
        tmpFile.Close()
        return fmt.Errorf("write temp file: %w", err)
    }

    if err := tmpFile.Close(); err != nil {
        return fmt.Errorf("close temp file: %w", err)
    }

    // Atomic rename
    if err := os.Rename(tmpPath, keysPath); err != nil {
        return fmt.Errorf("rename to final path: %w", err)
    }

    log.Info("Age key saved securely", zap.String("path", keysPath))
    return nil
}
```

### Checksum Verification

```go
// internal/chez/download.go

func Download(ctx context.Context, goos, goarch string) error {
    url := DownloadURL(goos, goarch)
    expectedHash := Checksums[goos+"/"+goarch]

    if expectedHash == "" {
        return fmt.Errorf("no checksum for %s/%s", goos, goarch)
    }

    // Download to temp file
    tmpFile, err := os.CreateTemp("", "chezmoi-*.tar.gz")
    if err != nil {
        return err
    }
    tmpPath := tmpFile.Name()
    defer os.Remove(tmpPath)

    // HTTP GET with timeout
    httpCtx, cancel := context.WithTimeout(ctx, 60*time.Second)
    defer cancel()

    req, err := http.NewRequestWithContext(httpCtx, "GET", url, nil)
    if err != nil {
        return err
    }

    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        return fmt.Errorf("download failed: %w", err)
    }
    defer resp.Body.Close()

    if resp.StatusCode != 200 {
        return fmt.Errorf("HTTP %d: %s", resp.StatusCode, resp.Status)
    }

    // Hash while downloading
    hasher := sha256.New()
    tee := io.TeeReader(resp.Body, hasher)

    if _, err := io.Copy(tmpFile, tee); err != nil {
        tmpFile.Close()
        return fmt.Errorf("write download: %w", err)
    }
    tmpFile.Close()

    // Verify checksum
    actualHash := hex.EncodeToString(hasher.Sum(nil))
    if actualHash != expectedHash {
        log.Error("Checksum mismatch",
            zap.String("expected", expectedHash),
            zap.String("actual", actualHash),
            zap.String("url", url))
        return fmt.Errorf("checksum verification failed")
    }

    log.Info("Checksum verified", zap.String("sha256", actualHash[:16]+"..."))

    // Extract and install
    return installFromTarball(tmpPath, goos, goarch)
}
```

## Error Handling

### Error Categories

```go
// internal/run/errors.go
package run

type ErrorCategory int

const (
    ErrNetwork ErrorCategory = iota  // Retry may help
    ErrPermission                     // Fixable by user (sudo/chmod)
    ErrNotFound                       // Missing dependency (install X)
    ErrValidation                     // User input invalid
    ErrChezmoi                        // Chezmoi subprocess failed
    ErrInternal                       // Bug in dotup (file issue)
)

type DotupError struct {
    Category    ErrorCategory
    Message     string
    Cause       error
    Remediation string
    LogPath     string
}

func (e *DotupError) Error() string {
    return e.Message
}

func (e *DotupError) Unwrap() error {
    return e.Cause
}
```

### Remediation Messages

```go
// internal/run/remediation.go

func remediate(err error) string {
    var dotupErr *DotupError
    if !errors.As(err, &dotupErr) {
        return "See logs for details"
    }

    switch dotupErr.Category {
    case ErrNetwork:
        return "Check your network connection and try again"

    case ErrPermission:
        return "Check file permissions. You may need to run with appropriate permissions"

    case ErrNotFound:
        if strings.Contains(dotupErr.Message, "git") {
            return "Install git: https://git-scm.com/downloads"
        }
        return "Install the missing dependency"

    case ErrValidation:
        return "Please correct the input and try again"

    case ErrChezmoi:
        return fmt.Sprintf("Chezmoi failed. Check logs: %s", dotupErr.LogPath)

    case ErrInternal:
        return "This appears to be a bug. Please file an issue: https://github.com/andreweick/dotup/issues"
    }

    return "See logs for details"
}
```

### User-Friendly Error Display

```go
// internal/ui/error.go

func (m *errorModel) View() string {
    var s strings.Builder

    // Title
    title := errorTitleStyle.Render("❌ Error Occurred")
    s.WriteString(title + "\n\n")

    // Error message
    msg := errorMsgStyle.Render(m.err.Message)
    s.WriteString(msg + "\n\n")

    // Remediation
    if m.err.Remediation != "" {
        s.WriteString(suggestionStyle.Render("💡 Suggestion:\n"))
        s.WriteString(m.err.Remediation + "\n\n")
    }

    // Technical details (collapsible)
    if m.showDetails {
        s.WriteString(detailsStyle.Render("Technical Details:\n"))
        if m.err.Cause != nil {
            s.WriteString(fmt.Sprintf("  %v\n", m.err.Cause))
        }
        s.WriteString(fmt.Sprintf("  Category: %s\n", categoryName(m.err.Category)))
        if m.err.LogPath != "" {
            s.WriteString(fmt.Sprintf("  Logs: %s\n", m.err.LogPath))
        }
        s.WriteString("\n")
    }

    // Actions
    actions := []string{}
    if m.canRetry {
        actions = append(actions, "[r] Retry")
    }
    if m.err.LogPath != "" {
        actions = append(actions, "[l] View Logs")
    }
    actions = append(actions, "[d] Toggle Details", "[q] Quit")

    s.WriteString(helpStyle.Render(strings.Join(actions, " • ")))

    return boxStyle.Render(s.String())
}
```

### Exit Codes

```go
// cmd/dotup/main.go

const (
    ExitSuccess         = 0
    ExitGenericError    = 1
    ExitUserCancelled   = 2
    ExitDependencyMissing = 127
    ExitNetworkError    = 3
    ExitPermissionError = 13
    ExitChezmoiError    = 4
    ExitValidationError = 5
)

func main() {
    if err := run(); err != nil {
        var dotupErr *run.DotupError
        if errors.As(err, &dotupErr) {
            fmt.Fprintf(os.Stderr, "Error: %s\n", dotupErr.Message)
            if dotupErr.Remediation != "" {
                fmt.Fprintf(os.Stderr, "→ %s\n", dotupErr.Remediation)
            }

            switch dotupErr.Category {
            case run.ErrNetwork:
                os.Exit(ExitNetworkError)
            case run.ErrPermission:
                os.Exit(ExitPermissionError)
            case run.ErrNotFound:
                os.Exit(ExitDependencyMissing)
            case run.ErrValidation:
                os.Exit(ExitValidationError)
            case run.ErrChezmoi:
                os.Exit(ExitChezmoiError)
            default:
                os.Exit(ExitGenericError)
            }
        }

        fmt.Fprintf(os.Stderr, "Error: %v\n", err)
        os.Exit(ExitGenericError)
    }
}
```

## Failure Scenarios & Recovery

### Scenario 1: Network Failure During Clone

```
Error: Failed to clone repository

Details:
fatal: unable to access 'https://github.com/user/dotfiles.git/':
Could not resolve host: github.com

Suggestion:
• Check your network connection
• Verify DNS is working: ping github.com
• Try again when online

Actions:
[r] Retry   [c] Change URL   [q] Quit
```

**Code**:
```go
func handleCloneError(err error) *DotupError {
    if strings.Contains(err.Error(), "could not resolve host") {
        return &DotupError{
            Category:    ErrNetwork,
            Message:     "Failed to clone repository",
            Cause:       err,
            Remediation: "Check your network connection and DNS settings",
        }
    }
    // ... other cases
}
```

### Scenario 2: Chezmoi Download Checksum Mismatch

```
Error: Chezmoi download verification failed

Details:
Downloaded file checksum does not match expected value.
This could indicate a network error or tampering.

Expected: a1b2c3d4e5f6...
Actual:   f6e5d4c3b2a1...

Suggestion:
• Retry the download (temporary network corruption)
• If it persists, report this issue immediately
• DO NOT bypass this check

Actions:
[r] Retry Download   [p] Use PATH chezmoi   [q] Quit
```

**Code**:
```go
if actualHash != expectedHash {
    return &DotupError{
        Category: ErrInternal,
        Message:  "Chezmoi download verification failed",
        Cause:    fmt.Errorf("checksum mismatch: expected %s, got %s", expectedHash, actualHash),
        Remediation: "Retry the download. If this persists, file an issue.",
    }
}
```

### Scenario 3: Age Key Decryption Failure

```
Error: Age key cannot decrypt secrets

Details:
age: no identity matched any of the recipients

This usually means:
• Wrong age key provided
• Key doesn't match the one used to encrypt your dotfiles
• Encrypted files were created with a different key

Suggestion:
• Double-check you pasted the correct key
• Verify this key matches your dotfiles repo
• If you've lost the key, you'll need to re-encrypt your dotfiles

Actions:
[r] Re-enter Key   [s] Skip Encrypted Files   [q] Quit
```

### Scenario 4: SSH Probe Timeout

```
Notice: SSH authentication check timed out

Continuing with HTTPS remote (you can change this later).

To enable SSH authentication:
1. Add your SSH public key to GitHub:
   https://github.com/settings/keys

2. Test: ssh -T git@github.com

3. Upgrade remote: cd ~/code/dotfiles && git remote set-url origin git@github.com:user/dotfiles.git

[Continue]
```

**Code**:
```go
sshStatus, err := gitwrap.ProbeSSH(ctx)
if sshStatus == gitwrap.SSHTimeout {
    log.Warn("SSH probe timed out, continuing with HTTPS")
    state.SSHCapable = false
    state.UpgradeToSSH = false
    // Show informational message, don't treat as error
}
```

### Scenario 5: Large Destructive Preview

```
⚠️  WARNING: Large Change Set Detected

Preview shows:
• 147 files will be created
• 23 files will be modified
• 8 files will be DELETED

Files to be deleted:
  ~/.bashrc
  ~/.vimrc
  ~/.config/old-app/config.toml
  ... (5 more)

This is a destructive operation. Please review carefully.

Do you want to proceed?

[y] Yes, Apply   [n] No, Cancel   [d] View Full Diff
```

**Code**:
```go
if state.FilesRemoved > 0 || state.FilesModified > 20 {
    return &confirmationModel{
        title:   "Large Change Set",
        message: fmt.Sprintf("%d files will be removed", state.FilesRemoved),
        warning: true,
    }
}
```

## Subprocess Safety

### Always Use --no-tty

```go
// internal/chez/run.go

func Diff(ctx context.Context, sourceDir, destDir string) (string, error) {
    cmd := exec.CommandContext(ctx,
        chezmoiPath,
        "diff",
        "--no-tty",  // ← CRITICAL: Prevents hanging on prompts
        "--source", sourceDir,
        "--destination", destDir,
    )

    output, err := cmd.CombinedOutput()
    if err != nil {
        return "", fmt.Errorf("chezmoi diff failed: %w\nOutput: %s", err, output)
    }

    return string(output), nil
}
```

### Timeout Protection

```go
func Apply(ctx context.Context, opts ApplyOptions) error {
    // Default 5-minute timeout
    ctx, cancel := context.WithTimeout(ctx, 5*time.Minute)
    defer cancel()

    cmd := exec.CommandContext(ctx, chezmoiPath, buildArgs(opts)...)

    if err := cmd.Run(); err != nil {
        if ctx.Err() == context.DeadlineExceeded {
            return &DotupError{
                Category:    ErrChezmoi,
                Message:     "Chezmoi apply timed out after 5 minutes",
                Cause:       err,
                Remediation: "Check logs for what chezmoi was doing. You may need to apply manually.",
            }
        }
        return err
    }

    return nil
}
```

### Sanitize Environment

```go
func buildEnv(state *State) []string {
    // Start with clean environment
    env := []string{
        "HOME=" + os.Getenv("HOME"),
        "USER=" + os.Getenv("USER"),
        "PATH=" + os.Getenv("PATH"),
    }

    // Add age key if available
    if state.AgeKey != "" {
        env = append(env, "AGE_SECRET_KEY="+state.AgeKey)
    }

    // Forward SSH agent (for git operations)
    if sshAuth := os.Getenv("SSH_AUTH_SOCK"); sshAuth != "" {
        env = append(env, "SSH_AUTH_SOCK="+sshAuth)
    }

    return env
}

cmd := exec.CommandContext(ctx, chezmoiPath, args...)
cmd.Env = buildEnv(state)
```

---

**Next**: [Part 5: Release, Packaging & Distribution](DOTUP-SPEC-PART5.md)
