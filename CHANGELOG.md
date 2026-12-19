# CHANGELOG

## 2026.12.19

### What Changed

- **fastfetch now names the window manager:** the default config shows a `wm` line under `desktop`. On awesome,
  i3, bspwm, qtile, chadwm and the other window-manager editions the `desktop` line stayed empty (fastfetch counts
  them as window managers, not desktops), so `ff` named no desktop at all. Desktop editions show both lines.

### Technical Details

- Added a `wm` module block (key `wm`, same colour as `desktop`) right after the `de` block. Checked on the
  kirotux-awesome VM: `wm > awesome (X11)`; the `de` module prints nothing there.

### Files Modified

- `etc/skel/.config/fastfetch/config.jsonc`

## 2026.12.14

### What Changed
- **New default fastfetch logo for new users:** a small 7-line Kiro K drawn with slashes, in Kiro blue with the
  green wedge. The old picture (`kiro-color-24.txt`) still ships next to it.
- **No box frame any more:** the info lines stand on their own, so the whole output fits in a half-screen
  terminal (the 75-column frame needed about 91 columns and wrapped). The logo starts 2 lines down
  (`logo.padding.top` 2, was 1), and colors follows memory directly.

### Technical Details
- Frame removed from `config.jsonc`: the two `display.constants` border strings, the `{$2}` prefix on every key,
  the `╔╗` title format with its `\u001b[76D` cursor jump, the `╠╣` divider and the `╚╝` closing line.
- `etc/skel/.config/fastfetch/kiro-small.txt` (new) carries its colours as 24-bit escapes; `config.jsonc`
  `logo.source` points to it. Existing users keep their own config.

### Files Modified
- `etc/skel/.config/fastfetch/kiro-small.txt` (new), `etc/skel/.config/fastfetch/config.jsonc`, CHANGELOG.md

## 2026.12.12

### What Changed
- **The 200 Plank dock themes moved to their own package, kiro-plank-themes**, reworked for plank-reloaded (the
  maintained Plank fork). kiro-dot-files now depends on it, so an update installs it and every theme stays.

### Technical Details
- Removed `usr/share/plank/themes/`; recipe `depends` gains `kiro-plank-themes`. pacman moves the files to the new
  package in the same transaction (the new kiro-dot-files no longer owns them). kiro-plank-themes must be built and
  published before this package.

### Files Modified
- `usr/share/plank/themes/` (removed), CLAUDE.md, CHANGELOG.md
- `KIRO-PKG-BUILD-APPS/kiro-dot-files/PKGBUILD` (depends)

## 2026.11.29

### What Changed
- **fastfetch no longer shows the local IP address:** the `localip` ("network") module is gone from the default
  config, so screenshots of a terminal don't show the machine's LAN address. Users can add it back in ATT's
  Fastfetch page or the Fastfetch Tweak Tool.

### Technical Details
- Removed the 5-line `localip` block; the rest of the file is byte-identical (Nerd Font keys kept). Same change in
  ATT's `data/fastfetch/config.jsonc`, which carries the same file.

### Files Modified
- `etc/skel/.config/fastfetch/config.jsonc`, `CHANGELOG.md`

## 2026.11.26

### What Changed
- **paru runs the AUR check before it builds a package** (new accounts). The skel `~/.config/paru/paru.conf` gets
  `PreBuildCommand = /usr/local/bin/kiro-aur-check` in `[bin]`, so paru shows the risky lines of an AUR PKGBUILD
  (and asks on a dangerous one) before building it. Our skel has `SkipReview` on, so until now Kiro users never saw
  a PKGBUILD at all.
- **yay does the same** (new accounts): a new skel `~/.config/yay/init.lua` loads Kiro's yay hook, so yay 13+ runs
  the AUR check before its menus, downloads and builds.

### Technical Details
- `kiro-aur-check` and its on/off switch `kiro-paru-aur-check` come from kiro-system-files (same day); the scanner
  is `cachyos-pi-scan` (nemesis). Without the scanner the check prints one line and the build goes on.
- paru reads only one config, and a user's own file wins over `/etc/paru.conf`. That is why the line has to be in
  this skel file too: kiro-system-files' hook only covers `/etc/paru.conf`. Existing accounts are switched on from
  ATT (`kiro-paru-aur-check --file ~/.config/paru/paru.conf --enable`); the skel only reaches new accounts.
