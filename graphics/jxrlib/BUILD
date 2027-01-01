# Use system build flags
sed -e "s|^CC=cc|CC=cc $CFLAGS $LDFLAGS|" -i Makefile &&

make SHARED=1 DIR_INSTALL=/usr &&

prepare_install &&

make SHARED=1 DIR_INSTALL="/usr" install &&

install -Dm644 LICENSE -t /usr/share/licenses/$MODULE &&

# Fix install dir in pc file
sed -e 's|/build/jxrlib/pkg/jxrlib||' -i /usr/lib/pkgconfig/libjxr.pc
