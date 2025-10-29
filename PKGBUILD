pkgname=fcitx5-chinese-addons
pkgver=5.1.10
_py_stroke_ver=20250329
_py_table_ver=20121124
pkgrel=1
pkgdesc="Addons related to Chinese, including IME previous bundled inside fcitx4"
arch=('x86_64')
url="https://github.com/fcitx/fcitx5-chinese-addons"
license=(
    'GPL-2.0-or-later'
    'LGPL-2.1-or-later'
)
depends=(
    'curl'
    'fcitx5-qt'
    'libime'
    'opencc'
    'qt6-qtwebengine'
)
makedepends=(
    'boost'
    'cmake'
    'extra-cmake-modules'
    'fcitx5-lua'
    'git'
    'ninja'
)
source=(git+ssh://git@github.com/fcitx/fcitx5-chinese-addons.git#tag=${pkgver}
    https://download.fcitx-im.org/data/py_stroke-${_py_stroke_ver}.tar.gz
    https://download.fcitx-im.org/data/py_table-${_py_table_ver}.tar.gz)
noextract=(py_stroke-${_py_stroke_ver}.tar.gz
    py_table-${_py_table_ver}.tar.gz)
sha256sums=(69e0e05de381e4bc55e87d6edf54bd62815b2b29e1e9ef5d7cd9426b845c3194
    c1a7ca7225d3614ab83353fc827503006a980447762018f53760425d7b5303a6
    42146ac97de6c13d55f9e99ed873915f4c66739e9c11532a34556badf9792c04)

prepare() {
    cd ${pkgname}

    # fix tests: https://github.com/fcitx/fcitx5-chinese-addons/pull/238
    git cherry-pick -n 666f8d04548af7e47958de63fe7aa9da3f0e76c1

    mv ${srcdir}/py_stroke-${_py_stroke_ver}.tar.gz modules/pinyinhelper/
    mv ${srcdir}/py_table-${_py_table_ver}.tar.gz modules/pinyinhelper/

    # grep to make sure the version is correct
    grep "PY_STROKE_VER ${_py_stroke_ver}" modules/pinyinhelper/CMakeLists.txt
    grep "PY_TABLE_VER ${_py_table_ver}" modules/pinyinhelper/CMakeLists.txt

}

build() {
    cd ${pkgname}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D BUILD_SHARED_LIBS=ON
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
