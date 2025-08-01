# Requested software

Generally this software exists in FreeBSD ports collection, and people want the equivalent in Ravenports.

| FPC Port / Software   | Requested by | Comment | Grabbed |
| :-----                | :----        | :----   | :----   |
| exim                  | Andrey O. | mail server  (absurd # of patches)| 
| www/chromium  | Peeter M. / Uwe. M | for desktop |
| bro | Predrag P. | needs ipsumdump, lbl-cf, lbl-hf|
| apcupsd | Predrag P. | server essentials |
| nut | Predrag P. | server essentials |
| collectd | Predrag P. | server essentials |
| influxdb | Predrag P. | server essentials |
| grafana | Predrag P. | server essentials |
| librenms | Predrag P. | server essentials |
| syslog-ng | Predrag P. | server essentials |
| lsof | Predrag P. | server essentials (os-specific, REP:41) requires kernel sources for FBSD, not supported on DF|
| unison | Predrag P. | requires ocaml |
| duplicity | Predrag P. | trivial |
| docbook-utils | Uwe M. | desktop |
| dvd+rw-tools | Uwe M. | desktop |
| eclipse | Uwe M. | JAVA!! |
| rdesktop or freerdp | Uwe M. | desktop |
| rox-filer | Uwe M. | desktop |
| vpnc | Uwe M. | desktop |
| wifimgr | Uwe M. | desktop |
| xbindkeys | Uwe M. | desktop |
| qiv | Uwe M. | desktop |
| accessibility/redshift       | Aaron L. | Adjust the color temperature of screen |
| chinese/fcitx                | Aaron L. | Chinese input method |
| mail/claws-mail              | Aaron L. | Lightweight mail client |
| mail/opendkim                | Aaron L. | OpenDKIM server for mail service |
| ikiwiki | Aleksej L. | |
| iced-tea | Antonio O. ||
| mplayer | Antonio O. ||
| calibre | kerma | ebook manager and reader|
| seamonkey | kerma | alternate web browser|
| rkward-kde | kerma | qt based frontend for the R statistical environment|
| zotero | kerma | citation management software|
| ap24-py27-mod_wsgi | kerma | Python WSGI adapter module for Apache|
| [lxde](https://wiki.lxde.org/en/Main_Page) | brenuga | Lightweight X11 Desktop Environment|
| lang/pypy | Nick B | alternative python impl |
| security/tripwire | John Marino | File and directory integrity checker |
| multimedia/obs-studio | Michael Neumann | Open Broadcaster Software |
| multimedia/shotcut | Michael Neumann | Video Cut |
| finance/ledger | Michael Neumann | Command line accounting |
| www/gohugo | Michael Neumann | Static Site Generator |
| textproc/ripgrep | Michael Neumann | Command line search tool |



## Ports accomplished (removed from wishlist)

| FPC Port / Software   | Requested by | Comment |
| :-----                | :----        | :----   |
| ~x11/xfce4-terminal~  | Peeter M.  |
| ~net/isc-dhcp43-server~ | Justin S. | name=dhcp, needed for DF nrelease |
| ~sysutils/cdrtools~     | Justin S. | needed for DF nrelease |
| ~nginx njs~             | Andrey O. | was already done (part of nginx:loaded) |  
| ~imapsync~              | Andrey O. | mail server | 
| ~nsd~                   | Andrey O. | dns server | 
| ~terminus-font~ | Uwe M. | ttf version added too|
| ~postfix~               | Michael N. | per DF-users |
| ~cyrus sasl~            | Andrey O. | mail server | 
| ~memcached~             | Andrey O. | memcache | 
| ~fish (the shell)~      | Uwe M. | desktop |
| ~mupdf~ | many | 
| ~lynx~ | Predrag P. / Leonid B. |
| ~graphics/ImageMagick7~ | Andrey O. / Aaron L. | image manipulatin tool |
| ~irc/znc~                     | Aaron L. | IRC bouncer |
| ~mg~ | Leonid B. | emacs-like text editor |
| ~aucatctl~ | Leonid B. | desktop |
| ~games/wtf~ | Leonid B. | translates common internet acronyms |
| ~audio/siren~ | Leonid B. | trivial |
| ~xlockmore~ | Leonid B. | desktop |
| ~opencvs~ | Leonid B. | version control system |
| ~net-im/tox~ | Leonid B. | chat protocol library |
| ~toxic~ | Leonid B. | desktop |
| ~mail/fdm~ | Leonid B. | trivial |
| ~rofi~ | Uwe M. | desktop |
| ~x11-fm/thunar~  | Peeter M.  | for desktop |
| ~rust~ | Leonid B. | DF, Free, Linux (Apple, Solaris pending) |
| ~qemu~ | Leonid B. | virtual machine |
| ~scrypt~ | Predrag P. | trivial |
| ~borgbackup~ | Predrag P. | trivial |
| ~rsnapshot~ | Predrag P. | trivial |
| ~rdesktop~ | Predrag P. | trivial |
| ~acme-tiny~ | Predrag P. | trivial |
| ~monit~ | Predrag P. | server essentials |
| ~webfonts~ | Uwe M. | called "corefonts" on RP|
| ~net/mosh~ | Aaron L. | Mobile shell as an SSH alternative |
| ~www/unit (nginx)~  | Andrey O. | web server | 
| ~dovecot~  | Michael N. | per DF-users | 
| ~opensmtpd~ | Michael N. / Leonid B. / Aleksej L. | per DF-users |
| ~vimb~ | Uwe M. / Leonid B. | desktop |
| ~utox~ | Leonid B. | desktop |
| ~ksh~ | Leonid B. | trivial, I think ksh from OpenBSD is most preferable |
| ~irc/hexchat~  | Peeter M. / Aaron L. | for desktop |
| ~minetest~ | Leonid B. | game |
| ~leveldb~ | Leonid B. | database |
| ~wayland~ | Leonid B. | desktop |
| ~mutt~ | Leonid B. | desktop |
| ~graphics/scrot~ | Aaron L. / Leonid B. | Screen capture tool (Leonid B.: personally I recommend maim) |
| ~irc/weechat~ | Aaron L. | IRC client (CLI) |
| ~warsow~ | Leonid B. | game |
| ~latest firefox~ | many | might not work but it's there |
| ~pcc~ | Leonid B. | Portable C Compiler |
| ~rspamd~ | Michael N. | per DF-users | 
| ~sysutils/ansible~ | Aaron L. | Config management automation tool in Python |
| ~rrdtool~ | Predrag P. | server essentials |
| ~nfdump~ | Predrag P. | needs rrdtool |
| ~fossil~ | Leonid B. | cathedral distributed version control system |
| ~smartmontools~ | Predrag P. | server essentials |
| ~tinc~ | Leonid B. | VPN |
| ~plan9port~ | Leonid B. | Plan 9 from User Space |
| ~gimp~ | Uwe M. | desktop |
| ~lyx~ | kerma | WYSIWYM document processor|
| ~mariadb~ | Uwe M. | server, REP:42 |
| ~Thunderbird~ | kerma |needs rust, REP:42|
| ~R~ | kerma | R statistical language, REP:41|
| ~print/texlive-full~    | Peeter M. / Uwe. M | for desktop |
| ~www/links~ | Leonid B. | trivial |
| ~de-ding~ | Uwe M. | desktop |
| ~slim~ | Uwe M. | desktop |
| ~cyrus imap~ | Andrey O. | mail server |
| ~ssvnc~ | Predrag P. | requires stunnel|
| ~recoll~ | ML Wilson  | per personal email |
| ~textproc/the_silver_searcher~ | Aaron L. | Code-searching tool similar to ack but faster |
| ~mail/dovecot-pigeonhole~ | Aaron L. | Sieve support |
| ~net/shadowsocks-libev~ | Aaron L. | SOCKS proxy to bypass the GFW |
| ~sysutils/password-store~ | Aaron L. / Uwe M. | CLI password management tool |
| ~www/radicale2~ (actually v3)               | Aaron L. | Simple CardDAV/CalDAV server in Python |
| ~deskutils/py-vdirsyncer~  | Aaron L. | CardDAV/CalDAV sync tool |
| ~sysutils/htop~ | Aaron L. | Better top (REP:43) |
| ~roundcube~ | Aleksej L. | one variant for each supported version of php|
| ~syncthing~ | Aleksej L. | |
| ~megatools~ | Aleksej L. | |
| ~pcmanfm-qt~ | kerma | lightweight file browser using qt|
| ~clamav~ | Predrag P. | server essentials |
| ~nfsen~ | Predrag P. | server essentials |
| ~psutils~ | Uwe M. | desktop |
| ~sysutils/cbsd~ | kraileth | Versatile Jails/Bhyve/Xen management utility for fbsd and DF|
| ~dia~ | Uwe M. | desktop |
| ~net-snmp~ | Predrag P. | server essentials |
| ~dwm~ | Uwe M. | desktop |
| ~openntpd~ | Leonid B. | NTP daemon |
| ~ipmitool~ | Predrag P. | server essentials |
| ~openjdk~ | Leonid B. / Antonio O. | Java! |
| ~gnustep~ | brenuga | Gnu implementation of OpenStep / Cocoa GUI|
| ~graphics/okular~ | Peeter M.  | for desktop |
| ~darktable~ | Uwe M. | desktop |
| ~vlc~ | Antonio O. | REP:46 |


## Unfulfilled requests of Leonid B (who has moved on)
| FPC Port / Software   | Requested by | Comment |
| :-----                | :----        | :----   |
| qtox | Leonid B. | desktop |
| qutebrowser | Leonid B. | desktop |
| graphics/xv | Leonid B. | trivial |
| xpaint | Leonid B. | desktop |
| zathura and its plugins | Leonid B. | desktop |
| lldb | Leonid B. | debugger |
| openiked and racoon | Leonid B. | VPN |
| httpd | Leonid B. | OpenBSD HTTP daemon |
| i2pd | Leonid B. | invisible internet (anonymizer) |
| redeclipse | Leonid B. | game |
| urbanterror | Leonid B. | game |
| lwjgl | Leonid B. | graphics library |
| luakit | Leonid B. | desktop |
| audio/cmus | Leonid B. | trivial |
| obs-studio | Leonid B. | streaming/recording software |
| imv | Leonid B. | image viewer |
| ghc | Leonid B. | Haskell compiler |
| darcs | Leonid B. | distributed patch-based version control system, needs Haskell |
| pijul | Leonid B. | distributed patch-based version control system, needs Rust |
| daala | Leonid B. | video coding format |
| tcc | Leonid B. | Tiny C Compiler |
| weboob | Leonid B. | WEB Outside Of Browser |
| wio | Leonid B. | Wayland compositor clone of Plan 9's rio |

## Requests that can't be accomplished (removed from wishlist)

| FPC Port / Software   | Requested by | Comment |
| :-----                | :----        | :----   |
| pdftk | kerma | pdf editing tools (requires discontinued gcc/ecj)|
| [opengit](https://github.com/khanzf/opengit) | Leonid B. | development halted; not present in repology |
