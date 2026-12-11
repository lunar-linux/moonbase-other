OPTS+=" -DWITH_MAGICPP=ON -DCMAKE_VERBOSE_MAKEFILE=ON"

# So synfig_modules.cfg dpes not get installed in /usr/
sedit 's:DESTINATION etc:DESTINATION /etc/synfig:' synfig-core/src/modules/CMakeLists.txt &&

# gtkmm-3.0 is not available in moonbase-other; build the CLI tools only.
sedit 's:^add_subdirectory(synfig-studio):# add_subdirectory(synfig-studio):' CMakeLists.txt &&

default_cmake_build
