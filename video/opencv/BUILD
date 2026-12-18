if in_depends $MODULE qt6-5compat; then
  source /etc/profile.d/qt6.rc
fi &&

OPTS+=" -DBUILD_SHARED_LIBS=ON \
        -DOPENCV_GENERATE_PKGCONFIG=ON \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_PREFIX=/usr \
        -DOPENCV_EXTRA_MODULES_PATH=opencv_contrib-$VERSION/modules \
        -DBUILD_PERF_TESTS=OFF \
        -DBUILD_WITH_DEBUG_INFO=OFF \
        -DOPENCV_GENERATE_PKGCONFIG=ON \
        -DHDF5_NO_FIND_PACKAGE_CONFIG_FILE=ON \
        -DBUILD_DOCS=OFF \
        -Wno-author"

cmake -B $MODULE-$VERSION -S . -G Ninja $OPTS &&
cmake --build $MODULE-$VERSION &&

prepare_install &&
cmake --install $MODULE-$VERSION &&

ln -sf /usr/lib64/pkgconfig/opencv5.pc /usr/lib64/pkgconfig/opencv.pc &&
ln -sf /usr/include/opencv5/opencv2 /usr/include/opencv2
