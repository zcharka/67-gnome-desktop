pkgname=67-gnome-desktop
pkgver=1.0
pkgrel=1
pkgdesc='Package for GNOME modified for 67OS'
arch=('any')
url='https://github.com/zcharka'
license=('GPL-3.0-or-later')  # albo GPL-3.0-only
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
	'gnome-software'
	'gnome-system-monitor'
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
	'power-profiles-daemon'
)

package() {
    cd "$startdir"

    local dir
    for dir in etc usr; do
        if [[ -d $dir ]]; then
            cp -dr --no-preserve=ownership "$dir" "$pkgdir/"
        fi
    done
}
