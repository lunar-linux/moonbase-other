dune build -p dune-private-libs,dune-site &&

prepare_install &&
dune install -p dune-private-libs,dune-site --prefix=/usr --libdir "$(ocamlfind printconf destdir)" --docdir=/usr/share/doc
