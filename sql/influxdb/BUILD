export RUSTFLAGS='-A hidden_glob_reexports'

# influxdb3_process/build.rs embeds the git commit at build time and panics with
# "attempting to embed empty git hash" when the source is a plain tarball instead
# of a git checkout, so hand it the commit the v3.12.3 tag points at.
export GIT_HASH=51f4ac865b8670e0d3555ae992639ec05ecc334e
export GIT_HASH_SHORT=51f4ac8

add_priv_user influxdb:influxdb -d /var/lib/influxdb &&

cargo build --release --locked -p influxdb3 &&

prepare_install &&
install -Dm755 target/release/influxdb3 -t /usr/bin &&
install -dm750 -o influxdb -g influxdb /var/lib/influxdb/{data,meta,hh}
