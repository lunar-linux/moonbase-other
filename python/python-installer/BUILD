# Bootstrap without downloading build dependencies through pip
cd "$SOURCE_DIRECTORY" &&
export PYTHONDONTWRITEBYTECODE=1 PYTHONNOUSERSITE=1 &&

wheel_dir=$(mktemp -d "$PWD/.lss-wheel.XXXXXX") &&
stage=$(mktemp -d "$PWD/.lss-stage.XXXXXX") &&
python3 -m flit_core.wheel --outdir "$wheel_dir" &&
test -f "$wheel_dir"/*.whl &&

# Install the freshly built wheel with the installer from this source tree
PYTHONPATH="$PWD/src" python3 -m installer --validate-record=all \
    --destdir="$stage" "$wheel_dir"/*.whl &&

# Complete wheel installation in staging before removing the old module
test -d "$stage/usr" &&
prepare_install &&
cp -rfv --preserve=mode,ownership --remove-destination "$stage"/usr/* /usr/
