pip3 install --no-index --no-deps --no-user $SOURCE_CACHE/$SOURCE4 &&

pip3 wheel -w dist --no-deps --no-build-isolation $PWD &&

prepare_install &&
pip3 install --no-index --no-user --find-links dist babel
