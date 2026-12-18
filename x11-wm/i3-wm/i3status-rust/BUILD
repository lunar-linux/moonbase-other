cargo build --release --locked &&

prepare_install &&

install -Dm755 target/release/i3status-rs /usr/bin/i3status-rs &&

install -d /usr/share/$MODULE &&
cp -r files/icons files/themes /usr/share/$MODULE/ &&

install -Dm644 examples/config.toml /usr/share/doc/$MODULE/examples/config.toml
