# rebuild: retry with updated llvm 23.1.8 CI baseline
# Facilitate deterministic builds (taken from build/config/compiler/BUILD.gn)
export LDFLAGS="$(echo $LDFLAGS | sed 's;-z now;-Wl,-znow;g;s;-z relro;-Wl,-zrelro;g')" &&
export CFLAGS+=' -Wno-unknown-warning-option'
export CXXFLAGS+=' -Wno-unknown-warning-option -Wp,-D_GLIBCXX_ASSERTIONS'
export CPPFLAGS+=' -D__DATE__=  -D__TIME__=  -D__TIMESTAMP__='

ulimit -n 2048 &&
# This is the make step. According to its --help the default -j is
# derived from your number of CPUs.
ninja -v -C out/Release chrome chrome_sandbox chromedriver.unstripped &&

prepare_install &&

# installing
install -D out/Release/chrome ${CHROMIUM_HOME}/chrome &&
install -Dm4755 -o root -g root out/Release/chrome_sandbox ${CHROMIUM_HOME}/chrome-sandbox &&
cp out/Release/{chrome_{100,200}_percent,resources}.pak out/Release/*.bin ${CHROMIUM_HOME} &&
install -Dm755 out/Release/chromedriver.unstripped ${CHROMIUM_HOME}/chromedriver &&
for f in chrome_crashpad_handler libEGL.so libGLESv2.so libvk_swiftshader.so libvulkan.so.1 vk_swiftshader_icd.json icudtl.dat; do
  [ -f out/Release/$f ] && cp out/Release/$f ${CHROMIUM_HOME}/ || true
done &&
install -Dm644 -t ${CHROMIUM_HOME}/locales out/Release/locales/*.pak &&

#find ${CHROMIUM_HOME}/ -name '*.d' -type f -delete &&

install -Dm644 chrome/app/resources/manpage.1.in /usr/share/man/man1/chromium.1 &&
sedit "s/@@MENUNAME@@/Chromium/g;s/@@PACKAGE@@/chromium/g;s/@@USR_BIN_SYMLINK_NAME@@/chromium/g" /usr/share/man/man1/chromium.1 &&
install -m 0644 -D $SCRIPT_DIRECTORY/chromium.desktop /usr/share/applications/chromium.desktop &&

if [ -d /usr/share/icons/hicolor/ ]; then
  for size in 24 48 64 128 256; do
    install -m 0644 -D chrome/app/theme/chromium/product_logo_${size}.png /usr/share/icons/hicolor/${size}x${size}/apps/chromium.png
  done &&

  for size in 16 32; do
    install -Dm644 chrome/app/theme/default_100_percent/chromium/product_logo_${size}.png /usr/share/icons/hicolor/${size}x${size}/apps/chromium.png
  done
fi &&

install -m 755 $SCRIPT_DIRECTORY/chromium-launcher.sh ${CHROMIUM_HOME} &&
ln -sf ${CHROMIUM_HOME}/chromium-launcher.sh /usr/bin/chromium-browser &&
ln -sf ${CHROMIUM_HOME}/chromium-launcher.sh /usr/bin/chromium &&
ln -sf ${CHROMIUM_HOME}/chromedriver /usr/bin/chromedriver &&

install -Dm644 LICENSE /usr/share/licenses/chromium/LICENSE &&

# Don't forget to comment out this line below when readding icu4c system dependency (keeps breaking between releases)
#install -Dm644 out/Release/icudtl.dat /usr/lib/chromium/icudtl.dat &&

# symlink to lunar location for browser plugins, should be /usr/lib/lunar/plugins
ln -sf /usr/lib/lunar/plugins ${CHROMIUM_HOME}/plugins &&

if [ ! -f /etc/$MODULE/chromium.default ]; then
  mkdir -p /etc/$MODULE &&
  echo "# Default settings for chromium. This file is sourced by /bin/bash from" > /etc/$MODULE/chromium.default &&
  echo "# the chromium launcher." >> /etc/$MODULE/chromium.default &&
  echo "# Options to pass to chromium." >> /etc/$MODULE/chromium.default &&
  echo "#CHROMIUM_FLAGS=\"\"" >> /etc/$MODULE/chromium.default
fi

#install -Dm644 libwidevinecdm.so /usr/lib/chromium/libwidevinecdm.so
