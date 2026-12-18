sedit 's:-Werror:-Wno-error:g' CMakeLists.txt &&

OPTS+=" -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=/usr \
        -DALSOFT_DLOPEN=OFF \
        -DALSOFT_EXAMPLES=OFF \
        -DALSOFT_ENABLE_MODULES=OFF \
        -DALSOFT_CPUEXT_NEON=OFF
        -Wno-author"

cmake -B $MODULE-$VERSION -S . -G Ninja $OPTS &&
cmake --build $MODULE-$VERSION &&

prepare_install &&
cmake --install $MODULE-$VERSION

mkdir -p /etc/openal &&

if [ ! -e /etc/openal/alsoft.conf ]; then
  install -m 644 $SOURCE_DIRECTORY/alsoftrc.sample /etc/openal/alsoft.conf
fi
