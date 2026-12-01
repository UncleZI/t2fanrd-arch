# Maintainer: UncleZI
pkgname=t2fanrd-git
_pkgname=t2fanrd
pkgver=r21.01df44d
pkgrel=1
pkgdesc="T2 fan control daemon written in Rust"
url="https://github.com/UncleZI/t2fanrd-arch"
arch=('x86_64')
license=('GPL-3.0-or-later')
depends=('gcc-libs' 'glibc')
makedepends=('git' 'cargo')
provides=("$_pkgname")
conflicts=("$_pkgname" 't2fand')
replaces=('t2fand')
options=('!debug')
source=("git+https://github.com/sharpenedblade/$_pkgname"
         t2fanrd.service
       )
sha256sums=('SKIP'
            '47a417f0c532b5538af8237caa81d071e9861b5669676512e3a8a30df192001e')

pkgver() {
  cd "$_pkgname"
  printf "r%s.%s" "$(git rev-list --count HEAD)" "$(git rev-parse --short=7 HEAD)"
}

prepare() {
  cd "$_pkgname"
  export RUSTUP_TOOLCHAIN=stable
  cargo fetch --locked --target "$CARCH-unknown-linux-gnu"
}

build() {
  cd "$_pkgname"
  export RUSTUP_TOOLCHAIN=stable
  export CARGO_TARGET_DIR=target
  cargo build --frozen --release --all-features
}

package() {
  install -Dm755 "$_pkgname/target/release/t2fanrd" "$pkgdir/usr/bin/t2fanrd"
  install -Dm644 t2fanrd.service "$pkgdir/usr/lib/systemd/system/t2fanrd.service"
}
