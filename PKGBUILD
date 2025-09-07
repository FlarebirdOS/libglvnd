pkgname=libglvnd
pkgver=1.7.0
pkgrel=1
pkgdesc="The GL Vendor-Neutral Dispatch library"
arch=('x86_64')
url="https://gitlab.freedesktop.org/glvnd/libglvnd"
license=(
    'MIT'
    'GPL-2.0'
    'BSD-3-Clause'
)
depends=('libxext')
makedepends=(
    'libx11'
    'libxext'
    'meson'
    'python'
    'xorgproto'
)
source=(https://gitlab.freedesktop.org/glvnd/libglvnd/-/archive/v${pkgver}/${pkgname}-v${pkgver}.tar.gz)
sha256sums=(2b6e15b06aafb4c0b6e2348124808cbd9b291c647299eaaba2e3202f51ff2f3d)

build() {
    cd ${pkgname}-v${pkgver}

    local meson_args=(
        -D gles1=false
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-v${pkgver}

    ${meson_install} ${pkgdir}
}