- The line is marked `# Kiro: AUR check …`, the marker `kiro-paru-aur-check` uses to find and switch it.
- yay has no system-wide config, only `~/.config/yay/init.lua`, so the skel is the only way to reach new accounts.
  The file holds just the marked line `kiro-yay-aur-check` switches; it loads `/usr/share/kiro/yay/aur-check.lua`
  (kiro-system-files, same day) only when that file exists, so yay still starts without kiro-system-files.

### Files Modified
- `etc/skel/.config/paru/paru.conf`
- `etc/skel/.config/yay/init.lua` (new)

## 2026.11.13

### What Changed
- **The system-wide icon default is now Surfn Kiro** (dconf `icon-theme`). It still said `Surfn`, which the Kiro ISO
  has not shipped since 11-06, so on new installs apps that read gsettings (GTK4/libadwaita apps, portals, ATT) asked
  for a theme that was not there. Existing users who never picked an icon theme in gsettings switch to Surfn Kiro.

### Technical Details
- Safe on its own: this package already depends on `surfn-kiro-icons-git`. `10-` sorts after kiro-wayland-dotfiles'
  `00-kiro.conf`, so where both are installed Surfn Kiro wins too. kiro-wayland-dotfiles' own `Surfn` defaults are
  still open (MASTER_TODO) and need its dependency first.

### Files Modified
- `etc/dconf/db/local.d/10-kiro-x11.conf`
- `CHANGELOG.md`

## 2026.11.06

### What Changed
- **New users get Surfn Kiro as icon theme** in GTK 3/4 and in Qt apps (qt5ct/qt6ct).

### Technical Details
- The package now depends on `surfn-kiro-icons-git` (recipe in KIRO-PKG-BUILD-APPS): `kiro-skell` or the tweak tools' Reset to Kiro default copy skel's icon theme into existing homes, so it must be installed. Installing it changes no one's look.
- Only skel files, which reach new homes. The system dconf default (`10-kiro-x11.conf`) stays `Surfn` until the package depends on `surfn-kiro-icons-git` (MASTER_TODO): it applies to existing users too, who may not have the theme.

### Files Modified
- `etc/skel/.config/gtk-3.0/settings.ini`, `gtk-4.0/settings.ini`
- `etc/skel/.config/qt5ct/qt5ct.conf`, `qt6ct/qt6ct.conf`
- `CHANGELOG.md`

## 2026.10.08

### What Changed
- **GTK and Qt apps now share one look without `GTK_THEME` in `/etc/environment`.** The GTK4 settings name the
  theme themselves (Arc-Dawn-Dark), so ohmychadwm and the other TWMs, which run no settings daemon, keep a themed
  GTK4 once `GTK_THEME` is removed from the ISO. GTK3, GTK4, Qt5 and Qt6 all use the Surfn icons now; before, GTK4
  used neo-candy-icons and Qt5 asked for Sardi-Arc, which the ISO doesn't install.
- **New qt6ct config** so Qt6 apps (flameshot, qBittorrent, gittyup, …) get the Kvantum style, Surfn icons and
  Noto Sans 11 like Qt5 apps. Needs the `qt6ct` package on the ISO.
- GTK3 cursor size 24 to match GTK4 (was 0), and the GTK4 font is Noto Sans 11 like GTK3 (was Noto Sans 10).
- **libadwaita apps follow the dark desktop.** pamac, File Roller, baobab, Calculator and other libadwaita apps
  opened light on the ISO, because they only follow dconf `color-scheme`, which nothing set. A system-wide dconf
  default now sets `color-scheme='prefer-dark'` plus `gtk-theme='Arc-Dawn-Dark'`, `icon-theme='Surfn'` and the Bibata
  cursor, for every session and every user. A user's own dconf choice still overrides it.

### Technical Details
- `qt6ct` registers its platform-theme plugin under both `qt6ct` and `qt5ct`, so the existing
  `QT_QPA_PLATFORMTHEME=qt5ct` serves Qt5 and Qt6 alike. qt6ct can't read qt5ct's `@Variant` font blobs, so
  `qt6ct.conf` uses Qt6's plain font strings.
- Every value matches the reference setup verified on 2026-10-08 on a workstation (ohmychadwm, user and root) and
  on the live ISO v26.10.08 (XFCE and ohmychadwm); plan and test results are in the kiro-iso theming project doc.
