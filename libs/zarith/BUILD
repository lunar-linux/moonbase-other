export CFLAGS+=' -ffat-lto-objects'
export CXXFLAGS+=' -ffat-lto-objects'
# ocamlmklib rejects raw -Wl,... flags; it only accepts -Wl,-rpath,...
unset LDFLAGS

./configure -installdir /usr/lib/ocaml &&

make -j ${MAKES:-1}
prepare_install &&
OCAMLFIND_LDCONF=ignore make install
