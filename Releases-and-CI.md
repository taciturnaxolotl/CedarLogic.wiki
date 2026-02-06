# Releases and CI/CD

CedarLogic uses GitHub Actions for automated builds, code signing, and releases.

## Automated Builds

Every release triggers builds for all three platforms:

| Platform | Runner | Output |
|----------|--------|--------|
| Windows | `windows-latest` | `CedarLogic-x.x.x-win32.exe` (NSIS installer) |
| macOS | `macos-26` | `CedarLogic-x.x.x-Darwin.dmg` (signed & notarized) |
| Linux | `ubuntu-24.04` | `CedarLogic-x.x.x-Linux.tar.gz` |

### Build Caching

The CI uses caching to speed up builds:

- **ccache/sccache**: Caches compiled object files
- **wxWidgets cache**: Caches the built wxWidgets library (`build/_deps`)

First builds take ~15-20 minutes. Subsequent builds with cache hits take ~3-5 minutes.

## macOS Code Signing & Notarization

macOS builds are automatically signed with a Developer ID certificate and notarized with Apple. This allows users to open the app without Gatekeeper warnings.

### Required Secrets

Add these to your GitHub repository (Settings → Secrets → Actions):

| Secret | Description |
|--------|-------------|
| `APPLE_CERTIFICATE_BASE64` | Developer ID certificate (.p12) encoded in base64 |
| `APPLE_CERTIFICATE_PASSWORD` | Password for the .p12 file |
| `APPLE_ID` | Apple ID email for notarization |
| `APPLE_ID_PASSWORD` | App-specific password (generate at appleid.apple.com) |
| `APPLE_TEAM_ID` | Your Apple Developer Team ID |

### Exporting Your Certificate

1. Open Keychain Access
2. Find your "Developer ID Application" certificate
3. Export as .p12 with a password
4. Encode for GitHub: `base64 -i certificate.p12 | pbcopy`

### Manual Signing & Notarization

If you need to sign and notarize manually (without CI):

```bash
# Sign the app bundle with hardened runtime
codesign --force --deep \
    --sign "Developer ID Application: Your Name (TEAMID)" \
    --options runtime \
    --timestamp \
    build/CedarLogic.app

# Create DMG
cd build && cpack -G DragNDrop && cd ..

# Sign the DMG
codesign --force \
    --sign "Developer ID Application: Your Name (TEAMID)" \
    --timestamp \
    build/CedarLogic-*.dmg

# Submit for notarization
xcrun notarytool submit build/CedarLogic-*.dmg \
    --apple-id "your@email.com" \
    --team-id "TEAMID" \
    --password "app-specific-password" \
    --wait

# Staple the notarization ticket
xcrun stapler staple build/CedarLogic-*.dmg
```

**Important flags:**
- `--options runtime` enables hardened runtime (required for notarization)
- `--timestamp` adds a secure timestamp (required for notarization)
- `--deep` signs nested code (frameworks, helpers)

## Auto-Updates

CedarLogic supports automatic updates on macOS and Windows using [Sparkle](https://sparkle-project.org/) and [WinSparkle](https://winsparkle.org/).

### How It Works

1. On app launch, the updater checks the appcast URL
2. If a newer version exists, a dialog prompts the user
3. User clicks "Install Update" → downloads → installs → relaunches

The appcast is hosted on GitHub Pages at:
`https://taciturnaxolotl.github.io/CedarLogic/appcast.xml`

### Sparkle Keys Setup

Sparkle uses EdDSA signatures to verify updates. Generate keys **once** and store them securely:

```bash
# Download Sparkle tools
SPARKLE_VERSION="2.6.4"
mkdir -p ~/.sparkle-tools
cd ~/.sparkle-tools
curl -L "https://github.com/sparkle-project/Sparkle/releases/download/${SPARKLE_VERSION}/Sparkle-${SPARKLE_VERSION}.tar.xz" | tar -xJ

# Generate keys (outputs public and private keys)
./bin/generate_keys
```

Add both keys to GitHub Secrets (Settings → Secrets → Actions):

| Secret | Description |
|--------|-------------|
| `SPARKLE_ED_PUBLIC_KEY` | Public key for verifying updates (passed to CMake, embedded in `Info.plist`) |
| `SPARKLE_ED_PRIVATE_KEY` | Private key for signing release binaries (used by CI to sign DMG/EXE) |

**How it works:**
1. CI passes the public key to CMake: `-DSPARKLE_ED_PUBLIC_KEY="..."`
2. CMake substitutes it into `res/macos/Info.plist.in` template
3. The app bundle's `Info.plist` contains the key for verifying updates
4. CI signs the macOS DMG with the private key using Sparkle's `sign_update` tool

> [!NOTE]
> Windows builds use WinSparkle, which doesn't support EdDSA signatures. Windows updates are served from the same appcast but without signature verification.

### GitHub Pages Setup

1. Go to repository Settings → Pages
2. Source: "Deploy from a branch"
3. Branch: `master`, folder: `/docs`
4. Save

The CI automatically updates `docs/appcast.xml` when a release is published.

## Creating a Release

1. Update version in `CMakeLists.txt`:
   ```cmake
   project(CedarLogic VERSION 2.4.0)
   ```

2. Commit and push the version change

3. Create a GitHub Release:
   - Go to Releases → "Draft a new release"
   - Create a new tag (e.g., `v2.4.0`)
   - Write release notes
   - Publish

4. GitHub Actions will:
   - Build all platforms
   - Sign and notarize macOS build
   - Upload artifacts to the release
   - Update the appcast for auto-updates

## Workflow File

The CI configuration is in `.github/workflows/release.yml`.

### Manual Trigger

You can trigger a build manually:
1. Go to Actions → "Release Build"
2. Click "Run workflow"
3. Optionally specify a version tag

This is useful for testing builds without creating a release.
