export PYTHONDONTWRITEBYTECODE=1 &&

python3 -m flit_core.wheel &&

python3 -E -S -B - <<'PY' &&
import sysconfig
from pathlib import Path
from zipfile import ZipFile

dest = Path("__destdir") / sysconfig.get_path("purelib").lstrip("/")
wheel, = Path("dist").glob("*.whl")

with ZipFile(wheel) as archive:
    assert all(
        Path(name).parts[0] in ("pyproject_hooks", "pyproject_hooks-1.3.3.dist-info")
        and ".." not in Path(name).parts
        for name in archive.namelist()
    )
    archive.extractall(dest)
PY

python3 -E -S -m compileall -q -f -o 0 -o 1 \
  -s "$PWD/__destdir" -p / "$PWD/__destdir/usr" &&

prepare_install &&
install_destdir "$PWD/__destdir"
