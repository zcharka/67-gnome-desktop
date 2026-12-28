
pkgname=67-gnome-desktop
pkgver=1.0
pkgrel=2
pkgdesc='Package for GNOME modified for 67OS'
arch=('any')
url='https://github.com/zcharka'
license=('GPL-3.0-or-later')

depends=(
    'power-profiles-daemon'
    'colord-gtk-common'
    'colord-gtk4'
    'cups-pk-helper'
    'gnome-keybindings'
    'gsound'
    'ibus'
    'libgdm'
    'libibus'
    'libnma-gtk4'
    'libspelling'

    'baobab'
    'decibels'
    'epiphany'
    'gdm'
    'gnome-backgrounds'
    'gnome-calculator'
    'gnome-calendar'
    'gnome-characters'
    'gnome-clocks'
    'gnome-color-manager'
    'gnome-connections'
    'gnome-console'
    'gnome-contacts'
    'gnome-control-center'
    'gnome-disk-utility'
    'gnome-extensions-app'
    'gnome-font-viewer'
    'gnome-keyring'
    'gnome-logs'
    'gnome-maps'
    'gnome-menus'
    'gnome-music'
    'gnome-remote-desktop'
    'gnome-session'
    'gnome-settings-daemon'
    'gnome-shell'
    'gnome-shell-extensions'
    'gnome-shell-extension-appindicator'
    'gnome-software'
    'gnome-system-monitor'
    'gnome-terminal'
    'gnome-text-editor'
    'gnome-tour'
    'gnome-user-docs'
    'gnome-user-share'
    'gnome-weather'

    'grilo-plugins'
    'gvfs'
    'gvfs-afc'
    'gvfs-dnssd'
    'gvfs-goa'
    'gvfs-mtp'
    'gvfs-nfs'
    'gvfs-onedrive'
    'gvfs-smb'
    'gvfs-wsdd'

    'loupe'
    'malcontent'
    'nautilus'
    'orca'
    'papers'
    'rygel'
    'showtime'
    'simple-scan'
    'snapshot'
    'sushi'
    'tecla'
    'xdg-desktop-portal-gnome'
    'xdg-user-dirs-gtk'
    'yelp'

    'dconf'
    'pacman-contrib'
)

makedepends=(
    'unzip'
)

# GNOME Shell 51 compatible extension versions
_gsconnect_ver=74
_rwc_ver=26
_arch_update_ver=68
_blur_my_shell_ver=81
_dash_to_dock_ver=111
_quick_settings_audio_panel_ver=108
_gtk4_ding_ver=100.34

source=(
    "gsconnect.zip::https://extensions.gnome.org/extension-data/gsconnectandyholmes.github.io.v${_gsconnect_ver}.shell-extension.zip"
    "rounded-window-corners.zip::https://extensions.gnome.org/extension-data/rounded-window-cornersfxgn.v${_rwc_ver}.shell-extension.zip"
    "arch-update.zip::https://extensions.gnome.org/extension-data/arch-updateRaphaelRochet.v${_arch_update_ver}.shell-extension.zip"
    "blur-my-shell.zip::https://extensions.gnome.org/extension-data/blur-my-shellaunetx.v${_blur_my_shell_ver}.shell-extension.zip"
    "dash-to-dock.zip::https://extensions.gnome.org/extension-data/dash-to-dockmicxgx.gmail.com.v${_dash_to_dock_ver}.shell-extension.zip"
    "quick-settings-audio-panel.zip::https://extensions.gnome.org/extension-data/quick-settings-audio-panelrayzeq.github.io.v${_quick_settings_audio_panel_ver}.shell-extension.zip"
    "gtk4-ding.zip::https://extensions.gnome.org/extension-data/gtk4-dingsmedius.gitlab.com.v${_gtk4_ding_ver}.shell-extension.zip"
)

noextract=(
    'gsconnect.zip'
    'rounded-window-corners.zip'
    'arch-update.zip'
    'blur-my-shell.zip'
    'dash-to-dock.zip'
    'quick-settings-audio-panel.zip'
    'gtk4-ding.zip'
)

# Replace these placeholders using updpkgsums before building.
sha256sums=(
    'SKIP'
    'SKIP'
    'SKIP'
    'SKIP'
    'SKIP'
    'SKIP'
    'SKIP'
)

package() {
    cd "$startdir"

    # Copy the repository's existing configuration.
    local dir
    for dir in etc usr; do
        if [[ -d "$dir" ]]; then
            cp -dr --no-preserve=ownership "$dir" "$pkgdir/"
        fi
    done

    # System-wide GNOME Shell extensions.
    local extdir="$pkgdir/usr/share/gnome-shell/extensions"

    install -d "$extdir"

    # GSConnect
    install -d "$extdir/gsconnect@andyholmes.github.io"
    unzip -q "$srcdir/gsconnect.zip" \
        -d "$extdir/gsconnect@andyholmes.github.io"

    # Rounded Window Corners Reborn
    install -d "$extdir/rounded-window-corners@fxgn"
    unzip -q "$srcdir/rounded-window-corners.zip" \
        -d "$extdir/rounded-window-corners@fxgn"

    # Arch Linux Updates Indicator
    install -d "$extdir/arch-update@RaphaelRochet"
    unzip -q "$srcdir/arch-update.zip" \
        -d "$extdir/arch-update@RaphaelRochet"

    # Blur My Shell
    install -d "$extdir/blur-my-shell@aunetx"
    unzip -q "$srcdir/blur-my-shell.zip" \
        -d "$extdir/blur-my-shell@aunetx"

    # Dash to Dock
    install -d "$extdir/dash-to-dock@micxgx.gmail.com"
    unzip -q "$srcdir/dash-to-dock.zip" \
        -d "$extdir/dash-to-dock@micxgx.gmail.com"

    # Quick Settings Audio Panel
    install -d "$extdir/quick-settings-audio-panel@rayzeq.github.io"
    unzip -q "$srcdir/quick-settings-audio-panel.zip" \
        -d "$extdir/quick-settings-audio-panel@rayzeq.github.io"

    # GTK4 Desktop Icons NG
    install -d "$extdir/gtk4-ding@smedius.gitlab.com"
    unzip -q "$srcdir/gtk4-ding.zip" \
        -d "$extdir/gtk4-ding@smedius.gitlab.com"
}
