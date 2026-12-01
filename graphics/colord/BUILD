export LANG='en_US.UTF-8'
add_priv_group colord &&
# colord is a system service account and must not have a login shell.
# Without -s, useradd falls back to the system default shell (often
# /bin/bash), which makes display managers list colord as a regular user.
add_priv_user colord -d /var/run/colord -g colord -s /sbin/nologin &&

OPTS+=" -Dman=false \
        -Ddaemon_user=colord \
        -Dlibcolordcompat=true"

if module_installed systemd; then
  OPTS+=" -Dsystemd=true"
else
  OPTS+=" -Dsystemd=false"
fi

default_meson_build &&

if in_depends $MODULE bash-completion; then
	chmod -f 644 /usr/share/bash-completion/completions/colormgr
fi
