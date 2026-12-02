<p align="center">
  <img src="docs/assets/icon.png" width="112" height="112" alt="OpenFortiMac app icon: a green shield with a check on a dark tile">
</p>

<h1 align="center">OpenFortiMac</h1>

<p align="center"><strong>Fortinet SSL VPN from the macOS menu bar, powered by openfortivpn.</strong></p>

<p align="center">
  <a href="https://github.com/rempairamore/OpenFortiMac/releases/latest"><img src="https://img.shields.io/github/v/release/rempairamore/OpenFortiMac?color=30a14e&label=release" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-13%2B-24292f" alt="Requires macOS 13 or later">
  <img src="https://img.shields.io/badge/Universal-Apple%20silicon%20%7C%20Intel-24292f" alt="Universal binary for Apple silicon and Intel">
  <img src="https://img.shields.io/badge/brew-rempairamore%2Ftap%2Fopenfortimac-ef9f27" alt="Install with Homebrew: rempairamore/tap/openfortimac">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-e76f42" alt="License: GPL-3.0"></a>
</p>

<p align="center">
  <img src="docs/assets/openfortimac-panel-demo.gif" width="356" alt="Click the OpenFortiMac shield in the menu bar, then Connect on a server: an orange dot pulses on the shield while connecting, then the shield turns green and the panel shows the tunnel's IP address and traffic">
</p>

