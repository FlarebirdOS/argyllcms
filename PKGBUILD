pkgname=argyllcms
pkgver=3.3.0
pkgrel=1
pkgdesc="An ICC compatible color management system with support for different colorimeter hardware"
arch=('x86_64')
url="https://www.argyllcms.com/"
license=(
    'AGPL-3.0-or-later'
    'GPL-2.0-or-later'
    'GPL-3.0-or-later'
    'MIT'
    'GFDL-1.3-or-later'
)
depends=(
    'libpng'
    'libtiff'
    'libxscrnsaver'
    'libxinerama'
    'libxxf86vm'
    'libxrandr'
    'openssl'
)
makedepends=(
    'ftjam'
    'zip'
    'unzip'
)
source=(https://www.argyllcms.com/Argyll_V${pkgver}_src.zip
    argyllcms-bool.patch)
sha256sums=(69db1c9ef66f8cacbbbab4ed9910147de6100c3afd17a0a8c12e6525b778e8ce
    b6d1c40d8022c3e2088e14935d663c9cf21c1b0a037faead1a879c43bbbb845f)

prepare() {
    cd Argyll_V${pkgver}

    # Apply GCC/C23 bool typedef fix
    patch -Np1 -i ${srcdir}/argyllcms-bool.patch

    # Use hwdb builtin, instead of the obsolete usb-db in the udev rules.
    sed -i 's:^TEST=="/lib/udev/usb-db", IMPORT{program}="usb-db %p":IMPORT{builtin}="hwdb --subsystem=usb":' usb/55-Argyll.rules

    # Use LDFLAGS
    echo "LINKFLAGS += ${LDFLAGS} ;" >> Jamtop
}

build() {
    cd Argyll_V${pkgver}

    CCOPTFLAG="${CFLAGS}"
    CC="${CHOST}-gcc"

    jam -q -fJambase ${MAKEFLAGS} -sPREFIX=/usr -sDESTDIR=${pkgdir} -sREFSUBDIR=share/argyllcms/ref all
}

package() {
    cd Argyll_V${pkgver}

    jam -q -fJambase ${MAKEFLAGS} -sPREFIX=/usr -sDESTDIR=${pkgdir} -sREFSUBDIR=share/argyllcms/ref install

    rm ${pkgdir}/usr/bin/License.txt

    rm {doc,ref}/afiles
    install -Dm644 doc/*.* -t ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
    install -Dm644 doc/ccmxs/*.ccmx -t ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}/ccmxs/

    install -Dm644 usb/55-Argyll.rules -t ${pkgdir}/usr/lib/udev/rules.d/
}
