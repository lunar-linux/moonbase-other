# Fix Makefile
sedit 's|TINYXML_USE_STL := NO|TINYXML_USE_STL := YES|' Makefile &&
sedit 's:-Wall -Wno-unknown-pragmas -Wno-format:${CXXFLAGS} -fPIC:' Makefile &&

make &&
g++ -fPIC $CXXFLAGS $LDFLAGS -o "libtinyxml.so.0.$VERSION" -shared \
    -Wl,-soname,"libtinyxml.so.0" $(ls *.o | grep -v xmltest)


prepare_install
install -Dm644 $SCRIPT_DIRECTORY/tinyxml.pc /usr/lib/pkgconfig/tinyxml.pc &&
install -Dm755 libtinyxml.so.0.$VERSION /usr/lib/libtinyxml.so.0.$VERSION &&
install -Dm644 tinyxml.h /usr/include/tinyxml.h &&
install -Dm644 tinystr.h /usr/include/tinystr.h &&
install -Dm644 readme.txt /usr/share/licenses/tinyxml/LICENSE &&

ln -sf /usr/lib/libtinyxml.so.0.$VERSION /usr/lib/libtinyxml.so &&
ln -sf /usr/lib/libtinyxml.so.0.$VERSION /usr/lib/libtinyxml.so.0
