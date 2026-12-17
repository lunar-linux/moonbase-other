export PYTHONDONTWRITEBYTECODE=1 PYTHONNOUSERSITE=1 &&

wheel_dir=$(mktemp -d "$PWD/.lss-wheel.XXXXXX") &&
stage=$(mktemp -d "$PWD/.lss-stage.XXXXXX") &&

python -m build --wheel --no-isolation --outdir "$wheel_dir" &&
test -f "$wheel_dir"/*.whl &&
python -m installer --validate-record=all --destdir="$stage" "$wheel_dir"/*.whl &&

test -d "$stage/usr" &&

prepare_install &&

install_destdir "$stage"
