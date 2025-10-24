# DOTUP Specification - Part 5: Release, Packaging & Distribution

## Overview

**Objectives**:
1. Build binaries for all target platforms (darwin/linux × amd64/arm64)
2. Package macOS binaries into signed, notarized DMG installers
3. Sign Linux binaries with cosign for supply chain security
4. Generate checksums for all artifacts
5. Automate releases via GitHub Actions

**Tools**:
- **GoReleaser Pro**: Build, package, sign, notarize
- **cosign**: Sign Linux artifacts (keyless OIDC or key-based)
- **GitHub Actions**: CI/CD automation

## GoReleaser Pro Configuration

### Complete .goreleaser.yaml

```yaml
# .goreleaser.yaml
version: 2

project_name: dotup

# --- Build Configuration ---
builds:
  - id: dotup
    main: ./cmd/dotup
    binary: dotup
    env:
      - CGO_ENABLED=0
    goos:
      - darwin
      - linux
    goarch:
      - amd64
      - arm64
    flags:
      - -trimpath
    ldflags:
      - -s -w
      - -X main.version={{.Version}}
      - -X main.commit={{.Commit}}
      - -X main.date={{.Date}}
      - -X main.builtBy=goreleaser

# --- Archives (tar.gz) ---
archives:
  - id: tarballs
    builds:
      - dotup
    format: tar.gz
    name_template: "{{ .ProjectName }}_{{ .Version }}_{{ .Os }}_{{ .Arch }}"
    files:
      - LICENSE
      - README.md
      - SECURITY.md
    wrap_in_directory: true

# --- Checksums ---
checksum:
  name_template: "checksums.txt"
  algorithm: sha256

# --- macOS App Bundle (GoReleaser Pro) ---
universal_binaries:
  - id: dotup_universal
    ids:
      - dotup
    replace: false
    name_template: "dotup"

# App Bundle wraps the CLI binary in a macOS application structure
# This enables DMG distribution and Gatekeeper acceptance
app_bundles:
  - id: dotup_app
    builds:
      - dotup
    name: DotUp
    identifier: com.eick.dotup
    icon: packaging/macos/icon.icns
    info_plist: packaging/macos/Info.plist
    sign:
      enabled: true
      identity: "{{ .Env.MACOS_SIGN_IDENTITY }}"

# --- DMG Installer (GoReleaser Pro + macOS only) ---
dmgs:
  - id: dotup_dmg
    app_bundle: dotup_app
    volume_name: "DotUp {{ .Version }}"
    background: packaging/macos/dmg_background.png
    icon_size: 120
    window:
      position:
        x: 100
        y: 100
      size:
        width: 600
        height: 400
    contents:
      - x: 180
        y: 170
        type: file
      - x: 420
        y: 170
        type: link
        path: /Applications
    sign:
      enabled: true
      identity: "{{ .Env.MACOS_SIGN_IDENTITY }}"

# --- Notarization (GoReleaser Pro + macOS only) ---
# Requires Apple Developer account and credentials
notarize:
  - ids:
      - dotup_dmg
    # Option 1: API Key (recommended for CI)
    api_key_id: "{{ .Env.AC_API_KEY_ID }}"
    api_issuer_id: "{{ .Env.AC_API_ISSUER_ID }}"
    api_key: "{{ .Env.AC_API_KEY }}"
    # Option 2: Apple ID (interactive)
    # apple_id: "{{ .Env.APPLE_ID }}"
    # password: "{{ .Env.APPLE_ID_PASSWORD }}"
    # team_id: "{{ .Env.APPLE_TEAM_ID }}"
    timeout: 20m
    wait: true

# --- Sign Standalone Binaries (macOS) ---
# Sign the raw binaries in tarballs too (optional but recommended)
signs:
  - id: macos_binaries
    signature: "${artifact}.sig"
    cmd: codesign
    args:
      - "--sign"
      - "{{ .Env.MACOS_SIGN_IDENTITY }}"
      - "--timestamp"
      - "--options"
      - "runtime"
      - "${artifact}"
    artifacts: archive
    ids:
      - tarballs
    matrix:
      goos:
        - darwin

# --- Changelog ---
changelog:
  sort: asc
  use: github
  filters:
    exclude:
      - "^docs:"
      - "^test:"
      - "^chore:"
      - "Merge pull request"

# --- Release ---
release:
  github:
    owner: andreweick
    name: dotup
  draft: false
  prerelease: auto
  name_template: "v{{.Version}}"
  disable: false

# --- Homebrew Tap (optional, for future) ---
# brews:
#   - name: dotup
#     tap:
#       owner: andreweick
#       name: homebrew-tap
#     homepage: https://github.com/andreweick/dotup
#     description: "Bootstrap your dotfiles with ease"
#     license: MIT
#     install: |
#       bin.install "dotup"
```

