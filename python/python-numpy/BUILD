if in_depends $MODULE lapack; then
  LAP="-Csetup-args=-Dlapack=lapack"
fi &&

python -m build --wheel $LAP &&

prepare_install &&
python -m installer --destdir=/ dist/*.whl
