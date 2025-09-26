pkgname=xvidcore
pkgver=1.3.7
pkgrel=1
pkgdesc="XviD is an open source MPEG-4 video codec"
arch=('x86_64')
url="https://www.xvid.com"
license=('GPL-2.0-or-later')
depends=('glibc')
makedepends=('nasm')
source=(https://downloads.xvid.com/downloads/${pkgname}-${pkgver}.tar.gz
    xvidcore-c23.patch)
sha256sums=(abbdcbd39555691dd1c9b4d08f0a031376a3b211652c0d8b3b8aa9be1303ce2d
    25d8e5a66ec0f4faac4f903f297a8f275016876df6b35425f25003b0bea2d4b9)

prepare() {
    cd ${pkgname}

    patch -Np1 -i ${srcdir}/xvidcore-c23.patch
}

build() {
    cd ${pkgname}/build/generic

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}/build/generic

    make DESTDIR=${pkgdir} install
}
