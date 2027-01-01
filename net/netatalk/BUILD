OPTS+=" -Dwith-appletalk=true \
        -Dwith-bdb-version=5.3 \
        -Dwith-dtrace=false \
        -Dwith-init-hooks=false \
        -Dwith-lockfile-path=/run \
        -Dwith-spooldir=/var/spool/netatalk"

if module_installed systemd; then
  OPTS+=" -Dwith-init-style=systemd"
fi

default_meson_build
