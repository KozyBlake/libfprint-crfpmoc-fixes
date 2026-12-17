# Maintainer: KozyBlake <thatonelinuxfan@gmail.com>
# Based on the AUR libfprint-crfpmoc-git PKGBUILD by acd407, Timothy Gu and Ivan Shapovalov

## links
# https://github.com/KozyBlake/libfprint-crfpmoc-fixes
# https://gitlab.freedesktop.org/Xelef2000/libfprint/-/tree/feature/crfpmoc
# https://gitlab.freedesktop.org/libfprint/libfprint

_pkgname="libfprint"
pkgname="$_pkgname-crfpmoc-fixes"
_commit=56442591a5c302a906289f30988fb50fc3d82ed6
pkgver=1.94.8.r337.g5644259
pkgrel=1
pkgdesc="Library for fingerprint readers, crfpmoc branch with fixes for newer Chromebook FPMCU firmware and kernels"
url="https://github.com/KozyBlake/libfprint-crfpmoc-fixes"
license=('LGPL-2.1-or-later')
arch=('x86_64')

depends=(
    libgudev
    libgusb
    nss
    pixman
)
makedepends=(
    git
    glib2-devel
    gobject-introspection
    gtk-doc
    meson
)
checkdepends=(
    python
    python-cairo
    python-gobject
    umockdev
)

provides=(
    "$_pkgname=$pkgver"
    'libfprint-2.so'
)
conflicts=("$_pkgname" "$_pkgname-crfpmoc-git")

_pkgsrc="$_pkgname"
_patches=(
    0001-crfpmoc-Fall-back-to-FP_INFO-v2-when-the-FPMCU-rejec.patch
    0002-crfpmoc-Leave-room-for-the-FP_MODE-response.patch
    0003-crfpmoc-Fix-the-MKBP-poll-source-callback-signature.patch
    0004-crfpmoc-Persist-the-template-encryption-seed-and-con.patch
)
# Pinned to the branch commit these patches were written and tested against
source=("$_pkgsrc"::"git+https://gitlab.freedesktop.org/Xelef2000/libfprint.git#commit=$_commit"
        "${_patches[@]}")
sha256sums=('SKIP'
            '81e4aa07b0858cf7e0b72f995861e30064b247fd06aaa57dfc50e7c7c149f03e'
            '1ee8f9e1f14563a792a91a5331dd28648dffd2c38687c063aa535d8c8a67a055'
            'de646accf7fbbd71bdddd326185c517aaac441a173f520bc37bee16602a7d4ee'
            'a67f0b09558bc1ded2a619f0ccdd5c7cc779c6509abe65bec6cabfd566d00496')

prepare() {
    cd "$_pkgsrc"
    local _p
    for _p in "${_patches[@]}"; do
        patch -Np1 -i "$srcdir/$_p"
    done
}

build() {
    local _meson_opts=(
        -Ddrivers=all
        -Dinstalled-tests=false
    )

    arch-meson "$_pkgsrc" build "${_meson_opts[@]}"
    meson compile -C build
}

check() {
    meson test -C build --print-errorlogs
}

package() {
    DESTDIR="$pkgdir" meson install -C build
}
