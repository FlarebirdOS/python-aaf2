pkgname=python-aaf2
pkgver=1.7.1
pkgrel=1
pkgdesc="Read and write Advanced Authoring Format (AAF) files"
arch=('x86_64')
url="http://pyaaf.readthedocs.io"
license=('MIT')
depends=('python')
makedepends=(
    'git'
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(git+ssh://git@github.com/markreidvfx/pyaaf2.git#tag=v${pkgver})
sha256sums=(41225a8d69638b8ac2a23dd35e3792bbf612af537ff9b5fd50a8bbbd7a49be4d)

build() {
    cd pyaaf2

    python3 -m build --wheel --no-isolation
}

package() {
    cd pyaaf2

    python3 -m installer -d ${pkgdir} dist/*.whl
}
