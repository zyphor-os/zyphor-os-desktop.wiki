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
      <sub>Posted on November 05, 2026 - Thursday</sub>
    </td>
  </tr>
</table>

The **Packages** section of the Zyphor Command Center lets you install apps without opening a terminal. This page explains how each install page works.

## Install Packages/Apps

Type the app name and click **Install**. You will be asked for your password, because installing software needs administrator rights.

- If the app is in the **Zyphor repository**, it is installed the way the repository specifies (apt, deb, snap, flatpak, or an internal module).
- If the app is **not** in the Zyphor repository, it is installed with **apt**.

Examples: `firefox`, `vscode`

## Install via Snap

Installs an app directly from the Snap store. Enter the snap name.

Example: `spotify`

## Install via Flatpak

Installs an app directly from Flathub. Enter the Flatpak app ID.

Example: `com.spotify.Client`

## Which page should I use?

| Situation | What to do |
|---|---|
| App is in the Zyphor repository | Use **Install via APT**. The repository picks the method. |
| App is not in the repository and is available in apt | Use **Install via APT**. |
| App is only available as a snap | Use **Install via Snap**. |
| App is only available as a Flatpak | Use **Install via Flatpak**. |

> **Note:** For apps listed in the Zyphor repository, the install method always comes from the repository, whichever page you use.

## Using the terminal

The same installs work from the command line:

```bash
sudo zyphor pkg install <app>            # repository, or prompts for a manager if unlisted
sudo zyphor pkg install <app> apt        # force apt
sudo zyphor pkg install <app> snap       # force snap
sudo zyphor pkg install <app> flatpak    # force flatpak
```

In the terminal, an app that is not in the repository and has no manager given shows a menu asking you to choose apt, snap, or flatpak. The Command Center always supplies a manager, so it never shows this menu.

## Removing packages

Use **Uninstall Packages/Apps** in the same section. It asks for confirmation before removing anything.

## Changelog

- Installing an unlisted app from the Command Center no longer hangs on an unanswerable menu.
- Added **Install via Snap** and **Install via Flatpak** pages.