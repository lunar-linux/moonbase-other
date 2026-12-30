./configure release -prefix /usr -no-ask \
             -libdir /usr/lib/ocaml/coq \
             -configdir /etc/xdg/coq \
             -docdir /usr/share/doc &&

make dunestrap &&
dune build --profile release -p rocq-runtime,coq-core,rocq-core,coqide-server &&

prepare_install &&
dune install --prefix=/usr --docdir /usr/share/doc rocq-runtime coq-core rocq-core coqide-server