### Info.plist Template

```xml
<!-- packaging/macos/Info.plist -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>CFBundleName</key>
    <string>DotUp</string>

    <key>CFBundleIdentifier</key>
    <string>com.eick.dotup</string>

    <key>CFBundleVersion</key>
    <string>{{.Version}}</string>

    <key>CFBundleShortVersionString</key>
    <string>{{.Version}}</string>

    <key>CFBundleExecutable</key>
    <string>dotup</string>

    <key>CFBundleIconFile</key>
    <string>icon.icns</string>

    <key>CFBundlePackageType</key>
    <string>APPL</string>

    <key>CFBundleSignature</key>
    <string>????</string>

    <key>LSMinimumSystemVersion</key>
    <string>10.15</string>

    <key>NSHighResolutionCapable</key>
    <true/>

    <key>NSHumanReadableCopyright</key>
    <string>Copyright © 2024 Andrew Eick. All rights reserved.</string>

    <key>LSApplicationCategoryType</key>
    <string>public.app-category.developer-tools</string>
</dict>
</plist>
```

## macOS Signing & Notarization

### Prerequisites

1. **Apple Developer Account**: Enroll at https://developer.apple.com
2. **Developer ID Certificate**: "Developer ID Application"
   - Create at: https://developer.apple.com/account/resources/certificates
   - Download and install in macOS Keychain
3. **App Store Connect API Key**: For notarization
   - Create at: https://appstoreconnect.apple.com/access/api
   - Download `.p8` file, note Key ID and Issuer ID

### Local Setup

```bash
# 1. Verify certificate installed
security find-identity -v -p codesigning

# Output should include:
# 1) ABCDEF1234567890... "Developer ID Application: Your Name (TEAMID)"

# 2. Export identity name
export MACOS_SIGN_IDENTITY="Developer ID Application: Your Name (TEAMID)"

# 3. Set up notarization credentials (API Key method)
export AC_API_KEY_ID="ABC123XYZ"
export AC_API_ISSUER_ID="12345678-1234-1234-1234-123456789012"
export AC_API_KEY="$(cat ~/AuthKey_ABC123XYZ.p8 | base64)"

# 4. Test build
goreleaser release --snapshot --clean

# 5. Verify signature
codesign --verify --deep --strict dist/DotUp.app
spctl -a -vv dist/DotUp.app

# 6. Test notarization (on a real release)
xcrun stapler validate dist/dotup_*.dmg
```

### CI Secrets Setup

In GitHub repository settings (Settings → Secrets and variables → Actions):

```
MACOS_SIGN_IDENTITY
  Value: Developer ID Application: Your Name (TEAMID)

MACOS_CERTIFICATE_BASE64
  Value: (base64 encoded .p12 certificate file)

MACOS_CERTIFICATE_PASSWORD
  Value: (password for .p12 file)

AC_API_KEY_ID
  Value: ABC123XYZ

AC_API_ISSUER_ID
  Value: 12345678-1234-1234-1234-123456789012

AC_API_KEY
  Value: (contents of .p8 file, base64 encoded)
```

