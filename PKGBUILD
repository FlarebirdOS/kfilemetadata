pkgname=kfilemetadata
pkgver=6.19.0
pkgrel=1
pkgdesc="A library for extracting file metadata"
arch=('x86_64')
url="https://community.kde.org/Frameworks"
license=(
    'LGPL-2.0-only'
    'LGPL-3.0-only'
)
groups=('kf6')
depends=(
    'gcc-libs'
    'glibc'
    'exiv2'
    'ffmpeg'
    'karchive'
    'kcodecs'
    'kconfig'
    'kcoreaddons'
    'ki18n'
    'poppler-qt'
    'qt6-qtbase'
    'taglib'
)
makedepends=(
    'catdoc'
    'cmake'
    'doxygen'
    'extra-cmake-modules'
    'kdegraphics-mobipocket'
    'libappimage'
    'qt6-qttools'
)
source=(https://download.kde.org/stable/frameworks/${pkgver%.*}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(5d465225826a06607234f29a6444883167ed2a921c7115c22e308343211541c1)

build() {
    cd ${pkgname}-${pkgver}

local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D CMAKE_SKIP_INSTALL_RPATH=ON
        -D BUILD_TESTING=OFF
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
