# DOTUP Complete Specification

**Project**: `dotup` - Bootstrap your dotfiles with ease
**Version**: 1.0
**Last Updated**: 2024-10-23

## Executive Summary

`dotup` is a Go-based TUI application that provides a polished, secure, and reproducible first-run experience for setting up dotfiles managed by chezmoi. It features a beautiful Bubble Tea interface, comprehensive security measures, and professional distribution via signed/notarized packages.

**Key Features**:
- 🎨 Beautiful TUI with Bubble Tea
- 🔒 Secure age key management
- 🔄 Automatic SSH capability detection
- 📦 Pinned chezmoi version for reproducibility
- ✅ Preview before apply (diff + dry-run)
- 🌐 Multi-platform support (macOS/Linux, amd64/arm64)
- 📝 Comprehensive logging with secret redaction
- 💾 Ephemeral mode for testing/shared machines
- 🔐 Code signed & notarized for macOS
- ✍️ Cosign signatures for Linux

## Quick Links

### 📖 Specification Parts

1. **[Part 1: Overview & Architecture](DOTUP-SPEC-PART1.md)**
   - Project identity & goals
   - Core principles & target platforms
   - High-level flow & architecture
   - Directory structure & components
   - Operating modes (Normal vs Ephemeral)

2. **[Part 2: CLI Interface & User Flows](DOTUP-SPEC-PART2.md)**
   - Complete CLI flag reference
   - Environment variables
   - Screen-by-screen TUI flows
   - Keyboard navigation
   - Non-interactive mode

3. **[Part 3: Technical Implementation](DOTUP-SPEC-PART3.md)**
   - Technology stack & dependencies
   - Chezmoi version pinning & resolution
   - Git operations (clone, SSH probe, remote upgrade)
   - Age key management
   - Logging with redaction
   - Bubble Tea TUI structure
   - State management

4. **[Part 4: Security & Error Handling](DOTUP-SPEC-PART4.md)**
   - Security principles & threat model
   - Secret handling & redaction
   - File permissions
   - Checksum verification
   - Error categories & remediation
   - Failure scenarios & recovery
   - Subprocess safety

5. **[Part 5: Release, Packaging & Distribution](DOTUP-SPEC-PART5.md)**
   - GoReleaser Pro configuration
   - macOS signing & notarization
   - Linux cosign signing
   - GitHub Actions CI/CD
   - Verification instructions
   - Release checklist

## Quick Reference

### Installation

```bash
# macOS (DMG)
curl -LO https://github.com/andreweick/dotup/releases/latest/download/dotup_darwin_arm64.dmg
open dotup_darwin_arm64.dmg

# Linux (tarball)
curl -LO https://github.com/andreweick/dotup/releases/latest/download/dotup_linux_amd64.tar.gz
tar xzf dotup_linux_amd64.tar.gz
sudo mv dotup /usr/local/bin/
```

### Basic Usage

```bash
# Interactive TUI (default)
dotup

# Non-interactive with defaults
dotup --no-tui --yes

# Ephemeral mode for testing
dotup --ephemeral

# Custom repository
dotup --repo-url https://github.com/user/my-dotfiles.git

# Preview only (dry run)
dotup --dry-run
```

### Development

```bash
# Clone and setup
git clone https://github.com/andreweick/dotup.git
cd dotup
go mod download

# Run locally
go run ./cmd/dotup

# Build
go build -o dotup ./cmd/dotup

# Test
go test ./...

# Release (requires GoReleaser Pro)
goreleaser release --snapshot --clean
```

## Project Structure Overview

```
dotup/
├── cmd/dotup/               # CLI entry point
├── internal/
│   ├── ui/                  # Bubble Tea screens
│   ├── run/                 # Orchestration & state machine
│   ├── host/                # OS/arch/TTY detection
│   ├── gitwrap/             # Git operations
│   ├── agekeys/             # Age key management
│   ├── chez/                # Chezmoi resolution & execution
│   ├── logx/                # Structured logging
│   └── util/                # Utilities
├── packaging/macos/         # macOS assets (icon, Info.plist)
├── .goreleaser.yaml         # Release configuration
└── .github/workflows/       # CI/CD
```

## Key Decisions & Rationale

### Why Pin Chezmoi Version?
**Reproducibility**: Ensures consistent behavior across all users and over time. Download/verify if version mismatch.

### Why HTTPS First, Then SSH?
**Compatibility**: HTTPS works everywhere; SSH requires setup. Probe SSH capability, upgrade if available.