**Export certificate for CI**:
```bash
# Export from Keychain to .p12
# Keychain Access → Certificates → Right-click "Developer ID Application" → Export

# Base64 encode for GitHub Secret
base64 -i DeveloperIDApplication.p12 | pbcopy

# Paste into MACOS_CERTIFICATE_BASE64 secret
```

## Linux Artifact Signing with Cosign

### Keyless Signing (OIDC - Recommended for CI)

```bash
# Install cosign
go install github.com/sigstore/cosign/v2/cmd/cosign@latest

# Sign artifacts (keyless, uses GitHub OIDC)
cosign sign-blob \
  --yes \
  --oidc-provider github \
  --bundle dotup_linux_amd64.tar.gz.bundle \
  dotup_linux_amd64.tar.gz

# Verify
cosign verify-blob \
  --bundle dotup_linux_amd64.tar.gz.bundle \
  --certificate-identity https://github.com/andreweick/dotup/.github/workflows/release.yaml@refs/tags/v0.1.0 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  dotup_linux_amd64.tar.gz
```

### Key-Based Signing (Alternative)

```bash
# Generate key pair (one-time)
cosign generate-key-pair

# Output:
# cosign.key (private - store in GitHub Secret)
# cosign.pub (public - commit to repo)

# Sign with private key
cosign sign-blob \
  --key cosign.key \
  --output-signature dotup_linux_amd64.tar.gz.sig \
  dotup_linux_amd64.tar.gz

# Verify with public key
cosign verify-blob \
  --key cosign.pub \
  --signature dotup_linux_amd64.tar.gz.sig \
  dotup_linux_amd64.tar.gz
```

## GitHub Actions Workflow

### .github/workflows/release.yaml

```yaml
name: Release

on:
  push:
    tags:
      - 'v*'

permissions:
  contents: write
  id-token: write  # For cosign keyless signing

jobs:
  release:
    runs-on: macos-latest  # macOS needed for signing/notarization
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Set up Go
        uses: actions/setup-go@v5
        with:
          go-version: '1.22'

      # --- macOS Signing Setup ---
      - name: Import Code Signing Certificate
        env:
          MACOS_CERTIFICATE_BASE64: ${{ secrets.MACOS_CERTIFICATE_BASE64 }}
          MACOS_CERTIFICATE_PASSWORD: ${{ secrets.MACOS_CERTIFICATE_PASSWORD }}
        run: |
          # Create temp keychain
          KEYCHAIN_PATH=$RUNNER_TEMP/app-signing.keychain-db
          KEYCHAIN_PASSWORD=$(openssl rand -base64 32)

          security create-keychain -p "$KEYCHAIN_PASSWORD" $KEYCHAIN_PATH
          security set-keychain-settings -lut 21600 $KEYCHAIN_PATH
          security unlock-keychain -p "$KEYCHAIN_PASSWORD" $KEYCHAIN_PATH

          # Import certificate
          echo "$MACOS_CERTIFICATE_BASE64" | base64 --decode > certificate.p12
          security import certificate.p12 \
            -k $KEYCHAIN_PATH \
            -P "$MACOS_CERTIFICATE_PASSWORD" \
            -T /usr/bin/codesign \
            -T /usr/bin/productsign

          security list-keychain -d user -s $KEYCHAIN_PATH
          security set-key-partition-list \
            -S apple-tool:,apple: \
            -s \
            -k "$KEYCHAIN_PASSWORD" \
            $KEYCHAIN_PATH

          rm certificate.p12

      # --- Run GoReleaser ---
      - name: Run GoReleaser
        uses: goreleaser/goreleaser-action@v5
        with:
          distribution: goreleaser-pro
          version: latest
          args: release --clean
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          GORELEASER_KEY: ${{ secrets.GORELEASER_PRO_LICENSE }}
          MACOS_SIGN_IDENTITY: ${{ secrets.MACOS_SIGN_IDENTITY }}
          AC_API_KEY_ID: ${{ secrets.AC_API_KEY_ID }}
          AC_API_ISSUER_ID: ${{ secrets.AC_API_ISSUER_ID }}
          AC_API_KEY: ${{ secrets.AC_API_KEY }}

      # --- Linux Artifact Signing ---
      - name: Install cosign
        uses: sigstore/cosign-installer@v3

      - name: Sign Linux Artifacts
        env:
          COSIGN_YES: "true"
        run: |
          # Sign all Linux tarballs with keyless OIDC
          for file in dist/dotup_*_linux_*.tar.gz; do
            echo "Signing $file..."
            cosign sign-blob \
              --yes \
              --oidc-provider github \
              --bundle "${file}.bundle" \
              "$file"
          done

      # --- Upload Signatures to Release ---
      - name: Upload Cosign Bundles
        uses: softprops/action-gh-release@v1
        with:
          files: |
            dist/*.bundle
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

      # --- Cleanup ---
      - name: Clean up keychain
        if: always()
        run: |
          KEYCHAIN_PATH=$RUNNER_TEMP/app-signing.keychain-db
          if [ -f "$KEYCHAIN_PATH" ]; then
            security delete-keychain $KEYCHAIN_PATH
          fi
```

