pkgname=nghttp2
pkgver=1.67.1
pkgrel=2
pkgdesc="Framing layer of HTTP/2 is implemented as a reusable C library"
arch=('x86_64')
url="https://nghttp2.org/"
license=('MIT')
depends=('glibc')
source=(https://github.com/nghttp2/nghttp2/releases/download/v${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(153972aad57e7bf9d911666df7613f2390acf37ea7e1a97a0c5567e90f98e830)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        --enable-lib-only
        --docdir=/usr/share/doc/${pkgname}-${pkgver}
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
