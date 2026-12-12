export PYTHONDONTWRITEBYTECODE=1 PYTHONNOUSERSITE=1 &&

# Remove the obsolete setuptools test command, not the library or tests
test "$(grep -Fxc 'from setuptools.command.test import test as TestCommand' setup.py)" = 1 &&
test "$(grep -Fxc 'class Tox(TestCommand):' setup.py)" = 1 &&
test "$(grep -c '^with open(' setup.py)" = 1 &&
test "$(grep -Ec '^[[:space:]]+tests_require=\['"'"'tox'"'"'\],$' setup.py)" = 1 &&
test "$(grep -Ec '^[[:space:]]+cmdclass=\{'"'"'test'"'"': Tox\},$' setup.py)" = 1 &&
sed -i \
    -e '/^from setuptools\.command\.test import test as TestCommand$/d' \
    -e '/^class Tox(TestCommand):$/,/^with open(/{ /^with open(/!d; }' \
    -e "/^[[:space:]]*tests_require=\['tox'\],$/d" \
    -e "/^[[:space:]]*cmdclass={'test': Tox},$/d" setup.py &&
! grep -Eq 'TestCommand|class Tox|tests_require|cmdclass' setup.py &&
grep -q '^setup(' setup.py &&
grep -q '^with open(' setup.py &&

wheel_dir=$(mktemp -d "$PWD/.lss-wheel.XXXXXX") &&
stage=$(mktemp -d "$PWD/.lss-stage.XXXXXX") &&
python3 -m build --wheel --no-isolation --outdir "$wheel_dir" &&
test -f "$wheel_dir"/*.whl &&
python3 -m installer --validate-record=all --destdir="$stage" "$wheel_dir"/*.whl &&

test -d "$stage/usr" &&
test -n "$(find "$stage/usr" -type f -path '*/sortedcontainers/__init__.py' -print -quit)" &&
prepare_install &&
cp -rfv --preserve=mode,ownership --remove-destination "$stage"/usr/* /usr/
