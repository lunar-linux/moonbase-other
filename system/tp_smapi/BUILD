KVER=$(installed_version linux) &&
KBUILD="/lib/modules/$KVER/build" &&
MODULE_DIR="/lib/modules/$KVER/extramodules" &&

test -n "$KVER" &&
test -d "$KBUILD" &&

make KVER="$KVER" KBUILD="$KBUILD" &&

test -f thinkpad_ec.ko &&
test -f tp_smapi.ko &&

strip --strip-debug thinkpad_ec.ko tp_smapi.ko &&
gzip thinkpad_ec.ko tp_smapi.ko &&

prepare_install &&

mkdir -p "$MODULE_DIR" &&
install -m644 thinkpad_ec.ko.gz tp_smapi.ko.gz "$MODULE_DIR/" &&

echo "$MODULE" |
    install -Dm644 /dev/stdin "/usr/lib/modules-load.d/${MODULE}.conf"
