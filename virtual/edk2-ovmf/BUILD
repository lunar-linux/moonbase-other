# firmware is built with edk2's own toolchain flags; the host's
# optimization flags don't belong in it (USE_WRAPPERS=off for the same
# reason)
unset CFLAGS CXXFLAGS CPPFLAGS LDFLAGS &&
export PYTHON_COMMAND=python3 &&

# in a subshell: edksetup.sh changes the environment (WORKSPACE, PATH,
# ...), and a sourced script sees the caller's arguments, which it
# rejects, so it is sourced with none
(
  set -- &&
  make -C BaseTools ${MAKES:+-j$MAKES} &&
  . ./edksetup.sh &&

  OVMF_OPTS="-t GCC -b RELEASE -n ${MAKES:-$(nproc)} -D FD_SIZE_4MB -D TPM2_ENABLE" &&
  build $OVMF_OPTS -a X64 -p OvmfPkg/OvmfPkgX64.dsc &&
  build $OVMF_OPTS -a IA32 -a X64 -p OvmfPkg/OvmfPkgIa32X64.dsc \
        -D SECURE_BOOT_ENABLE -D SMM_REQUIRE
) &&

prepare_install &&
FW=/usr/share/edk2/x64 &&
install -d $FW /usr/share/qemu/firmware &&
install -m644 Build/OvmfX64/RELEASE_GCC/FV/OVMF_CODE.fd   $FW/OVMF_CODE.4m.fd &&
install -m644 Build/OvmfX64/RELEASE_GCC/FV/OVMF_VARS.fd   $FW/OVMF_VARS.4m.fd &&
install -m644 Build/OvmfX64/RELEASE_GCC/FV/OVMF.fd        $FW/OVMF.4m.fd &&
install -m644 Build/Ovmf3264/RELEASE_GCC/FV/OVMF_CODE.fd  $FW/OVMF_CODE.secboot.4m.fd &&

# firmware descriptors (docs/interop/firmware.json in qemu) so libvirt
# and friends find the images; written here and installed with install,
# as installwatch doesn't see the build shell's own redirections
cat > 60-edk2-ovmf-x64.json << EOF &&
{
    "description": "UEFI firmware for x86_64",
    "interface-types": [ "uefi" ],
    "mapping": {
        "device": "flash",
        "executable": { "filename": "$FW/OVMF_CODE.4m.fd", "format": "raw" },
        "nvram-template": { "filename": "$FW/OVMF_VARS.4m.fd", "format": "raw" }
    },
    "targets": [ { "architecture": "x86_64", "machines": [ "pc-i440fx-*", "pc-q35-*" ] } ],
    "features": [ "acpi-s3", "verbose-dynamic" ],
    "tags": []
}
EOF
cat > 50-edk2-ovmf-x64-secure.json << EOF &&
{
    "description": "UEFI firmware for x86_64, with Secure Boot and SMM",
    "interface-types": [ "uefi" ],
    "mapping": {
        "device": "flash",
        "executable": { "filename": "$FW/OVMF_CODE.secboot.4m.fd", "format": "raw" },
        "nvram-template": { "filename": "$FW/OVMF_VARS.4m.fd", "format": "raw" }
    },
    "targets": [ { "architecture": "x86_64", "machines": [ "pc-q35-*" ] } ],
    "features": [ "acpi-s3", "requires-smm", "secure-boot", "verbose-dynamic" ],
    "tags": []
}
EOF
install -m644 60-edk2-ovmf-x64.json 50-edk2-ovmf-x64-secure.json /usr/share/qemu/firmware/
