export PYTHONDONTWRITEBYTECODE=1 PYTHONNOUSERSITE=1 &&

wheel_dir=$(mktemp -d "$PWD/.lss-wheel.XXXXXX") &&
stage=$(mktemp -d "$PWD/.lss-stage.XXXXXX") &&
python3 -m build --wheel --no-isolation --outdir "$wheel_dir" &&
test -f "$wheel_dir"/*.whl &&
python3 -m installer --validate-record=all --destdir="$stage" "$wheel_dir"/*.whl &&

test -d "$stage/usr" &&
test -n "$(find "$stage/usr" -type f -path '*/pyproject_metadata/__init__.py' -print -quit)" &&
prepare_install &&
cp -rfv --preserve=mode,ownership --remove-destination "$stage"/usr/* /usr/
