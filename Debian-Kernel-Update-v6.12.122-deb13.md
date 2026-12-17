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
      <sub>Posted on December 17, 2026 - Thursday</sub>
    </td>
  </tr>
</table>

## CVE-2026-46240

In the Linux kernel, the following vulnerability has been resolved: media: iris: Fix use-after-free in iris_release_internal_buffers() The recent change in commit 1dabf00ee206 ("media: iris: gen1: Destroy internal buffers after FW releases") introduced a regression where session_release_buf() may free the buffer. The caller, iris_release_internal_buffers(), continued to access `buffer` after the call, leading to a potential use-after-free. Fix this by setting BUF_ATTR_PENDING_RELEASE before calling session_release_buf(), and reverting the flag if the call fails. This ensures no dereference occurs after potential freeing.

Source: https://security-tracker.debian.org/tracker/CVE-2026-46240