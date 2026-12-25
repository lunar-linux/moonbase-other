export PYTHONDONTWRITEBYTECODE=1 &&

python -m build -w &&

prepare_install &&

python -m installer --overwrite-existing --destdir=/ dist/*.whl
