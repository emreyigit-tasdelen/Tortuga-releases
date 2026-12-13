# Tortuga

**English** · [Türkçe](README.tr.md)

**One terminal for connecting to network devices, reading their output and auditing configs.**
SSH, Telnet and serial console in the same window. Command output turns into tables, and risky settings are flagged automatically.

[**⬇ Download the latest version**](../../releases/latest)  ·  [Release history](../../releases)  ·  [Installation](#installation)  ·  [Security](#how-are-updates-secured)

> The interface is available in English and Turkish (Settings → Language). Windows and macOS (Apple Silicon).

![Two SSH sessions side by side and the saved session tree](https://raw.githubusercontent.com/emreyigit-tasdelen/Tortuga-releases/gorseller/02-terminal.png)

## What does it do?

### Analyzes output and audits configs

Inspects session output, pasted text or a file with one click. It recognizes the device type, turns `show` output into filterable tables, and points to the exact line of problems such as open Telnet, default SNMP communities, reversible passwords and faulty ports. You can also compare two configs.

Table and audit support: Cisco IOS / IOS-XE, Aruba AOS-CX, Aruba AOS 8, Juniper Junos. Ruijie RGOS has audit rules and a command dictionary.

![Audit findings and tables built from show output](https://raw.githubusercontent.com/emreyigit-tasdelen/Tortuga-releases/gorseller/04-analiz.png)

### Completes commands for you

The command bar adapts its language to the device you're connected to, with completion, annotated suggestions and abbreviation expansion. You can send the same command to several sessions and save frequent steps as macros.

![Annotated completion suggestions in the command bar](https://raw.githubusercontent.com/emreyigit-tasdelen/Tortuga-releases/gorseller/03-komut-cubugu.png)

### All your connections in one place

SSH (password, private key, legacy algorithms for older devices), Telnet, serial (baud rate is detected automatically on USB console cables), Rlogin, SUPDUP, Raw and Bare SSH. Organize sessions into folders; passwords stay in the operating system's keychain. You can import your PuTTY sessions.

![Protocol selection and saved sessions in folders](https://raw.githubusercontent.com/emreyigit-tasdelen/Tortuga-releases/gorseller/01-baglanti.png)

### Scans the network

Finds live hosts in an IP, subnet (CIDR) or IPv6 range with response time, MAC address, likely vendor and DNS/NetBIOS name. An optional TCP port scan follows (ready-made lists, custom ports or all 1–65535). Export to CSV, or right-click a host to open an SSH/Telnet session.

![IP scan results with open ports](https://raw.githubusercontent.com/emreyigit-tasdelen/Tortuga-releases/gorseller/05-ip-tarama.png)

### Opens databases and documents

A built-in SQL editor for SQLite, PostgreSQL, MySQL/MariaDB and SQL Server: browse and edit tables, run SQL, view the structure. Remote servers can be reached through an open SSH session. Markdown and text documents (runbooks, notes) open in their own tab with tables, callouts and Mermaid diagrams.

![SQLite table view](https://raw.githubusercontent.com/emreyigit-tasdelen/Tortuga-releases/gorseller/06-sql.png)

![Markdown runbook in the document viewer](https://raw.githubusercontent.com/emreyigit-tasdelen/Tortuga-releases/gorseller/07-belge.png)

### And for everyday work

- Tabs and horizontal/vertical split view; split panes appear as sub-tabs
- SFTP file panel
- Port forwarding (`-L`, `-R`, `-D`) and jump host; tunnels can be added while the session is open
- Serial sessions reconnect by themselves when the cable is plugged back in
- Telnet line mode (LINEMODE) for local line editing
- Status bar with connection, detected device type, latency and logging at a glance, plus Tortuga's own CPU and memory use
- Latency (ms) of every open SSH and Telnet session in the sidebar
- Session logging and history
- Themes, shortcuts, low memory mode

<sub>The sessions in the screenshots are sample data, and the connected device is a test simulator.</sub>

## Installation

**Windows**

1. Download `Tortuga_<version>_x64-setup.exe` from the [latest release](../../releases/latest) page. An `.msi` is also available for mass deployment.
2. Run the file.
3. If you see the "Windows protected your PC" warning, choose **More info → Run anyway**. The warning appears because the installer isn't signed with a code signing certificate yet.
   - No **Run anyway** button? Right-click the file → **Properties** → check **Unblock** at the bottom → **Apply**, then run it again.
   - Still blocked? On Windows 11, **Smart App Control** is on; it blocks unsigned apps completely. It can be turned off under Settings → Privacy & security → Windows Security → App & browser control (once off, it cannot be turned back on).
   - To verify the download, compare its SHA-256 with the value in "Verifying the file" below.

**macOS (Apple Silicon)**

1. Download `Tortuga_<version>_aarch64.dmg` from the [1.1.0 release](../../releases/tag/v1.1.0) (1.1.1 is Windows-only), open it and drag **Tortuga** into **Applications**.
2. The app isn't notarized by Apple yet, so the first launch is blocked. Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to the Tortuga message. This is needed only once.
   - If macOS says the app "is damaged", run `xattr -cr /Applications/Tortuga.app` in Terminal and open it again.

Later versions arrive as in-app notifications and are installed with your approval.

| System | Status |
|---|---|
| Windows 10/11 (64-bit) | Available (Windows 7, 8 and 8.1 are not supported) |
| macOS 11+ (Apple Silicon) | Available (1.1.0) |
| macOS (Intel), Linux | Not released yet |

## Verifying the file

Every release includes `SHA256SUMS.txt`. The hash of the file you downloaded must match the one listed there:

```
certutil -hashfile Tortuga_<version>_x64-setup.exe SHA256
```

## How are updates secured?

- Every update package is signed with a key kept offline on the developer's computer (`.sig` files). The key isn't on GitHub or any server.
- Before installing a downloaded package, Tortuga verifies its signature with the public key embedded in the app. A package isn't installed if the signature doesn't match, if it belongs to a different version, or if it's an older version.
- Updates are always installed with the user's approval.

## Support the project

If Tortuga is useful to you, you can support its development:

* [GitHub Sponsors](https://github.com/sponsors/emreyigit-tasdelen)
* [Buy Me a Coffee](https://buymeacoffee.com/emreyigit.tasdelen)

---

This repository contains compiled releases only; the source code isn't here. Installed copies of Tortuga check for and download updates from here.
