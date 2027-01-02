add_priv_user redis:redis -G redis -d /var/lib/redis -s /usr/bin/false &&

# scripts/deploy.sh scrubs MAKEFLAGS before calling scripts/build.sh, so
# command-line variables do not reach redisearch's verify-deps check in the
# second (install) phase. Export them as environment variables instead, and
# skip rebuilding in the install phase since the first make already built all
# core binaries and modules.
export IGNORE_MISSING_DEPS=1
export LTO=0

make USE_SYSTEMD=yes BUILD_TLS=yes IGNORE_MISSING_DEPS=1 LTO=0 &&
prepare_install &&
make PREFIX=/usr SKIP_BUILD=1 install &&

install -Dm644 redis.conf /etc/redis.conf &&
ln -sf redis-server /usr/bin/redis-sentinel &&

if module_installed systemd; then
   install -Dm644 $SCRIPT_DIRECTORY/sysusers.d/redis.conf /usr/lib/sysusers.d/
fi &&

gather_docs COPYING
