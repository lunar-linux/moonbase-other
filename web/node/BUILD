export PYTHONDONTWRITEBYTECODE=1 

# /usr/lib/libnode.so uses malloc_usable_size, which is incompatible with fortification level 3,
# so lets avoid those who like to use faster, better optimizations.
export CFLAGS="${CFLAGS/_FORTIFY_SOURCE=3/_FORTIFY_SOURCE=2}"
export CXXFLAGS="${CXXFLAGS/_FORTIFY_SOURCE=3/_FORTIFY_SOURCE=2}"
export V=1
export BUILDTYPE=Release

OPTS+="	--prefix=/usr \
        --ninja \
        --enable-lto \
        --v8-enable-temporal-support \
        --without-npm \
        --shared-http-parser \
        --shared-ada \
        --shared-cares \
        --shared-sqlite \
        --shared-openssl \
        --shared-ffi \
        --shared-zlib"

mkdir -p /usr/lib/node_modules &&

./configure --prefix=/usr $OPTS &&

default_make
