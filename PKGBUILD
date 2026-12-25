# Maintainer: Dmytro Bagrii <dimich.dmb@gmail.com>

pkgname=pulseaudio-dell-latitude-5400-headset-fix
pkgver=0.1
pkgrel=1
pkgdesc="Fix input/output switch on jack plug for Dell Latitude 5400"
arch=(any)

source=(analog-input-internal-mic-dell-lat5400.conf
        analog-output-speaker-dell-lat5400.conf
        dell-latitude-5400.conf
        91-pulseaudio-dell-lat5400.rules)

sha256sums=('4118e402c141ae04ef29c7c0a609aa94146b69a1ab695440d31ba8183de538b9'
            '475e3d554a123a3f291c25878bffc7e62e53f5942e58eba12b62d490b6a58f53'
            '5b9eb8b5f9bac40933ca0ca03eafe09a41cc32aa454c0ba8b4e2408f8f71c487'
            'acab18d024cc1cc73a578c0a8dc30b4d3a0d203fd9231af93b5148f8f0459bc0')


package() {
  install -D -m0644 -t "${pkgdir}"/usr/share/pulseaudio/alsa-mixer/paths \
    analog-input-internal-mic-dell-lat5400.conf \
    analog-output-speaker-dell-lat5400.conf

  install -D -m0644 -t "${pkgdir}"/usr/share/pulseaudio/alsa-mixer/profile-sets \
    dell-latitude-5400.conf

  install -D -m0644 -t "${pkgdir}"/usr/lib/udev/rules.d \
    91-pulseaudio-dell-lat5400.rules
}
