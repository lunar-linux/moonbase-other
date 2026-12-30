cargo fetch --locked --target host-tuple &&

# prefer system zstd
export ZSTD_SYS_USE_PKG_CONFIG=1
cargo build --frozen --release --package mold-cli &&

prepare_install
PREFIX=/usr LIBEXECDIR=/usr/lib ./install-mold.sh
