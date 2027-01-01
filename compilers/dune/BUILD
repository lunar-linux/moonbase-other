_opts+=" --libdir=/usr/lib/ocaml   \
         --mandir=/usr/share/man   \
         --datadir=/usr/share      \
         --docdir=/usr/share/doc   \
         --sbindir=/usr/bin        \
         --etcdir=/etc             \
         --bindir=/usr/bin"

./configure $_opts &&
ocaml boot/bootstrap.ml --verbose &&

if module_installed ocaml-pcre2; then
_dune_release_pkgs=('dune'
    'dune-build-info'
    'dune-configurator'
    'dune-private-libs'
    'dune-rpc'
    'dune-site'
    'chrome-trace'
    'dyn'
    'fs-io'
    'ordering'
    'stdune'
    'xdg'
    'top-closure'
    'ocamlc-loc'
)

local dune_release_pkgs='dummy' &&
for _pkg in "${_dune_release_pkgs[@]}"; do
      dune_release_pkgs+=",${_pkg}"
    done
    dune_release_pkgs="${dune_release_pkgs#dummy,}"
    echo "Building packages: ${dune_release_pkgs}"

    ./_boot/dune.exe build @install -p "${dune_release_pkgs}" --profile dune-bootstrap --display short
  else
    ./_boot/dune.exe build @install -p dune --profile dune-bootstrap --display short
fi &&

prepare_install &&
if module_installed ocaml-pcre2; then
for _pkg in "${_dune_release_pkgs[@]}"; do
      ./dune.exe install "${_pkg}" --prefix=/usr --docdir=/usr/share/doc --libdir="$(ocamlfind printconf destdir)"
done
  else
   ./dune.exe install dune $_opts
fi
