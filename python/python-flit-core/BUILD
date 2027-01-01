export PYTHONDONTWRITEBYTECODE=1 &&

python3 -E -S -B -m flit_core.wheel &&

python3 -E -S -B bootstrap_install.py \
  --install-root "$PWD/__destdir" dist/flit_core-*.whl &&

python3 -E -S -m compileall -q -f -o 0 -o 1 \
  -s "$PWD/__destdir" -p / "$PWD/__destdir/usr" &&

prepare_install &&
install_destdir "$PWD/__destdir"