### Why Bubble Tea?
**UX**: Beautiful, interactive TUI makes complex setup approachable. Fallback to `--no-tui` for automation.

### Why GoReleaser Pro?
**Distribution**: Seamless macOS code signing, notarization, and DMG creation. Worth the investment for professional releases.

### Why Cosign for Linux?
**Supply Chain Security**: Cryptographic signatures enable users to verify artifact authenticity. Keyless OIDC integration.

### Why Ephemeral Mode?
**Safety**: Allows testing dotfiles changes without affecting the system. Critical for shared/public machines.

## Implementation Phases

### Phase 1: Core CLI & Infrastructure
- [ ] Project scaffolding
- [ ] CLI framework (Cobra + Viper)
- [ ] Logging setup with redaction
- [ ] Host detection (OS/arch/TTY)
- [ ] Configuration management

### Phase 2: Git & Repository Operations
- [ ] Git clone implementation
- [ ] SSH capability probe
- [ ] HTTPS → SSH upgrade
- [ ] Error handling & retry logic

### Phase 3: Age Key Management
- [ ] Key detection (env/file)
- [ ] Secure input (no-echo)
- [ ] File save with correct permissions
- [ ] Decryption validation

### Phase 4: Chezmoi Integration
- [ ] Version constant & checksum map
- [ ] Download & verify implementation
- [ ] Cache management
- [ ] Subprocess execution (diff/apply)

### Phase 5: TUI Implementation
- [ ] Welcome & mode selection screen
- [ ] Repository setup screen
- [ ] Age identity screen
- [ ] Template data form
- [ ] Preview tabs (diff/dry-run/logs)
- [ ] Apply progress screen
- [ ] Completion & cleanup screen

### Phase 6: Non-TUI Mode
- [ ] Headless flow implementation
- [ ] Flag-based configuration
- [ ] CI/automation support

### Phase 7: Release & Distribution
- [ ] GoReleaser Pro configuration
- [ ] macOS signing setup
- [ ] Notarization workflow
- [ ] Cosign integration for Linux
- [ ] GitHub Actions CI/CD
- [ ] Documentation (README, SECURITY.md)

## Testing Strategy

### Unit Tests
- Host detection logic
- Git URL parsing/conversion
- Age key validation
- Checksum verification
- Secret redaction

### Integration Tests
- Git clone (with test repo)
- SSH probe (mock)
- Chezmoi download & cache
- Full orchestration flow (mock TUI)

### Manual Testing Matrix
- macOS arm64 (Apple Silicon)
- macOS amd64 (Intel)
- Linux amd64 (Ubuntu, Fedora)
- Linux arm64 (Raspberry Pi OS)
- TTY vs non-TTY environments
- Normal vs Ephemeral modes
- With/without SSH authentication
- With/without existing age keys

## Success Metrics

A successful `dotup` implementation will:

1. **Setup Time**: < 5 minutes from download to applied dotfiles
2. **User Experience**: No manual file editing or complex commands
3. **Security**: Zero secrets leaked in logs or process listings
4. **Reliability**: 99%+ success rate on supported platforms
5. **Adoption**: Positive feedback, GitHub stars, community usage
6. **Distribution**: Signed artifacts verify successfully
7. **Documentation**: Clear README, comprehensive security docs

## Resources

### External Documentation
- [Bubble Tea](https://github.com/charmbracelet/bubbletea)
- [Chezmoi](https://www.chezmoi.io/)
- [Age Encryption](https://age-encryption.org/)
- [GoReleaser Pro](https://goreleaser.com/pro/)
- [Cosign](https://docs.sigstore.dev/cosign/overview/)
- [Apple Code Signing](https://developer.apple.com/support/code-signing/)
- [Apple Notarization](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution)

### Repository Links
- **dotup**: https://github.com/andreweick/dotup (to be created)
- **dotfiles**: https://github.com/andreweick/dotfiles (existing)

## Contributing

See individual spec parts for implementation details. When implementing:

1. Follow Go best practices (golangci-lint)
2. Add unit tests for all business logic
3. Update documentation as you go
4. Use structured logging (never log secrets!)
5. Test on multiple platforms before PR
6. Update CHANGELOG.md

## License

MIT License (recommended for open source adoption)

---

**Ready to implement?** Start with [Part 1: Overview & Architecture](DOTUP-SPEC-PART1.md) to understand the big picture, then proceed through parts 2-5 in order.

**Questions?** File an issue at https://github.com/andreweick/dotup/issues