- `/etc/skel` is copied to `/root` at install, so root-run apps (ATT, gparted) get the same settings.
- dconf defaults: `etc/dconf/db/local.d/10-kiro-x11.conf` plus the profile `usr/share/dconf/profile/user`
  (`user-db:user` / `system-db:local`). dconf also searches `$XDG_DATA_DIRS/dconf/profile/`, so the profile sits in
  `/usr/share` and doesn't collide with kiro-wayland-dotfiles, which owns `/etc/dconf/profile/user` with the same
  two lines and its own `local.d/00-kiro.conf`. Where both are installed, `10-kiro-x11` sorts later and wins
  (checked with `dconf compile`). The dconf package's own pacman hook runs `dconf update` on install. Tested on the
  live ISO in VirtualBox (ohmychadwm): user `color-scheme` reads `prefer-dark`, baobab, File Roller and pamac
  render dark. A desktop portal started before the files were installed caches the old value until restarted —
  not an issue on install, where the files exist before the session starts.

### Files Modified
- etc/skel/.config/gtk-3.0/settings.ini
- etc/skel/.config/gtk-4.0/settings.ini
- etc/skel/.config/qt5ct/qt5ct.conf
- etc/skel/.config/qt6ct/qt6ct.conf (new)
- etc/dconf/db/local.d/10-kiro-x11.conf (new)
- usr/share/dconf/profile/user (new)

## 2026.06.29

### What Changed
- **New "Kiro Apps" application menu** grouping all the Kiro tweak/config tools in
  one launcher folder (alongside the existing "Kiro" menu). Added a second `<Menu>`
  block to `etc/skel/.config/menus/applications-merged/kiro.menu` that includes the
  new `X-Kiro-Apps` category and orders the entries: Arch Linux Tweak Tool, Kiro ISO
  Builder, Alacritty/Fastfetch/Fish Tweak Tools, ArchLinux Logout Settings,
  Betterlockscreen. Hyprland Tweak Tool is intentionally excluded — it is the
  Wayland/KIROTUX line, not part of the X11 Kiro ISO.

### Technical Details
- Same freedesktop pattern as the existing Kiro menu: category include + `<Layout>`
  for ordering + `<Merge type="all"/>`. The `kiro-apps.directory` it references is
  shipped by `kiro-system-files`. Each tool's `.desktop` gained `X-Kiro-Apps;`
  appended to its `Categories=` (non-destructive — they still appear under
  Settings/System too).

### Files Modified
- `etc/skel/.config/menus/applications-merged/kiro.menu`

## 2026.06.23

### What Changed
- **New default fastfetch look in `/etc/skel`** — replaced
  `etc/skel/.config/fastfetch/config.jsonc` with the current Kiro boxed layout
  (truecolor Kiro **K** logo, `>  ` separator with red separator colour, the
  ╔══╣══╚ box-drawing frame around kernel/uptime/distro/desktop/term/shell/
  cpu+temp/gpu/disk/memory/network + a colors row), matching the new bundled
  default in `fastfetch-tweak-tool`.
- **Fixed a shipped privacy leak + broken logo.** The old skel config pointed
  the logo at `/home/erik/KIRO/fastfetch-tweak-tool/...` — Erik's home path,
  which leaked his environment and **does not exist on any user's machine**, so
  the logo silently failed out of the box. The config is now **self-contained**:
  the Kiro **K** art ships beside it as
  `etc/skel/.config/fastfetch/kiro-color-24.txt` and the logo source is
  `~/.config/fastfetch/kiro-color-24.txt` (verified fastfetch expands `~`), so it
  works for every user with no dependency on `fastfetch-tweak-tool` being
  installed (it is not on the ISO — only `fastfetch-git` is).

### Files Modified
- `etc/skel/.config/fastfetch/config.jsonc` — new default layout, self-contained logo path.
- `etc/skel/.config/fastfetch/kiro-color-24.txt` — bundled Kiro K ASCII/truecolor art (new).

## 2026.06.14

### What Changed
- Added **Kiro Assistant** to the **Kiro** applications-menu folder. The
  `<Layout>` in `kiro.menu` now lists `kiro-assistant.desktop` explicitly
  (alongside the existing `<Merge type="all"/>` safety net), so it appears in
  the Kiro folder with the rest of the Kiro entries.

### Technical Details
- The app's `kiro-assistant.desktop` (shipped by the `kiro-assistant` package)
  gained the `X-Kiro` category, which is what `kiro.menu`'s
  `<Include><Category>X-Kiro</Category>` selects on. Listing the filename in the
  Layout keeps inclusion explicit and avoids the historic suppression gotcha.
- Reaches existing users via `kiro-skell` (the user-side `applications-merged/`
  fragment is not package-delivered).

