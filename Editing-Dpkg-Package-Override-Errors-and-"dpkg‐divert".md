=== Why dpkg Errors: "trying to overwrite... which is also in package X" ===

In Debian-based systems, every file installed by <code>apt</code>/<code>dpkg</code> is tracked and '''owned by exactly one package'''. When a custom <code>.deb</code> (such as a theme, background, or config package) tries to install a file that already belongs to another package — even if the content is identical — <code>dpkg</code> refuses and throws an error like:

<pre>
Unpacking zyphor-background-themes (1.0) ...
dpkg: error processing archive zyphor-background-themes_1.0_all.deb (--unpack):
 trying to overwrite '/usr/share/backgrounds/xfce/xfce-x.svg',
 which is also in package xfce4-backgrounds 4.16.0
</pre>

'''Why this happens:''' <code>dpkg</code> treats file ownership as a strict rule to prevent packages from silently clobbering each other's files. If two packages both ship <code>/usr/share/backgrounds/xfce/xfce-x.svg</code>, <code>dpkg</code> has no way to know which one "should win," so instead of guessing, it stops and errors out. This is common in Zyphor OS customization scenarios where stock XFCE/Debian assets (wallpapers, icons, default configs) are being replaced with branded versions.

=== The Fix: <code>dpkg-divert</code> ===

<code>dpkg-divert</code> solves this by telling <code>dpkg</code>: "Before installing my file at this path, move the original file elsewhere and remember that I diverted it." This avoids a direct conflict because the package no longer tries to overwrite a file another package owns — it relocates the original first, then owns the path itself.

==== Example <code>preinst</code> ====

<pre>
#!/bin/sh
set -e

FILE="/usr/share/backgrounds/xfce/xfce-x.svg"
DIVERTED="/usr/share/backgrounds/xfce/xfce-x.svg.debian"

case "$1" in
    install|upgrade)
        dpkg-divert \
            --package zyphor-background-themes \
            --add \
            --rename \
            --divert "$DIVERTED" \
            "$FILE"
        ;;
esac

exit 0
</pre>

==== Breaking Down the Flags ====

{| class="wikitable"
! Flag !! What it means (beginner-friendly)
|-
| <code>--package zyphor-background-themes</code> || "I am claiming this diversion on behalf of my package." Lets dpkg know who's responsible.
|-
| <code>--add</code> || Register a new diversion (as opposed to <code>--remove</code>, which undoes it).
|-
| <code>--rename</code> || Actually move the existing file to the diverted path right now, not just record the intent.
|-
| <code>--divert "$DIVERTED"</code> || The new location for the original file.
|-
| <code>"$FILE"</code> || The path being diverted (claimed).
|}

==== What Actually Happens at Install Time ====

# <code>dpkg</code> is about to unpack <code>xfce4-backgrounds</code>'s <code>xfce-x.svg</code>... but before that even happens, the package's <code>preinst</code> script runs first.
# The <code>preinst</code> sees the real file already sitting at <code>/usr/share/backgrounds/xfce/xfce-x.svg</code> (installed by <code>xfce4-backgrounds</code>).
# <code>dpkg-divert --rename</code> '''moves it''' to <code>xfce-x.svg.debian</code> and tells dpkg's internal diversion database: "this path is now diverted, owned by <code>zyphor-background-themes</code>."
# The new package's <code>.deb</code> installs its '''own''' <code>xfce-x.svg</code> at the original path — no conflict, because the original owner's file isn't there anymore, it's been relocated.

=== Why <code>preinst</code>, Specifically? ===

The diversion must be registered '''before''' dpkg unpacks the package's files — that's why this logic lives in <code>preinst</code> (runs before install) rather than <code>postinst</code> (runs after). If the diversion happened after unpacking, dpkg would already have hit the overwrite conflict and aborted.

=== Don't Forget the Cleanup (<code>prerm</code>) ===

A <code>dpkg-divert --add</code> should always have a matching <code>--remove</code> when the package is uninstalled, or the diversion stays registered forever (orphaned) and the original file never comes back.

==== Example <code>prerm</code> ====

<pre>
#!/bin/sh
set -e

FILE="/usr/share/backgrounds/xfce/xfce-x.svg"
DIVERTED="/usr/share/backgrounds/xfce/xfce-x.svg.debian"

case "$1" in
    remove)
        dpkg-divert \
            --package zyphor-background-themes \
            --remove \
            --rename \
            --divert "$DIVERTED" \
            "$FILE"
        ;;
esac

exit 0
</pre>

This reverses it: the package's file is removed, and the original <code>xfce4-backgrounds</code> file is moved back from <code>.debian</code> to its rightful place.

=== Quick Mental Model ===

* '''Package conflict error''' = two <code>.deb</code>s claim the same file path, dpkg refuses to pick a winner.
* '''<code>dpkg-divert</code>''' = "politely evict" the original file to a backup name, then take over the path yourself.
* '''<code>preinst</code> + <code>--add</code>''' = claim it before install.
* '''<code>prerm</code> + <code>--remove</code>''' = give it back on uninstall.