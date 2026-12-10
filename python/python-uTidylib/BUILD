export PYTHONDONTWRITEBYTECODE=1 &&

# uTidylib 1.1.0 dropped setup.py and builds from pyproject.toml with the
# setuptools backend, so default_python3_build (which calls setup.py) no
# longer works. Build a wheel with pip instead and install it from dist.
pip3 wheel -w dist --no-deps $PWD &&

prepare_install &&
pip3 install --no-index --no-user --find-links dist utidylib