### Files Modified
- `etc/skel/.config/menus/applications-merged/kiro.menu`

## 2026.06.13

### What Changed
- Fixed the **Kiro** submenu hiding new entries: `kiro.menu`'s `<Layout>` listed the
  four web-link launchers explicitly with no `<Merge type="all"/>`, so garcon showed
  *only* those four and hid any other `X-Kiro` app — which is why the new
  `kiro-news.desktop` (from the `kiro-news` package, arriving as a `kiro-system-files`
  dependency) never appeared in the menu on fresh installs. Added `kiro-news.desktop`
  to the Layout and a `<Merge type="all"/>` safety net so future `X-Kiro` apps can't be
  silently hidden again.

- **Real root cause (confirmed empirically on a VirtualBox VM, not by tooling):**
  Whisker/garcon renders the Kiro folder **only from the user's
  `~/.config/menus/applications-merged/kiro.menu`** — *not* from any system menu
  dir, and *not* from `xfce-applications-merged/`. (GMenu/`gnome-menus` reads
  `xfce-applications-merged/` and reported success, which sent an earlier attempt
  down a wrong path — GMenu is **not** the resolver Whisker uses.) kiro-news was
  hidden purely because that user file's old `<Layout>` listed only the 4 links
  with no `<Merge type="all"/>`, suppressing the unlisted entry.
- **Fix:** keep the menu fragment in **`/etc/skel/.config/menus/applications-merged/kiro.menu`**
  (its original location) with the corrected Layout — kiro-news + the 4 links +
  `<Merge type="all"/>`. The launchers and `kiro.directory` stay system-wide in
  `/usr/share` (those *do* reach every user via the package — proven by
  `kiro-news.desktop` rendering from `/usr/share/applications`). The menu fragment
  is the one piece that must be per-user.
- **Delivery:** new accounts get it from skel automatically. **Existing users keep
  their stale `~/.config/menus/applications-merged/kiro.menu`** (old Layout) — they
  need **`kiro-skell`** to refresh it. (Honest constraint: the menu fragment is not
  purely package-delivered for existing users.)

### Technical Details
- `etc/skel/.config/menus/applications-merged/kiro.menu` — corrected Layout
  (kiro-news first, 4 links, `<Merge type="all"/>`). Reverts the mistaken
  `/etc/xdg/menus/xfce-applications-merged/` placement from earlier today.
- `usr/share/applications/kiro-link-*.desktop` + `usr/share/desktop-directories/kiro.directory`
  remain system-wide (kept). `kiro-news.desktop` ships from the `kiro-news` package.

## 2026.06.09

