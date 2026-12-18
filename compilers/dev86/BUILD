# dev86's GNUmakefile forwards only selected targets to Makefile.
# Build bcc86 first to generate make.fil with the final Lunar paths.
COMPILE_FLAGS="-O2 -ffat-lto-objects -Wno-implicit-function-declaration -Wno-implicit-int -Wno-return-mismatch -std=gnu99" &&

make PREFIX=/usr MANDIR=/usr/share/man CFLAGS="$COMPILE_FLAGS" \
     bcc86 unproto copt as86 ld86 &&

# These targets exist in the generated make.fil, not in the wrapper Makefile.
PATH="$PWD/bin:$PATH" make -f make.fil TOPDIR="$PWD" \
     cpp ar86 objdump86 &&

# Native GCC flags must not leak into ncc (16-bit library compiler).
make PREFIX=/usr MANDIR=/usr/share/man \
     library lib-bsd alt-libs &&

prepare_install &&

make PREFIX=/usr MANDIR=/usr/share/man \
     install-bcc install-lib &&

make -C man MANDIR=/usr/share/man install
