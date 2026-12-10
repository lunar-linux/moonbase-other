export RUSTFLAGS='-A hidden_glob_reexports'

add_priv_user influxdb:influxdb -d /var/lib/influxdb &&

cargo build --release --locked -p influxdb3 &&

prepare_install &&
install -Dm755 target/release/influxdb3 -t /usr/bin &&
install -dm750 -o influxdb -g influxdb /var/lib/influxdb/{data,meta,hh}
