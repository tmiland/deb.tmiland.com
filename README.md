# deb.tmiland.com

[![Update apt repo](https://github.com/tmiland/deb.tmiland.com/actions/workflows/update-repo.yml/badge.svg)](https://github.com/tmiland/deb.tmiland.com/actions/workflows/update-repo.yml)

A personal APT repository for **Debian and Ubuntu (`amd64`)** that tracks a curated
set of applications and packages the latest upstream releases — either native `.deb`
release assets or AppImages repackaged as `.deb`. The repository is regenerated,
signed and published **hourly** by GitHub Actions, and served via GitHub Pages.

## Usage

Add the repository and its signing key:

```shell
sudo curl -SsL -o /etc/apt/sources.list.d/tmiland.list https://deb.tmiland.com/debian/tmiland.list
curl -SsL https://deb.tmiland.com/debian/KEY.gpg | gpg --dearmor | sudo tee /usr/share/keyrings/tmiland-archive-keyring.gpg >/dev/null
sudo apt update
```

Install any package from the [list below](#supported-software), e.g.:

```shell
sudo apt install screencloud
```

Updates arrive through the normal `apt upgrade`; remove a package with
`sudo apt remove <package-name>`.

<details>
<summary>Verify the signing key</summary>

Key fingerprint: `7C44CFE8E3B971486A2E0A280A2998CB2E6D61E0`

</details>

## Supported Software

The software below can be installed, updated and removed using this repository:

| Source   | Package Name   | Description   |
| :------: | :------------- | :------------ |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/AppFlowy-IO/AppFlowy) | `AppFlowy` | <i>An Open Source Alternative to Notion</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/balena-io/etcher) | `balena-etcher` | <i>Flash OS images to SD cards and USB drives, safely and easily.</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/sharkdp/bat) | `bat` | <i>cat(1) clone with wings.</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/bitwarden/clients) | `bitwarden` | <i>A secure and free password manager for all of your devices.</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/usebruno/bruno) | `bruno` | <i>Opensource API Client for Exploring and Testing APIs</i> |
| [<img src="./img/direct.png" align="top" width="20" />](https://discord.com) | `discord` | <i>Chat for Communities and Friends</i> |
| [<img src="./img/debian.png" align="top" width="20" />](https://wiki.debian.org/Teams/Dpkg) | `dpkg` | <i>Debian package management system</i> |
| [<img src="./img/debian.png" align="top" width="20" />](https://wiki.debian.org/Teams/Dpkg) | `dpkg-repack` | <i>Debian package archiving tool</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/jgraph/drawio-desktop) | `draw.io` | <i>draw.io desktop</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/muesli/duf) | `duf` | <i>Disk Usage/Free Utility</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/junegunn/fzf) | `fzf` | <i>Command-line fuzzy finder</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/desktop-plus/desktop-plus) | `github-desktop` | <i>GitHub Desktop fork with advanced functionality and improvements.</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/tmiland/GNU-IceCat) | `gnu-icecat` | <i>GNU version of the Firefox browser, built from the gnuzilla source tree</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/block/goose) | `goose` | <i>Goose App</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/gohugoio/hugo) | `hugo` | <i>A fast and flexible Static Site Generator written in Go.</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/vercel/hyper) | `hyper` | <i>A terminal built on web technologies</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/WerWolv/ImHex) | `ImHex` | <i>ImHex Hex Editor</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/laurent22/joplin) | `joplin` | <i>Joplin for Desktop</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/ilya-zlobintsev/LACT) | `lact` | <i>Linux GPU Configuration And Monitoring Tool (Debian 13 build)</i> |
| [<img src="./img/direct.png" align="top" width="20" />](https://codeberg.org/OpenRGB/hidapi-hotplug) | `libhidapi-hotplug-hidraw0` | <i>Multi-Platform library for communication with HID devices with hotplug support (hidraw backend)</i> |
| [<img src="./img/direct.png" align="top" width="20" />](https://codeberg.org/OpenRGB/hidapi-hotplug) | `libhidapi-hotplug-libusb0` | <i>Multi-Platform library for communication with HID devices with hotplug support (libusb backend)</i> |
| [<img src="./img/direct.png" align="top" width="20" />](http://search.cpan.org/dist/Term-Spinner-Color/) | `libterm-spinner-color-perl` | <i>A terminal spinner/progress bar with Unicode, color, and no non-core dependencies.</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/mmaher88/logitune) | `logitune` | <i>Logitech device configurator for Linux</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/harry0703/MangoDisk) | `mango-disk` | <i>MangoDisk cross-platform disk space manager</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/marktext/marktext) | `marktext` | <i>A simple and elegant open-source markdown editor that focused on speed and usability.</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/tmiland/nextcloud-desktop-deb) | `nextcloud-desktop` | <i>Nextcloud desktop synchronization client (repackaged from upstream [nextcloud/desktop](https://github.com/nextcloud/desktop) AppImage)</i> |
| [<img src="./img/direct.png" align="top" width="20" />](https://opencode.ai) | `opencode` | <i>The open source coding agent.</i> |
| [<img src="./img/direct.png" align="top" width="20" />](https://codeberg.org/OpenRGB/OpenRGB) | `openrgb` | <i>Open source RGB lighting control</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/jgm/pandoc) | `pandoc` | <i>general markup converter</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/tmiland/pixelflasher-deb) | `pixelflasher` | <i>Android firmware flashing GUI for Pixel devices (repackaged from upstream [badabing2005/PixelFlasher](https://github.com/badabing2005/PixelFlasher) standalone build)</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/ProtonMail/proton-bridge) | `protonmail-bridge` | <i>Proton Mail Bridge is a desktop application that runs in the background, encrypting and decrypting messages as they enter and leave your computer.</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/ROCm/rocm-cli) | `rocm-cli` | <i>AMD ROCm command-line interface for GPU management and diagnostics.</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/rustdesk/rustdesk) | `rustdesk` | <i>A remote control software.</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/tmiland/screencloud-deb) | `screencloud` | <i>Easy to use screenshot sharing tool (repackaged from upstream [olav-st/screencloud](https://github.com/olav-st/screencloud) AppImage)</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/bryanroscoe/shield_optimizer) | `shield-optimizer` | <i>Debloat and tune Android TV devices via ADB.</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/siyuan-note/siyuan) | `siyuan` | <i>From thought to insight, with agents</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/badaix/snapweb) | `snapweb` | <i>Web client for Snapcast</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/KRTirtho/spotube) | `spotube` | <i>Open source extensible music streaming platform and app, based on BYOMM (Bring your own music metadata) concept</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/mfat/sshpilot) | `sshpilot` | <i>modern, lightweight SSH connection manager</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/Stirling-Tools/Stirling-PDF) | `stirling-pdf` | <i>Stirling-PDF Desktop Application</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/Eugeny/tabby) | `tabby-terminal` | <i>A terminal for a modern age</i> |
| [<img src="./img/github.png" align="top" width="20" />](https://github.com/tmiland/TeamSpeak3-Client) | `teamspeak3-client` | <i>VoIP chat for online gaming</i> |
| [<img src="./img/direct.png" align="top" width="20" />](https://www.teamviewer.com) | `teamviewer` | <i>Remote control solution</i> |

**Legend**

- <img src="./img/github.png" align="top" width="16" /> managed from GitHub releases
- <img src="./img/debian.png" align="top" width="16" /> Debian packages
- <img src="./img/direct.png" align="top" width="16" /> other source

> Packages whose payload exceeds 25 MB are published as small **install-stubs**:
> `apt install` fetches a tiny control-only package whose `postinst` downloads and
> installs the real `.deb` from the release at install time. This keeps the Git
> repository within GitHub Pages size limits.

## Managing packages

Each tracked package is a declarative config in `packages/<name>.pkg` (a TOML subset):

```toml
repo = 'owner/name'        # GitHub repo that publishes releases
asset = 'pkg_.*_all\.deb'  # regex matching the .deb release asset
name = 'apt-name'          # optional: apt package name (defaults to the file name)
package = 'apt-name'       # optional: override apt package name (stub repacks)
keep_versions = 2          # optional: keep only the newest N debs
summary = '...'            # optional: description injected into stubs with an empty upstream control
hide = 'app.desktop'       # optional: desktop file(s) to hide after install (keep a single launcher)
source = 'url'             # optional: track a direct-download URL instead of GitHub releases
```

To add an app: drop a new `.pkg` in `packages/` and commit — the
[update workflow](.github/workflows/update-repo.yml) picks it up on the next run
(hourly, or manually via *Actions → Update apt repo → Run workflow*).

When picking an asset, stable releases are preferred: an asset from a prerelease
(nightly, test build) is only used when no stable release provides a match.

The workflow checks every package, downloads new versions, regenerates and signs the
repo metadata, smoke-tests it with apt, and pushes to `master` (served via GitHub
Pages). Use `--force <name>` or `--force all` to rebuild a package (or every package)
even when it is already up to date, e.g. after a change to the stub `postinst`.

One package is special:

- **gnu-icecat** — built from source, not repackaged: [tmiland/GNU-IceCat](https://github.com/tmiland/GNU-IceCat)
  runs `makeicecat` on the Mozilla Firefox ESR source tree, compiles it on Debian 12
  and publishes the resulting `.deb` as a release asset. The deb is ~100 MB, so this
  repo serves a small install-stub that downloads the real package and verifies its
  published `sha256` during install; the browser lands a moment after `apt` returns,
  and the install log is `/tmp/debtmp.log`. Needs Debian 12/13 or a current
  Ubuntu/Mint (glibc 2.36 floor).

  A release is only rebuilt when GNU moves `gnuzilla` forward; a `gnuN`-revision
  rebuild of the same Firefox version is picked up with `update-repo.sh --force gnu-icecat`.

  As an actively maintained alternative in the same spirit (libre, privacy-hardened,
  no telemetry), [LibreWolf](https://librewolf.net) also has an official signed apt
  repository:

  ```shell
  sudo apt update && sudo apt install extrepo -y
  sudo extrepo enable librewolf
  sudo apt update && sudo apt install librewolf -y
  ```

## Credits

- [assafmo/ppa](https://github.com/assafmo/ppa)
- [Hosting your own PPA repository on GitHub](https://assafmo.github.io/2019/05/02/ppa-repo-hosted-on-github.html)

**Full write-up on the blog:** <https://tmiland.com/deb-tmiland-com/>

## Donations

<a href="https://coindrop.to/tmiland" target="_blank"><img src="https://coindrop.to/embed-button.png" style="border-radius: 10px; height: 57px !important;width: 229px !important;" alt="Coindrop.to me"></img></a>

## License

[MIT License](https://github.com/tmiland/deb.tmiland.com/blob/master/LICENSE)
