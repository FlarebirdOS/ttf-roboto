pkgname=ttf-roboto
pkgver=3.013
pkgrel=1
pkgdesc="Google's signature family of fonts"
arch=('x86_64')
url="https://github.com/googlefonts/roboto-3-classic"
license=('OFL-1.1')
source=(https://github.com/googlefonts/roboto-3-classic/releases/download/v${pkgver}/Roboto_v${pkgver}.zip)
sha256sums=(bc84d38add5e1c5a6c810de83a6e1afb474120e56b65d1c0cd869a62140b86b6)

package() {
  install -vDm644 -t ${pkgdir}/usr/share/fonts/TTF hinted/static/*.ttf
}