## Verification Instructions (for Users)

### macOS DMG Verification

```bash
# 1. Download DMG
curl -LO https://github.com/andreweick/dotup/releases/download/v0.1.0/dotup_0.1.0_darwin_arm64.dmg

# 2. Verify notarization (automatic on mount, but explicit check:)
spctl -a -vv -t install dotup_0.1.0_darwin_arm64.dmg
# Output: accepted
# source=Notarized Developer ID

# 3. Verify signature
codesign --verify --deep --strict /Volumes/DotUp\ 0.1.0/DotUp.app
# (no output = valid)

# 4. Check certificate details
codesign -dvv /Volumes/DotUp\ 0.1.0/DotUp.app
# Authority=Developer ID Application: Your Name (TEAMID)
# TeamIdentifier=TEAMID
```

### Linux Tarball Verification

```bash
# 1. Install cosign
go install github.com/sigstore/cosign/v2/cmd/cosign@latest

# 2. Download tarball and signature bundle
VERSION=0.1.0
ARCH=amd64  # or arm64
curl -LO https://github.com/andreweick/dotup/releases/download/v${VERSION}/dotup_${VERSION}_linux_${ARCH}.tar.gz
curl -LO https://github.com/andreweick/dotup/releases/download/v${VERSION}/dotup_${VERSION}_linux_${ARCH}.tar.gz.bundle

# 3. Verify signature (keyless)
cosign verify-blob \
  --bundle dotup_${VERSION}_linux_${ARCH}.tar.gz.bundle \
  --certificate-identity https://github.com/andreweick/dotup/.github/workflows/release.yaml@refs/tags/v${VERSION} \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  dotup_${VERSION}_linux_${ARCH}.tar.gz

# Output: Verified OK

# 4. Verify checksum
curl -LO https://github.com/andreweick/dotup/releases/download/v${VERSION}/checksums.txt
sha256sum --ignore-missing -c checksums.txt
# Output: dotup_0.1.0_linux_amd64.tar.gz: OK
```

## Release Checklist

### Pre-Release

- [ ] All tests passing (`go test ./...`)
- [ ] Version bumped in appropriate places
- [ ] CHANGELOG.md updated
- [ ] Documentation reviewed (README.md, SECURITY.md)
- [ ] Chezmoi version constant updated if needed
- [ ] Chezmoi checksums verified for all platforms

### Create Release

```bash
# 1. Create and push tag
VERSION=0.1.0
git tag -a v${VERSION} -m "Release v${VERSION}"
git push origin v${VERSION}

# 2. GitHub Actions will automatically:
#    - Build binaries for all platforms
#    - Create macOS app bundle
#    - Sign and notarize DMG
#    - Sign Linux tarballs with cosign
#    - Generate checksums
#    - Create GitHub release with all artifacts

# 3. Monitor workflow
open https://github.com/andreweick/dotup/actions
```

### Post-Release

