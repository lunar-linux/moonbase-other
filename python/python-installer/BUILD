export PYTHONDONTWRITEBYTECODE=1 &&

python3 -m flit_core.wheel &&

PYTHONPATH=src python3 -S -m installer \
  --validate-record=all --destdir="$PWD/__destdir" dist/*.whl &&

prepare_install &&
install_destdir "$PWD/__destdir"
