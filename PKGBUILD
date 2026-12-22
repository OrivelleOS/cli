pkgname=orivelle-cli
pkgver=0.1.0
pkgrel=1
pkgdesc='OrivelleOS developer and package deployment CLI'
arch=('x86_64')
license=('GPL3')
makedepends=('cargo')
depends=('openssh')
source=('orivelle-cli')
b2sums=('SKIP')

build() {
  cd "$srcdir/orivelle-cli"
  cargo build --release --locked
}

package() {
  cd "$srcdir/orivelle-cli"
  install -Dm755 target/release/orivelleos "$pkgdir/usr/bin/orivelleos"
}

