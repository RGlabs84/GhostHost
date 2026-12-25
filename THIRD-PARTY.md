# Programs of others in GhostHost 0.1.21

They are free software and come unchanged, each under its own licence. GhostHost's own licence does not reach them.

## Their source code

You have a right to the source of the parts under the GPL and LGPL (the Linux kernel, bash, busybox, glibc, ksmbd-tools and others). It is here, in exactly
the versions listed below:

- **Linux kernel:** Arch Linux package `linux` 7.3.10.arch1-1: <https://gitlab.archlinux.org/archlinux/packaging/packages/linux>, and <https://www.kernel.org>
- **Debian packages:** <https://snapshot.debian.org>
- **Alpine packages:** <https://gitlab.alpinelinux.org/alpine/aports>, and <https://distfiles.alpinelinux.org>

**Our offer:** for three years after a release, anyone can have the complete source of these parts from us, for no more than the cost of sending it. Open an
[issue](https://github.com/RGlabs84/GhostHost/issues) and name the version.

## The Linux kernel and its firmware

The kernel is under the GPL v2. The firmware files for network and graphics cards come from [linux-firmware](https://gitlab.com/kernel-firmware/linux-firmware).
Their licences are in its `WHENCE` file. The processor updates come from Intel and AMD, by way of the same collection.

## The Rust libraries

448 libraries, all under licences such as MIT, Apache 2.0 and BSD. Their texts are in `THIRD-PARTY-LICENSES.txt`, beside the downloads.

## Layer ghost-glibc: Debian trixie-20261218-slim, 77 packages

`base-files=13.8+deb13u8`, `bash=5.2.37-2+b10`, `coreutils=9.7-3`, `debianutils=5.23.2`, `findutils=4.10.0-3`, `gcc-14-base=14.2.0-19`, `grep=3.11-4`, `init-system-helpers=1.69~deb13u1`, `ksmbd-tools=3.5.3-1`, `libacl1=2.3.2-2+b1`, `libasyncns0=0.8-6+b5`, `libatomic1=14.2.0-19`, `libattr1=1:2.5.2-3`, `libblkid1=2.41.5-0+deb13u1`, `libbsd0=0.12.2-2`, `libc6=2.41-12+deb13u6`, `libcap2=1:2.75-10+deb13u1+b3`, `libdbus-1-3=1.16.6-0+deb13u1`, `libdrm-amdgpu1=2.4.124-2`, `libdrm-common=2.4.124-2`, `libdrm2=2.4.124-2`, `libedit2=3.1-20250104-1`, `libelf1t64=0.192-4`, `libexpat1=2.9.0-1~deb13u1`, `libffi8=3.4.8-2`, `libflac14=1.5.0+ds-2`, `libgcc-s1=14.2.0-19`, `libglib2.0-0t64=2.84.4-3~deb13u5`, `libgmp10=2:6.3.0+dfsg-3`, `libgomp1=14.2.0-19`, `libllvm19=1:19.1.7-3+b1`, `liblzma5=5.8.1-1+deb13u2`, `libmd0=1.1.0-2+b1`, `libmount1=2.41.5-0+deb13u1`, `libmp3lame0=3.100-6+b3`, `libmpg123-0t64=1.32.10-1+deb13u1`, `libncursesw6=6.5+20250216-2`, `libnl-3-200=3.7.0-2`, `libnl-genl-3-200=3.7.0-2`, `libogg0=1.3.5-3+b2`, `libopus0=1.5.2-2`, `libpcre2-8-0=10.46-1~deb13u3`, `libproc2-0=2:4.0.4-9`, `libpulse-mainloop-glib0=17.0+dfsg1-2+b1`, `libpulse0=17.0+dfsg1-2+b1`, `libselinux1=3.8.1-1`, `libsndfile1=1.2.2-2+deb13u1`, `libssl3t64=3.5.10-1~deb13u1`, `libstdc++6=14.2.0-19`, `libsystemd0=257.13-1~deb13u1`, `libtinfo6=6.5+20250216-2`, `libvorbis0a=1.3.7-3`, `libvorbisenc2=1.3.7-3`, `libvulkan1=1.4.309.0-1`, `libwayland-client0=1.23.1-3`, `libx11-6=2:1.8.12-1`, `libx11-data=2:1.8.12-1`, `libx11-xcb1=2:1.8.12-1`, `libxau6=1:1.0.11-1`, `libxcb-dri3-0=1.17.0-2+b1`, `libxcb-present0=1.17.0-2+b1`, `libxcb-randr0=1.17.0-2+b1`, `libxcb-shm0=1.17.0-2+b1`, `libxcb-sync1=1.17.0-2+b1`, `libxcb-xfixes0=1.17.0-2+b1`, `libxcb1=1.17.0-2+b1`, `libxdmcp6=1:1.1.5-1`, `libxml2=2.12.7+dfsg+really2.9.14-2.1+deb13u3`, `libxshmfence1=1.3.3-1`, `libz3-4=4.13.3-1`, `libzstd1=1.5.7+dfsg-1+deb13u1`, `mawk=1.3.4.20250131-1`, `mesa-vulkan-drivers=25.0.7-2+deb13u1`, `openssl-provider-legacy=3.5.10-1~deb13u1`, `procps=2:4.0.4-9`, `sed=4.9-2+deb13u1`, `zlib1g=1:1.3.dfsg+really1.3.1-1+deb13u1`

## Layer ghost-runtime: Alpine 3.22, 43 packages

`ada-libs-2.9.2-r4`, `brotli-libs-1.1.1-r0`, `busybox-1.37.0-r24`, `busybox-binsh-1.37.0-r24`, `c-ares-1.34.9-r0`, `ca-certificates-20261020-r0`, `gdbm-1.24-r0`, `icu-data-en-76.1-r1`, `icu-libs-76.1-r1`, `libbz2-1.0.8-r6`, `libcrypto3-3.5.10-r0`, `libexpat-2.11.0-r0`, `libffi-3.8.3-r0`, `libgcc-14.2.0-r6`, `libncursesw-6.5_p20250503-r0`, `libpanelw-6.5_p20250503-r0`, `libssl3-3.5.10-r0`, `libstdc++-14.2.0-r6`, `mpdecimal-4.0.1-r0`, `musl-1.2.5-r13`, `ncurses-terminfo-base-6.5_p20250503-r0`, `nghttp2-libs-1.69.0-r0`, `nodejs-22.24.0-r0`, `py3-packaging-25.0-r0`, `py3-packaging-pyc-25.0-r0`, `py3-parsing-3.2.5-r0`, `py3-parsing-pyc-3.2.5-r0`, `py3-pip-25.1.1-r0`, `py3-pip-pyc-25.1.1-r0`, `py3-setuptools-80.9.0-r0`, `py3-setuptools-pyc-80.9.0-r0`, `pyc-3.12.16-r0`, `python3-3.12.16-r0`, `python3-pyc-3.12.16-r0`, `python3-pycache-pyc0-3.12.16-r0`, `readline-8.2.13-r1`, `simdjson-3.12.0-r0`, `simdutf-7.2.1-r0`, `sqlite-libs-3.49.2-r2`, `ssl_client-1.37.0-r24`, `xz-libs-5.8.5-r0`, `zlib-1.4-r0`, `zstd-libs-1.6.0-r1`

## Layer ghost-tools: Alpine 3.22, 14 packages

`btrfs-progs-6.14-r0`, `dosfstools-4.2-r2`, `eudev-libs-3.2.14-r5`, `libblkid-2.41.6-r1`, `libeconf-0.6.3-r0`, `libgcc-14.2.0-r6`, `libstdc++-14.2.0-r6`, `libuuid-2.41.6-r1`, `lzo-2.10-r5`, `musl-1.2.5-r13`, `popt-1.19-r4`, `sgdisk-1.0.10-r1`, `zlib-1.4-r0`, `zstd-libs-1.6.0-r1`

## Layer ghost-compute: Alpine 3.22, 30 packages

`eudev-libs-3.2.14-r5`, `hwdata-pci-0.395-r0`, `libbsd-0.12.2-r0`, `libdrm-2.4.124-r0`, `libelf-0.193-r0`, `libexpat-2.11.0-r0`, `libffi-3.8.3-r0`, `libgcc-14.2.0-r6`, `libmd-1.1.0-r0`, `libpciaccess-0.18.1-r0`, `libstdc++-14.2.0-r6`, `libx11-1.8.11-r0`, `libxau-1.0.12-r0`, `libxcb-1.17.0-r0`, `libxdmcp-1.1.5-r1`, `libxml2-2.13.9-r2`, `libxshmfence-1.3.3-r0`, `llvm20-libs-20.1.8-r0`, `mesa-25.1.9-r0`, `mesa-vulkan-ati-25.1.9-r0`, `mesa-vulkan-intel-25.1.9-r0`, `mesa-vulkan-nouveau-25.1.9-r0`, `musl-1.2.5-r13`, `spirv-tools-1.4.313.0-r0`, `vulkan-loader-1.4.313.0-r0`, `wayland-libs-client-1.23.1-r3`, `wayland-libs-server-1.23.1-r3`, `xz-libs-5.8.5-r0`, `zlib-1.4-r0`, `zstd-libs-1.6.0-r1`
