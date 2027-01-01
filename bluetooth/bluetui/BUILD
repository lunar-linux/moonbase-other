export CARGO_HOME=/var/cache/lunar-build/cargo &&
export CARGO_TARGET_DIR="$PWD/target" &&

(umask 077 && mkdir -p "$CARGO_HOME") &&

cargo fetch --locked &&
cargo build --release --locked --offline &&

test -x "$CARGO_TARGET_DIR/release/$MODULE" &&

prepare_install &&

install -Dm 755 "$CARGO_TARGET_DIR/release/$MODULE" -t "/usr/bin" &&
install -Dm 644 Readme.md -t "/usr/share/doc/$MODULE"