### What Changed
- Added a **Kiro** submenu to the XFCE applications menu with four web-link launchers
  (each opens a site via `xdg-open`), so users can reach the project's key destinations
  straight from the menu — no welcome app. Links: Kiro Website (https://kiroproject.be),
  Kiro Releases (https://kiroproject.be/releases.html), Kiro Discussions
  (https://github.com/kirodubes/kiro-discussions/discussions), Kiro Source Code
  (https://github.com/kirodubes). Each launcher uses a distinct coloured Kiro icon
  (`kiro`, `kiro-green`, `kiro-bleu`, `kiro-white`). Verified live on the kiro VM.

### Technical Details
- Implemented as a standard XDG menu drop-in (NOT a frozen full menu): a `.directory`
  defines the submenu, an `applications-merged` drop-in merges it into the stock menu via
  its `DefaultMergeDirs`/`Merge type="all"`, and the launchers carry a clean `X-Kiro`
  category. This survives future app additions, unlike MenuLibre's full `xfce-applications.menu`
  rewrite (which overrides the stock menu and *hides* the submenu — do not ship it; if it
  reappears in a user's `~/.config/menus/`, delete it).
- Whisker menu sorts category items alphabetically and ignores the menu `<Layout>`, so the
  displayed order is alphabetical (Discussions, Releases, Source Code, Website). A `<Layout>`
  is kept for non-Whisker menus; a custom order would require globally disabling Whisker's
  alphabetical sort, which we chose not to impose.
- The `kiro-white` icon ships from **kiro-system-files**
  (`usr/share/icons/hicolor/scalable/apps/kiro-white.png`); the other three colours were
  already present there.

### Files Modified
- etc/skel/.local/share/desktop-directories/kiro.directory (new)
- etc/skel/.config/menus/applications-merged/kiro.menu (new)
- etc/skel/.local/share/applications/kiro-link-{website,releases,discussions,code}.desktop (new)
- CHANGELOG.md

## 2026.05.24

### What Changed
- Removed `etc/skel/.config/gtk-3.0/bookmarks` because it hardcoded `/home/erik/...` paths that break for every other user. GTK already shows the standard XDG folders (Home, Desktop, Documents, Downloads, Music, Pictures, Videos) plus Trash in the file-manager sidebar automatically via `~/.config/user-dirs.dirs`, so users still get the default folders without it.

### Technical Details
- The GTK bookmarks format requires literal absolute `file://` paths and does not expand `$HOME`/`~`, so per-user correctness would have needed a first-login rewrite script. Removing the file was simpler than maintaining that and only dropped the custom (non-XDG) entries — Projects, DATA, .config, .icons, .themes.
- Note: [.fehbg](etc/skel/.fehbg) and [variety.desktop](etc/skel/.config/autostart/variety.desktop) still contain hardcoded `/home/erik` paths (left untouched this session).

### Files Modified
- CHANGELOG.md
- etc/skel/.config/gtk-3.0/bookmarks (removed)

## 2026.05.21

### What Changed
- Added the four other required markdown scaffold files (created stubs for whichever of `IDEAS.md` / `TODO.md` / `CLAUDE.md` were missing) per the new ecosystem MD-scaffold rule codified in [Kiro-HQ/CLAUDE.md](/home/erik/Insync/Kiro/Kiro-HQ/CLAUDE.md#required-markdown-scaffold-every-repo). README was already substantial; left untouched.

### Files Modified
- CHANGELOG.md
- IDEAS.md (created where missing)
- TODO.md (created where missing)
- CLAUDE.md (created where missing)

## 2026.05.01

**What Changed:** Added CLAUDE.md and CHANGELOG.md to document the repo for Claude Code sessions.

**Technical Details:** CLAUDE.md covers deployment workflow, directory layout, validation commands, shell script conventions, and non-obvious config values (intentional `vm.swappiness=100`, disabled laptop udev rule, pacman GPG key prerequisite).

**Files Modified:** `CLAUDE.md` (created), `CHANGELOG.md` (created)

---

## 2026.04.15 – 2026.04.30

**What Changed:** Major migration from ArcoLinux/edu branding to Kiro. Added Kiro-specific system optimization configs and a comprehensive validation script. Removed large volume of legacy components no longer applicable to the Kiro desktop target.

**Technical Details:**

- Systemd optimization suite added: `journald.conf.d/`, `system.conf.d/`, `user.conf.d/`, `coredump.conf.d/`, `systemd-logind.service.d/` — all centralized under `etc/systemd/`
- `etc/skel/.bin/edu-check-optimizations` added (607 lines) — validates ZRAM, BBR, THP, GPU, kernel params live on the running system
- `usr/local/share/edu/` renamed to `usr/local/share/kiro/` (pacman.conf, gpg.conf, nsswitch.conf, mirrorlist)
- `etc/sysctl.d/99-kiro-optimizations.conf` and full `etc/udev/rules.d/` rule set added for kernel/device tuning
- `README.md` written documenting all kernel params, udev rules, and systemd settings with validation status
- Alacritty theme renamed from `default-arcolinux.toml` to `default-kiro.toml`

**Removed (legacy cleanup):**

- `etc/modprobe.d/` — all entries (amdgpu, audio-hda, nvidia, realtek, intel-ethernet, nobeep, blacklist-watchdog, etc.)
- `etc/X11/xorg.conf.d/` — touchpad and killX rules
- `etc/samba/` — smb.conf examples
- `etc/pacman.d/hooks/` — bootloader hook
- `etc/skel/.bin/` — powermenu-change-colors, powermenu-change-style, starwars
- `etc/skel/.config/nlogout/` — entire nlogout application (source, themes, binary)
- `etc/skel/.config/nitrogen/` and `etc/skel/.config/powermenu/`
- `usr/local/bin/` — ~20 system scripts (sfetch, skel, use, var, velo, sysinfo, toggle-chaotic-repo, remove-socials, and others)
- `usr/share/backgrounds/arco/` — ArcoLinux wallpapers

**Files Modified:** `etc/systemd/**`, `etc/sysctl.d/99-kiro-optimizations.conf`, `etc/udev/rules.d/**`, `etc/skel/.bin/edu-check-optimizations`, `usr/local/share/kiro/**`, `README.md`, `LICENSE`, `.gitignore`
