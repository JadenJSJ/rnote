# Maintainer: Orhun Parmaksız <orhun@archlinux.org>
# Contributor: Igor Dyatlov <dyatlov.igor@protonmail.com>

_pkgname=rnote
pkgname=rnote-tablet-fix
pkgver=0.13.1
pkgrel=1
pkgdesc="A simple drawing application to create handwritten notes (Patched for GTK/Tablet input issue #7793)"
arch=('x86_64')
url="https://github.com/flxzt/rnote"
license=('GPL3')
depends=('gtk4' 'glib2' 'libadwaita' 'poppler-glib' 'gstreamer' 'alsa-lib')
makedepends=('meson' 'cargo' 'cmake' 'clang' 'git')
#checkdepends=('appstream-glib')
provides=("$_pkgname=$pkgver")
conflicts=("$_pkgname" "${_pkgname}-git")
source=("$pkgname-$pkgver.tar.gz::$url/archive/v$pkgver.tar.gz"
        "workaround_gtk_pen_down.patch")
b2sums=('695ec71c520af6df9f15a25eb857d6ce7bbf82ef0d0de57657b1ecbc53175a8d8750fc5d0d0d05e36bd5425c61e6dcead94f391bc86d50be2c994b32869f6510'
        '4ee6091a2b1444de89e6708aed547d37f7efcc19b0f0a34290b5bf1a84016399e3ac023bdb04d9eb676c3fb0c815913c28b24ab3cbdd786dddeaed7f5f2a2569')
options=('!lto')

# Apply the workaround patch from https://github.com/Doublonmousse/rnote/commit/5ab7d7d3f510ba6f27a596f04252cda24b4b6dd4
prepare() {
  cd "$_pkgname-$pkgver"
  patch -p1 < "../workaround_gtk_pen_down.patch"
}

build() {
  arch-meson "$_pkgname-$pkgver" build -Dcli=true
  meson compile -C build
}

#check() {
#  meson test -C build
#}

package() {
  meson install -C build --destdir "$pkgdir"
}

# vim: ts=2 sw=2 et:
