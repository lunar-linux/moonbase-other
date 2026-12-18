JVM_DIR=/usr/lib/jvm/java-25-openjdk &&
IMAGE_DIR=build/linux-x86_64-server-release/images &&

# OpenJDK ignores CFLAGS/CXXFLAGS/LDFLAGS from the environment and warns;
# pass them through --with-extra-*. -fexceptions breaks the ZGC link.
J_CFLAGS="${CFLAGS/-fexceptions/} -fcommon" &&
J_CXXFLAGS="${CXXFLAGS/-fexceptions/} -fcommon" &&
J_LDFLAGS="$LDFLAGS" &&
unset CFLAGS CXXFLAGS LDFLAGS MAKEFLAGS &&

bash configure \
  --with-boot-jdk=$SOURCE_DIRECTORY/jdk-$BOOT_JDK \
  --with-version-build=$BUILD_NUM \
  --with-version-pre="" \
  --with-version-opt="" \
  --with-vendor-name="Lunar Linux" \
  --with-jobs=${MAKES:-1} \
  --with-stdc++lib=dynamic \
  --with-extra-cflags="$J_CFLAGS" \
  --with-extra-cxxflags="$J_CXXFLAGS" \
  --with-extra-ldflags="$J_LDFLAGS" \
  --with-libjpeg=system \
  --with-giflib=system \
  --with-libpng=system \
  --with-lcms=system \
  --with-zlib=system \
  --with-harfbuzz=system \
  --with-jvm-features=zgc,shenandoahgc \
  --with-native-debug-symbols=none \
  --enable-unlimited-crypto \
  --disable-warnings-as-errors &&

# OpenJDK rejects 'make -jN' (parallelism comes from --with-jobs above), and
# lunar's make wrapper adds -j$MAKES to every make call, so drop MAKES now
unset MAKES &&
make images &&

# https://bugs.openjdk.org/browse/JDK-8173610
find $IMAGE_DIR/jdk -name '*.so' -exec chmod +x {} \; &&

prepare_install &&

# Copy the image contents, not the dir: if $JVM_DIR already exists (e.g. left
# over from a failed install) "cp -a jdk $JVM_DIR" would nest it as $JVM_DIR/jdk
install -d $JVM_DIR &&
cp -a $IMAGE_DIR/jdk/. $JVM_DIR/ &&

# Use the system CA store: the keystore is generated from ca-certificates by
# the update hook (run from POST_INSTALL and on every update-ca-certificates)
ln -sf /etc/ssl/certs/java/cacerts $JVM_DIR/lib/security/cacerts &&
install -Dm755 $SCRIPT_DIRECTORY/update-java-cacerts \
               /etc/ca-certificates/update.d/$MODULE &&

# Versioned man pages so several JDKs can coexist (java-openjdk25.1, ...).
# Since JDK 24 they are generated from markdown with pandoc; there is no
# pandoc module, so the image usually has none and this loop is skipped.
shopt -s nullglob &&
for MAN in $IMAGE_DIR/jdk/man/man1/*.1; do
  NAME=$(basename $MAN .1)
  install -Dm644 $MAN /usr/share/man/man1/$NAME-openjdk25.1 || exit 1
done