- [ ] Download and test macOS DMG on clean machine
- [ ] Download and test Linux tarball
- [ ] Verify signatures (macOS codesign, Linux cosign)
- [ ] Test installation from release artifacts
- [ ] Announce release (Twitter, blog, etc.)
- [ ] Update Homebrew tap (if applicable)

## Installation Methods

### macOS DMG (Recommended)

```bash
# Download and mount
curl -LO https://github.com/andreweick/dotup/releases/download/v0.1.0/dotup_0.1.0_darwin_arm64.dmg
open dotup_0.1.0_darwin_arm64.dmg

# Drag DotUp.app to Applications
# Run from terminal:
/Applications/DotUp.app/Contents/MacOS/dotup
```

### Tarball (All Platforms)

```bash
# Download
VERSION=0.1.0
OS=linux  # or darwin
ARCH=amd64  # or arm64
curl -LO https://github.com/andreweick/dotup/releases/download/v${VERSION}/dotup_${VERSION}_${OS}_${ARCH}.tar.gz

# Extract
tar xzf dotup_${VERSION}_${OS}_${ARCH}.tar.gz

# Install
sudo mv dotup /usr/local/bin/

# Verify
dotup --version
```

### Homebrew (Future)

```bash
brew tap andreweick/tap
brew install dotup
```

### Go Install (For Development)

```bash
go install github.com/andreweick/dotup/cmd/dotup@latest
```

## Artifact Inventory (Per Release)

For each release (e.g., v0.1.0), the following artifacts are published:

```
dotup_0.1.0_darwin_amd64.tar.gz          # macOS Intel binary tarball
dotup_0.1.0_darwin_arm64.tar.gz          # macOS Apple Silicon binary tarball
dotup_0.1.0_darwin_arm64.dmg             # macOS DMG installer (signed & notarized)
dotup_0.1.0_linux_amd64.tar.gz           # Linux x86_64 binary tarball
dotup_0.1.0_linux_amd64.tar.gz.bundle    # Cosign signature bundle
dotup_0.1.0_linux_arm64.tar.gz           # Linux ARM64 binary tarball
dotup_0.1.0_linux_arm64.tar.gz.bundle    # Cosign signature bundle
checksums.txt                             # SHA256 checksums for all artifacts
```

## Troubleshooting Release Process

### Issue: Notarization Fails

```
Error: The software asset has failed the notarization checks.
```

**Solutions**:
1. Check hardened runtime enabled: `codesign -dvvv DotUp.app | grep runtime`
2. Ensure timestamp server used: `--timestamp` flag
3. Verify entitlements (if using): `codesign -d --entitlements - DotUp.app`
4. Check log: `xcrun notarytool log <submission-id> --api-key-id $AC_API_KEY_ID ...`

### Issue: Cosign Keyless Signing Fails in CI

```
Error: failed to get identity token: google: could not find default credentials
```

**Solutions**:
1. Ensure workflow has `id-token: write` permission
2. Use `--yes` flag to skip confirmation
3. Verify OIDC provider: `--oidc-provider github`
4. Check token issuer matches: `https://token.actions.githubusercontent.com`

### Issue: GoReleaser Pro License Error

```
Error: goreleaser-pro requires a valid license
```

**Solutions**:
1. Set `GORELEASER_KEY` secret in GitHub
2. Verify license at https://goreleaser.com/pro/
3. Use `distribution: goreleaser-pro` in action

---

## Summary

This release process provides:

✅ **Multi-platform Support**: macOS (Intel/ARM), Linux (x86_64/ARM64)
✅ **Security**: Code signing, notarization, cryptographic signatures
✅ **Automation**: Full CI/CD via GitHub Actions
✅ **Verifiability**: Users can verify authenticity of all artifacts
✅ **Professional Distribution**: DMG installers for macOS, tarballs for Linux
✅ **Supply Chain Security**: Cosign integration for SLSA compliance

The result is a production-grade release pipeline suitable for enterprise adoption.

---

**Previous**: [Part 4: Security & Error Handling](DOTUP-SPEC-PART4.md)
**Index**: [Part 1: Overview & Architecture](DOTUP-SPEC-PART1.md)
