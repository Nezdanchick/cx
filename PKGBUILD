pkgname=cx
pkgver=1.0.0
pkgrel=1
pkgdesc="Build and run CMake C/C++ projects automatically"
arch=('any')
license=('MIT')
depends=('bash' 'cmake' 'python')
optdepends=('ninja: faster builds')
source=('scripts/cx')
sha256sums=('SKIP')

package() {
    install -Dm755 "$srcdir/cx" "$pkgdir/usr/bin/cx"
}