# Install pam_pwquality.so where Linux-PAM looks for modules. The default,
# $libdir/security, is /usr/lib/security, which PAM only searches on
# usr-merged systems. No static libraries: nothing links libpwquality
# statically, and a static PAM module is useless.
OPTS+=" --with-securedir=/lib/security
       --disable-static" &&

default_build