OpenFortiMac puts your FortiGate SSL VPNs in the menu bar. Add a server once, then click **Connect**: no terminal window, no environment variables, no password typed every time. It drives [openfortivpn](https://github.com/adrienverge/openfortivpn), the open source client for Fortinet gateways, and keeps your passwords in the macOS Keychain.

## Features

- **One click.** Hover a server and click **Connect**. When something goes wrong, the reason stays in the panel, with a button to the log or to the server's settings.
- **Two-factor codes and single sign-on.** Type a FortiToken, email or SMS code right in the panel, or sign in through your company's login page in the browser (SAML).
- **Self-signed gateways.** OpenFortiMac shows who the certificate belongs to and its fingerprint, and trusts it with one click once you have checked it.
- **Passwords in the Keychain.** Never in a file, and never shown again.
- **Know what's going on.** While connected, the panel shows the tunnel's IP address, the data received and sent, and the gateway. Banners tell you about a VPN left running by a crash, a newer release or a problem in the configuration file.
- **Clean exits.** Quitting, logging out or a Homebrew update disconnect first, so openfortivpn puts your routes and DNS back.
- **Your servers, anywhere.** Duplicate a server, or export them all to another Mac. Exported files never contain passwords.
- **Light, Dark and Dracula.** Three themes, and the app in English or Italian.

## Install

### Homebrew

```sh
brew install --cask rempairamore/tap/openfortimac
```

Homebrew also installs [openfortivpn](https://formulae.brew.sh/formula/openfortivpn). Then open **OpenFortiMac** from Applications.

### Download

1. Install openfortivpn: `brew install openfortivpn`.
2. From the [latest release](https://github.com/rempairamore/OpenFortiMac/releases/latest), download `OpenFortiMac_v<version>.dmg`. The same app runs on Apple silicon and Intel Macs.
3. Open it and drag **OpenFortiMac** into **Applications**.

> [!NOTE]
> OpenFortiMac is not notarized by Apple, so macOS stops it the first time you open it. Open **System Settings → Privacy & Security**, click **Open Anyway**, and open OpenFortiMac again. You only do this once.

### Allow openfortivpn to run as root

openfortivpn needs root to create the tunnel. The first time you open OpenFortiMac, it shows **Settings → Permission**: click **Set Up…** and enter your administrator password, once. The app writes this rule to `/etc/sudoers.d/openfortimac`, checked with `visudo`, owned by root and read-only:

```
YOUR_USERNAME ALL = (root) NOPASSWD: /opt/homebrew/bin/openfortivpn
```

**Remove** in the same place deletes it, and **Update…** fixes it after openfortivpn moves.

> [!IMPORTANT]
> With this rule, any program running as your user can start openfortivpn as root without a password, and `/opt/homebrew` is writable by your user. This is the usual trade-off of openfortivpn apps: remove the rule if you stop using OpenFortiMac.

<details>
<summary><strong>Set up the rule by hand</strong></summary>

```sh
sudo visudo -f /etc/sudoers.d/openfortimac
```

Add this line, with your macOS username:

```
YOUR_USERNAME ALL = (root) NOPASSWD: /opt/homebrew/bin/openfortivpn
```

The path is `/opt/homebrew/bin/openfortivpn` on Apple silicon and `/usr/local/bin/openfortivpn` on Intel Macs. `which openfortivpn` tells you yours.

</details>

## Quick start

### Add a server

1. Click the shield in the menu bar, then **+** at the bottom of the panel.
2. Enter a **Name**, the **Host** and **Port** of your FortiGate, your **Username** and **Password**, and pick an icon.
3. Click **Add**. The server appears in the panel; hover it and click **Connect**.

If you can log in to the gateway's web portal at `https://vpn.example.com/something`, your gateway uses a realm: put `something` in **Advanced → Realm**.

### Two-factor codes

When the gateway asks for a code, the panel shows a **Two-factor code** field: type it and click **Send**. Gateways with FortiToken Mobile usually send an approval request to your phone instead. To always type the code yourself, edit the server and set **Advanced → One-time code** to **Ask when connecting**.

### Single sign-on

For gateways that sign you in through your company's login page, edit the server and turn on **Advanced → Single sign-on (SAML)**. On **Connect**, the sign-in page opens in your browser and the VPN connects when you are done. No username or password is saved for that server.

### Self-signed gateways

openfortivpn refuses a certificate that is not signed by a trusted authority. The panel then shows who the certificate belongs to, its sha256 fingerprint and a **Trust this certificate…** button. Confirm only if the fingerprint is the one your administrator gave you: it is saved in the server's **Advanced → Certificate**.

## A quick tour

<p align="center">
  <img src="docs/assets/openfortimac-themes.png" width="760" alt="The panel in the three themes: Light while it waits for a two-factor code, Dark while connected, Dracula with a notice about a VPN left running and one about an update">
</p>

- **The panel** shows the current server and its time at the top, with **Disconnect** (⌘D), then your servers. At the bottom: add a server, **Settings** (⌘,), the log, the version and quit (⌘Q). Right-click the menu bar icon for a short menu with the same actions.
- **The menu bar icon** is a shield: with a small ring when there is no VPN, with an orange dot that pulses while connecting, green with a check when connected. macOS notifications tell you when a VPN connects, drops or fails.
- **Settings → Servers** lists your servers: double-click to edit, drag to reorder, right-click to duplicate. The **…** button imports and exports them.
- **Settings → Permission** sets up, updates or removes the sudo rule.
- **Settings → General** has the openfortivpn path, **Launch at Login**, the **Theme** and **Language**, and the update check: once a day OpenFortiMac asks GitHub for the latest release and tells you when there is a newer one. It never downloads anything by itself.
- **Settings → Log** shows what openfortivpn prints, live. You can search it, **Copy** it or **Save…** it to a file.

## Update

```sh
brew upgrade --cask rempairamore/tap/openfortimac
```

If you downloaded the DMG, drag the new OpenFortiMac into **Applications** and replace the old one. Your servers, passwords and settings are kept.

The first time you connect after an update, macOS asks for your login password to let OpenFortiMac read **OpenFortiMac passwords** in the Keychain. Type it and choose **Always Allow**; with **Allow** it would ask at every connection. This comes back once per update: without an Apple developer account, macOS ties the permission to the exact build of the app, and every release is a new build.

## Uninstall

```sh
brew uninstall --zap --cask rempairamore/tap/openfortimac
```

`--zap` also removes the sudo rule (Homebrew asks for your password), your servers and the preferences. Without it they stay, on purpose: Homebrew runs the same steps when it updates the app. To keep your servers but drop the rule, click **Remove** in **Settings → Permission** first.

Without Homebrew: click **Remove** in **Settings → Permission**, quit OpenFortiMac and drag it from **Applications** to the Trash. Then, if you want, delete `~/Library/Application Support/OpenFortiMac`, run `defaults delete rempairamore.OpenFortiMac`, and remove **OpenFortiMac passwords** in **Keychain Access**.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| *"OpenFortiMac" can't be opened* or *is damaged* | Open **System Settings → Privacy & Security** and click **Open Anyway**. |
| *openfortivpn not found* | Install it with `brew install openfortivpn`, or set its path in **Settings → General**. |
| *Administrator permission not set up* | The sudo rule is missing or points to another openfortivpn: **Settings → Permission → Set Up…** (or **Update…**). |
| *Authentication failed* | Check the username and password. If the web portal address ends with a name, put it in **Advanced → Realm**. |
| *Two-factor code missing* | Connect again and type the code in the panel. If the field never appears, set **Advanced → One-time code** to **Ask when connecting**. |
| *Certificate not trusted* | See [Self-signed gateways](#self-signed-gateways). |
| *A VPN is still running* | openfortivpn survived a crash or a forced quit. Click **Stop it**: routes and DNS go back to normal. |
| *Some servers were left out* or *config.json could not be read* | There is a mistake in `config.json`. Your file is safe: see [Configuration file](#configuration-file). |
| The Keychain asks for your password after an update | Choose **Always Allow**. See [Update](#update). |
| A connection fails for another reason | The reason is in the panel; **Show log** opens the details. |

## Good to know

- OpenFortiMac connects one VPN at a time.
- Single sign-on needs openfortivpn 1.23 or later and port 8020 free on your Mac: openfortivpn waits for the browser there.
- The password goes to openfortivpn in a temporary file readable only by you, deleted as soon as openfortivpn has read it.
- OpenFortiMac is signed with its own certificate, "OpenFortiMac Self-Signed", not with an Apple one, and it is not notarized. That is why macOS asks you to confirm the first launch and the Keychain access after each update.

<details id="configuration-file">
<summary><strong>Configuration file</strong></summary>

Your servers are in `~/Library/Application Support/OpenFortiMac/config.json`. You can edit them in Settings or by hand:

```json
{
    "servers": [
        {
            "id": "office-1",
            "name": "Office VPN",
            "host": "vpn.company.com",
            "port": 443,
            "username": "john.doe",
            "realm": "staff",
            "min_tls": "1.2",
            "one_time_code": "ask"
        },
        {
            "id": "customer-1",
            "name": "Customer",
            "host": "ssl.customer.example",
            "port": 443,
            "single_sign_on": true
        }
    ],
    "openfortivpn_path": "/opt/homebrew/bin/openfortivpn"
}
```

Only `name`, `host` and `username` are required (`username` is not needed with `single_sign_on`); `port` defaults to 443. `id` ties a server to its password in the Keychain: leave it out in a server you write by hand and the app adds one. Passwords never go in this file: a `"password"` you add by hand is moved to the Keychain and removed from the file the next time the app starts.

| Key | In the editor | Meaning |
| --- | --- | --- |
| `trusted_cert` | Certificate | sha256 fingerprint of a self-signed gateway's certificate |
| `realm` | Realm | Only if your FortiGate uses realms: the web portal address ends with the realm name, for example `https://vpn.company.com/staff` |
| `one_time_code` | One-time code | `"ask"` to always type the two-factor code instead of approving on the phone |
| `min_tls` | Minimum TLS | `"1.0"`, `"1.1"`, `"1.2"` or `"1.3"`, for old gateways that need less than the system default |
| `single_sign_on` | Single sign-on (SAML) | `true` to sign in through the browser |

If the file has a mistake, nothing is lost: a server with a problem is left out and the others load, and before changing anything the app keeps a copy of your file next to it as `config.backup-….json`. A notice in the panel and in Settings takes you to it.

</details>

<details>
<summary><strong>What OpenFortiMac puts on your Mac</strong></summary>

- `/Applications/OpenFortiMac.app`, the menu bar app.
- The sudo rule `/etc/sudoers.d/openfortimac`, written when you click **Set Up…** in **Settings → Permission**.
- Your servers: `~/Library/Application Support/OpenFortiMac/config.json`, and `config.backup-….json` next to it if the file ever had a mistake.
- Preferences (theme, language, update check): `~/Library/Preferences/rempairamore.OpenFortiMac.plist`.
- One Keychain item, **OpenFortiMac passwords**, with the passwords of all your servers. Versions before 1.4.2 kept one `com.openfortimac.vpn` item per server; each moves into the new one the first time its server connects.

`brew uninstall --zap` removes all of them except the Keychain item.

</details>

<details>
<summary><strong>Verify your download</strong></summary>

Releases are built by [GitHub Actions](.github/workflows/release.yml) from the tagged commit, not on a developer's Mac. Each release lists the DMG's SHA-256, which Homebrew checks before installing, and a VirusTotal report. To check that the DMG you downloaded is exactly the one built from this repository, with the [GitHub CLI](https://cli.github.com):

```sh
gh attestation verify OpenFortiMac_v<version>.dmg -R rempairamore/OpenFortiMac
```

The app is signed with the certificate "OpenFortiMac Self-Signed", SHA-1 `7F:43:4F:39:7A:3D:70:CD:9A:0E:9F:74:C0:5D:30:E8:08:04:F1:AA`. Check it with `codesign -dvv /Applications/OpenFortiMac.app`.

</details>

## For developers

### Build it yourself

You need macOS 13 or later, Xcode 26 or later and openfortivpn.

```sh
git clone https://github.com/rempairamore/OpenFortiMac.git
cd OpenFortiMac
./build_dmg.sh
```

`build_dmg.sh` builds a Universal app (`arm64` + `x86_64`) and packs it into `OpenFortiMac_v<version>.dmg`. It signs with the "OpenFortiMac Self-Signed" certificate when it is in your keychain, and ad hoc otherwise.

### Release a new version

1. Raise `MARKETING_VERSION` in Xcode and add a `## v1.2.3` section to `CHANGELOG.md`.
2. Merge to `main`.

When `main` gets a version without a tag, the [release workflow](.github/workflows/release.yml) builds the Universal DMG on GitHub's Macs, checks its signature, attests its build provenance, scans it with [VirusTotal](https://www.virustotal.com) and publishes the release, with the changelog section as notes. Then it opens and merges a pull request in [rempairamore/homebrew-tap](https://github.com/rempairamore/homebrew-tap) that updates `Casks/openfortimac.rb`, once `brew style` and `brew audit` pass.

Pull requests only build the DMG. A tag like `v1.2.3-rc.1` publishes a prerelease and leaves Homebrew alone.

| Repository secret | Used for |
| --- | --- |
| `SIGNING_CERT_P12`, `SIGNING_CERT_PASSWORD` | The signing certificate (the `.p12` in base64, and its password). Releases fail without them; the workflow also checks the certificate's SHA-1 against `EXPECTED_CERT_SHA1` |
| `VIRUSTOTAL_API_KEY` | The VirusTotal scan |
| `HOMEBREW_TAP_TOKEN` | Updating the tap: a fine-grained token with write access to **Contents** and **Pull requests** of `rempairamore/homebrew-tap` only |

### Where things are

```
OpenFortiMac/                 The app
  AppDelegate.swift           Menu bar item, popover, Settings window, quitting
  MenuPanelView.swift         The panel
  PanelViewModel.swift        State and actions behind the panel
  SettingsView.swift          Settings window and server editor
  VPNManager.swift            Runs openfortivpn, reads its output, codes and sign-in
  OpenfortivpnConfig.swift    The configuration file handed to openfortivpn
  SudoersManager.swift        The sudo rule
  KeychainHelper.swift        Passwords in the Keychain
  ConfigManager.swift         config.json, its backups and checks
  Models.swift                Servers and settings
  LeftoverTunnels.swift       VPNs left running by an earlier session
  UpdateChecker.swift         The daily check for a newer release
  StatusIcon.swift            The menu bar icon
  AppTheme.swift              Light, Dark and Dracula
  AppLanguage.swift           English and Italian
  OpenFortiMacApp.swift       Entry point: sets the language before anything is shown
  Notifications.swift         Names of the messages the parts of the app send each other
  Localizable.xcstrings       Every text of the interface, with its Italian translation
build_dmg.sh                  Universal build, signing, DMG
scripts/make_panel_demo.py    Draws the pictures of this README from the app's real views
scripts/make_icons.py         Draws every size of the app icon from scripts/icon/app-icon.svg
docs/                         The website, openfortimac.invoca.me
.github/workflows/            Release, Homebrew tap update, CodeQL
CHANGELOG.md                  Release notes, one section per version
```

To redraw the pictures after a change to the panel, and the icon after a change to its drawing:

```sh
uv run --with pillow scripts/make_panel_demo.py
uv run --with playwright scripts/make_icons.py
```

## License

OpenFortiMac is free software, released under the [GNU General Public License v3.0](LICENSE). Security issues: see [SECURITY.md](SECURITY.md).

openfortivpn is a separate project under its own license; Homebrew installs it from its own formula. Fortinet, FortiGate and FortiToken are trademarks of Fortinet, Inc. OpenFortiMac is not affiliated with Fortinet.
