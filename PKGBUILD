pkgname=python-watchfiles
pkgver=1.1.1
pkgrel=1
pkgdesc="Simple, modern and high performance file watching and code reload in Python"
arch=('x86_64')
url="https://github.com/samuelcolvin/watchfiles"
license=('MIT')
depends=(
    'gcc-libs'
    'glibc'
    'python'
    'python-anyio'
)
makedepends=(
    'python-build'
    'python-installer'
    'python-maturin'
)
source=(https://github.com/samuelcolvin/watchfiles/archive/v${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(48fdf058a68dd763ddb246319f3fd16d6f2a0c713fb89b7c9aa2aca1e39d1dc9)

prepare() {
    cd ${pkgname#*-}-${pkgver}

    # This prevents tests from detecting the watchfiles module.
    rm -v tests/__init__.py
}

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
