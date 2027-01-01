# Refer to; https://github.com/neovim/neovim/issues/2557
CFLAGS="-U_FORTIFY_SOURCE -D_FORTIFY_SOURCE=2"
CXXFLAGS="-U_FORTIFY_SOURCE -D_FORTIFY_SOURCE=2"

OPTS+=" -DCMAKE_INSTALL_PREFIX=/usr \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_INSTALL_LIBDIR=lib \
        -DCACHE_PRG=OFF \
        -Wno-dev"

# Neovim needs its language parsers for :help, Lua and Markdown files. This
# downloads the versions named in cmake.deps/deps.txt and checks their sha256.
cmake -S cmake.deps -B .deps -G Ninja \
      -DCMAKE_BUILD_TYPE=Release \
      -DUSE_BUNDLED=OFF \
      -DUSE_BUNDLED_TS_PARSERS=ON &&
cmake --build .deps &&

cmake -B $MODULE-$VERSION -S . -G Ninja $OPTS &&
cmake --build $MODULE-$VERSION &&

prepare_install
cmake --install $MODULE-$VERSION &&

# Make vim modules work
mkdir -p /usr/share/nvim &&

echo "set runtimepath+=/usr/share/vim/vimfiles" > /usr/share/nvim/sysinit.vim &&
install -Dm644 runtime/org.neovim.nvim.desktop -t /usr/share/applications/ &&
install -Dm644 runtime/org.neovim.nvim.appdata.xml -t /usr/share/metainfo/ &&
install -Dm644 runtime/nvim.png -t /usr/share/pixmaps/
