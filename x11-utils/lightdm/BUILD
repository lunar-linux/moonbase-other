# configure only looks for moc, moc-qt5 and moc-qt6 in PATH
mkdir -p qt-moc &&
if in_depends $MODULE qt5; then
  source /etc/profile.d/qt5.rc &&
  ln -sf /usr/lib/qt5/bin/moc qt-moc/moc-qt5
fi &&

if in_depends $MODULE qt6-base; then
  source /etc/profile.d/qt6.rc &&
  ln -sf $QT6_DIR/qt6/bin/moc qt-moc/moc-qt6
fi &&
PATH+=":$SOURCE_DIRECTORY/qt-moc" &&

OPTS+=" --disable-static \
        --disable-tests \
        --disable-gtk-doc \
        --disable-libaudit \
        --with-greeter-user=lightdm" &&

# The release tarball is a plain git snapshot without a configure script.
# This has to run in BUILD since patch.d touches data/Makefile.am.
NOCONFIGURE=1 ./autogen.sh &&

default_build &&

install -m0755 $SCRIPT_DIRECTORY/Xsession /etc/lightdm/Xsession &&

# Allow the greeter to suspend, reboot and power off
install -m0644 $SCRIPT_DIRECTORY/lightdm.rules /usr/share/polkit-1/rules.d/lightdm.rules
