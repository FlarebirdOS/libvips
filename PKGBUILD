pkgname=libvips
pkgver=8.17.3
pkgrel=1
pkgdesc="A fast image processing library with low memory needs"
arch=('x86_64')
license=('LGPL-2.1-or-later')
url="https://libvips.github.io/libvips/"
depends=(
    'cairo'
    'cfitsio'
    'fftw'
    'highway'
    'lcms2'
    'libarchive'
    'libcgif'
    'libexif'
    'libimagequant'
    'librsvg'
    'libwebp'
    'openexr'
    'openjpeg'
    'pango'
)
makedepends=(
    'glib2-devel'
    'gobject-introspection'
    'imagemagick'
    'libheif'
    'libjxl'
    'meson'
    'openslide'
    'poppler-glib'
    'python-gi-docgen'
)
source=(https://github.com/libvips/libvips/releases/download/v${pkgver}/vips-${pkgver}.tar.xz)
sha256sums=(41e9a1439cd57dcc6d4435a085e2cfe181d9da1962fa84a484f09e8b536e4b77)

build() {
    cd vips-${pkgver}

    local meson_args=(
        -Ddocs=true
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd vips-${pkgver}

    ${meson_install} ${pkgdir}
}
