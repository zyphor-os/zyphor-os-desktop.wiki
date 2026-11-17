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
      <sub>Posted on November 17, 2026 - Tuesday</sub>
    </td>
  </tr>
</table>

By default, ble.sh displays exit status notifications when a command fails, such as:

```bash
[ble: exit 127]
```

To disable these notifications, add the following setting:

```bash
bleopt exec_errexit_mark=''
```

**Where to apply:**

- **System-wide:** Add the setting to `/etc/zyphor/blerc` to apply it through Zyphor OS's centralized ble.sh configuration.
- **Per-user:** Add the setting directly to `~/.blerc` for faster, immediate application to your own user account.

**Note:** This only hides ble.sh exit status notifications. It does not suppress actual command errors or change command execution behavior.

Enjoy a cleaner and less cluttered terminal experience!