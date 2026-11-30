Every desktop release has two apps. **Kopuz** is the native GPUI app; its
packages also install `kopuzd`, the music daemon it starts and talks to, and
`kopuzctl`. **Kopuz Legacy** is the previous Dioxus interface; it runs on the
same `kopuzd`, which its AppImage, macOS app, Windows installer and Flatpak
carry and its `.deb`, `.rpm` and AUR package take from the Kopuz package. Both
read the same library and settings. On the
[releases page](https://github.com/Kopuz-org/kopuz/releases) Kopuz is
`Kopuz_<version>_…` / `kopuz_<version>-1_amd64.deb`, and Kopuz Legacy is
`Kopuz-Legacy-<version>-…` / `kopuz-legacy_<version>_amd64.deb`. Android ships
the GPUI app, still named Kopuz.

## Cargo (crates.io)

The crates.io package is the old 0.16.0 and releases do not update it, so prefer
any other method here. To install it anyway:

```bash
cargo install --locked kopuz
```

## Homebrew (macOS)

Apple Silicon only. The cask lives in our tap:

```bash
brew install --cask kopuz-org/tap/kopuz
```

The build is signed ad-hoc rather than notarized, so Gatekeeper blocks the first
launch. Install with `--no-quarantine`, or clear the flag afterwards as
described in the [macOS](#macos) section:

```bash
brew install --cask --no-quarantine kopuz-org/tap/kopuz
```

## AUR (Arch Linux)

Install from the AUR using your preferred helper:

```bash
yay -S kopuz
# or
paru -S kopuz
```

Every release updates these on its own:

| Package             | What you get                                       |
| ------------------- | -------------------------------------------------- |
| `kopuz`             | Kopuz with `kopuzd`, built from the release source |
| `kopuz-bin`         | The same, from the release's prebuilt `.deb`       |
| `kopuz-legacy`      | Kopuz Legacy, built from source                    |
| `kopuz-nightly`     | Kopuz Nightly, built from the latest nightly tag   |
| `kopuz-nightly-bin` | Kopuz Nightly, from the nightly's prebuilt `.deb`  |

## Flatpak (Recommended)

Kopuz is on Flathub. You can also install it from our own Flatpak repository, or
build it yourself from source.

### Option 1: Install from Flathub (recommended)

```bash
flatpak install flathub moe.kopuz.kopuz
```

### Option 2: Install pre-built from our repository

```bash
flatpak install --user --or-update \
    https://kopuz-org.github.io/kopuz-flatpak/moe.kopuz.kopuz.flatpakref
```

### Option 3: Build from source manifest

#### Requirements

Make sure you have Rust and the Dioxus CLI installed. We recommend installing
`dioxus-cli` through your distro's package manager when available. If it's not
packaged for your distro, you can install it via Cargo as a fallback:

```bash
cargo install --locked dioxus-cli
```

Then build and install Kopuz:

```bash
git clone https://github.com/temidaradev/kopuz
cd kopuz
git submodule update --init --recursive
git submodule update --remote packaging/flatpak
flatpak-builder --user --install --force-clean \
  build-dir packaging/flatpak/moe.kopuz.kopuz.json
flatpak run moe.kopuz.kopuz
```

You can also click on the file and open it with an app provider, for example KDE
Discover.

## AppImage

> [!IMPORTANT]
> The Kopuz Legacy AppImage requires `webkit2gtk-4.1` and `gtk3` installed on
> your system. Those dependencies are **not** bundled. The system tray icon
> additionally needs the **appindicator** library (e.g.
> `libayatana-appindicator`); without it Kopuz runs fine but shows no tray icon.
>
> On most distros with a modern desktop environment, these are already present.
> You will need to install them manually if they are not yet installed.

On Arch-based distros, if the AppImage crashes with a `WebKitNetworkProcess`
error, either run it with:

```bash
LD_LIBRARY_PATH=/usr/lib ./Kopuz-Legacy-*.AppImage
```

Or create symlinks once (requires sudo):

```bash
sudo mkdir -p /usr/libexec/webkit2gtk-4.1
sudo ln -s /usr/lib/webkit2gtk-4.1/WebKitNetworkProcess /usr/libexec/webkit2gtk-4.1/
sudo ln -s /usr/lib/webkit2gtk-4.1/WebKitWebProcess /usr/libexec/webkit2gtk-4.1/
sudo ln -s /usr/lib/webkit2gtk-4.1/WebKitGPUProcess /usr/libexec/webkit2gtk-4.1/
```

## macOS

**Quarantine note:** If you downloaded a `.dmg` instead, macOS may block it. Run
once to clear the quarantine flag:

```bash
xattr -d com.apple.quarantine /Applications/Kopuz.app
```
