if in_depends $MODULE opus; then
  CFLAGS="-I/usr/include/opus"
fi &&

OPTS+=" -D glib-checks=enabled \
        -D glib-asserts=enabled \
        -D doc=disabled \
        -D doc=disabled \
        -D tests=disabled \
        -D tremor=disabled \
        -D examples=disabled "

default_meson_build
