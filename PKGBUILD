pkgname=ffmpeg-minimal
pkgver=1.1.0
pkgrel=1
pkgdesc="Video Encoder using FFMPEG with minimal GUI"
arch=('any')
license=('MIT')
depends=('ffmpeg' 'bash' 'fzf' 'gawk')
source=('ffmpeg-minimal.sh' 'ffmpeg-minimal.desktop' 'LICENSE')
sha256sums=('f5008d40c1777a00ea5ce2afe61f30d23ef993ccf7c1fdadeef0c39ba2dbc6d1'
            '6198ce4971dba175ec01aed94022209f62dc4ab7b94a0ab061845da4217b0bf4'
            'fe0f1660d9f7dffb1b54efbe56b0445ac664aca1d0b76578de72bc1216dd1790')

package() {
    install -Dm755 ffmpeg-minimal.sh "$pkgdir/usr/bin/ffmpeg-minimal"
    install -Dm644 ffmpeg-minimal.desktop "$pkgdir/usr/share/applications/ffmpeg-minimal.desktop"
    install -Dm644 LICENSE "$pkgdir/usr/share/licenses/${pkgname}/LICENSE"
}
