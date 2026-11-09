<table>
  <tr>
    <td width="100">
      <a href="https://github.com/markjasonespelita">
        <img src="https://github.com/markjasonespelita.png?size=128" width="64" height="64" alt="Mark Jason Espelita">
      </a>
    </td>
    <td>
      <strong><a href="https://github.com/markjasonespelita">Mark Jason Espelita</a></strong><br>
      Creator and Lead OS Maintainer<br>
      <sub>Posted on November 09, 2026 - Monday</sub>
    </td>
  </tr>
</table>

Installing software from the Zyphor Command Center just got a lot more flexible. Until now there was a single "Install Packages/Apps" page. With this update, you choose where an app comes from: **APT**, **Snap**, or **Flatpak**, each with its own page in the Packages section.

---

## What's New

### Three ways to install

| Page | Source | Input | Example |
|------|--------|-------|---------|
| **Install via APT** | Zyphor repository, falling back to apt | Package name | `firefox`, `vscode` |
| **Install via Snap** | Snap store | Snap name | `spotify` |
| **Install via Flatpak** | Flathub | Flatpak app ID | `com.spotify.Client` |

Each page has its own input box, button, and progress message, so it's always clear which source you're installing from.

### A new CLI reference page

A new **Zyphor CLI Commands** page now lives in the **Help** section. It's a built-in, dark-themed reference for the `zyphor` command line, organized by category:

- System
- Setup
- Package
- Service
- Network
- FTP
- SSH
- Doctor
- Build
- Core

You can look up a command without leaving the app.

### Smarter avatar refresh in the web panel

The profile page in **Zyphor Command Center Web** also got an upgrade. After you upload a new avatar, the system now detects which desktop environment you're running and refreshes the icon accordingly:

- AccountsService is notified on every desktop, but only if `gdbus` is available.
- Extra steps run only where they're needed. Right now that means restarting the XFCE panel, and only on XFCE.
- If the PHP GD extension is missing, you now get a clear message ("install php-gd") instead of a cryptic error.

---

## How It Works

Under the hood, each install page runs the same `zyphor` command with a different source argument:

```bash
pkexec zyphor pkg install <name> apt
pkexec zyphor pkg install <name> snap
pkexec zyphor pkg install <name> flatpak
```

`pkexec` gives you the standard graphical authentication prompt, so you never need to open a terminal for root access.

---

## Upgrading

A few things to know when updating:

1. **Update the web package first.** `zyphor-command-center` depends on `zyphor-command-center-web`, so install that one first.
2. **New dependencies.** The desktop app now requires `pkexec` (or `policykit-1`), and the web panel requires `php-gd`. APT pulls both in automatically.
3. **Snap and Flatpak need to be on the system.** The Snap and Flatpak pages call the matching tools through `zyphor-cli`, so make sure `snapd` and/or `flatpak` are installed and that your `zyphor-cli` build supports the `snap` and `flatpak` arguments.
4. **The Uninstall page moved** to a later position in the Packages list to make room for the new install pages. It works exactly as before.

---

## What's Next

The avatar refresh is built so new desktops can be supported by adding a single line to its registry, so expect broader desktop-specific handling over time. As always, bug reports and ideas are welcome from the Zyphor OS community.

Happy installing!