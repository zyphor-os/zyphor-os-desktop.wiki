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
      <sub>Posted on November 11, 2026 - Wednesday</sub>
    </td>
  </tr>
</table>

We're introducing updated versions of Zyphor CLI for both supported LTS releases:

🔹 **Zyphor OS 2 "Ada Lovelace" LTS Reforged**
`Zyphor CLI v14.1.0-r24-stable-release`

🔹 **Zyphor OS 3 "Bethany" LTS**
`Zyphor CLI v4.1.0-r10-alpha`

### 🧹 What's New?

Both releases received significant improvements to the `zyphor system clean` command:

- **More Thorough Cleanup** – Removes package caches, unused packages, leftover configuration files, old rotated logs, and stale temporary files.
- **Journal Cleanup** – Automatically trims system journal logs to the last 7 days, potentially freeing up gigabytes of disk space on long-running systems.
- **Dry Run Support** – Added `--dry-run` to preview what will be removed before making any changes.
- **Deep Cleaning** – Added `--deep` to also empty your Trash and remove unused Flatpak runtimes.
- **Improved Thumbnail Cleanup** – Correctly targets your own user account, even when running the command with `sudo`.
- **Disk Space Report** – Displays how much storage was recovered after cleaning, using easy-to-read units such as MB and GB.
- **Better Documentation** – The command and its available options are now included in the Zyphor CLI help screen and documentation.

Our goal is to make system maintenance easier, more transparent, and more efficient across our supported LTS releases.

As always, we're continuously improving Zyphor OS through maintenance, testing, and community-driven development.

**One ecosystem. Two LTS releases. Continuous improvements.**

#ZyphorOS #ZyphorCLI #AdaLovelace #Bethany #Linux #Debian #OpenSource