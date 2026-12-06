# Maintainer: ChromiumOS Arch Decoupling Project

pkgname=chromium-build-gn
pkgver=160.0.8177.0
pkgrel=13
pkgdesc='Reusable Chromium GN build configurations and toolchains for out-of-tree subprojects'
arch=('any')
url='https://chromium.googlesource.com/chromium/src/build'
license=('BSD-3-Clause')
depends=('gn' 'ninja' 'python')
makedepends=('git')

_local_build_dir=""
_local_overrides_dir=""

_resolve_local_src() {
  _local_build_dir=""
  _local_overrides_dir=""
  if [[ -n "${CROS_LOCAL_SRC:-}" ]]; then
    if [[ -d "${CROS_LOCAL_SRC}/build" && -d "${CROS_LOCAL_SRC}/build_overrides" ]]; then
      _local_build_dir="${CROS_LOCAL_SRC}/build"
      _local_overrides_dir="${CROS_LOCAL_SRC}/build_overrides"
    elif [[ -d "${CROS_LOCAL_SRC}/chromium/src/build" && -d "${CROS_LOCAL_SRC}/chromium/src/build_overrides" ]]; then
      _local_build_dir="${CROS_LOCAL_SRC}/chromium/src/build"
      _local_overrides_dir="${CROS_LOCAL_SRC}/chromium/src/build_overrides"
    fi
  fi
}

_resolve_local_src
if [[ -n "${_local_build_dir}" ]]; then
  source=()
  sha256sums=()
else
  source=(
    "build::git+https://chromium.googlesource.com/chromium/src/build.git#branch=main"
    "build_overrides::git+https://chromium.googlesource.com/chromium/src/build_overrides.git#branch=main"
  )
  sha256sums=('SKIP' 'SKIP')
fi

prepare() {
  local src_build="${srcdir}/build"
  local src_overrides="${srcdir}/build_overrides"

  _resolve_local_src
  if [[ -n "${_local_build_dir}" ]]; then
    src_build="${_local_build_dir}"
    src_overrides="${_local_overrides_dir}"
  fi

  rm -rf "${srcdir}/staged"
  mkdir -p "${srcdir}/staged/build" "${srcdir}/staged/build_overrides"

  tar -C "${src_build}" \
    --exclude='./.git' \
    --exclude='__pycache__' \
    --exclude='*.pyc' \
    --exclude='*.pyo' \
    --exclude='./linux/debian_*' \
    --exclude='./linux/sysroot_scripts' \
    --exclude='./rust/tests' \
    --exclude='./config/android/test' \
    --exclude='./android' \
    --exclude='./apple' \
    --exclude='./autoroll' \
    --exclude='./bench' \
    --exclude='./cipd' \
    --exclude='./docs' \
    --exclude='./fuchsia' \
    --exclude='./gn_ast' \
    --exclude='./internal' \
    --exclude='./ios' \
    --exclude='./mac' \
    --exclude='./mcp_servers' \
    --exclude='./private_code_test' \
    --exclude='./skia_gold_common' \
    --exclude='./win' \
    --exclude='./3pp_common' \
    --exclude='./ciopfs.sha1' \
    --exclude='./install-build-deps*' \
    --exclude='./install-chroot.sh' \
    --exclude='./install_build_deps_test.py' \
    -cf - . | tar -C "${srcdir}/staged/build" -xf -

  tar -C "${src_overrides}" \
    --exclude='./.git' \
    --exclude='__pycache__' \
    --exclude='*.pyc' \
    --exclude='*.pyo' \
    -cf - . | tar -C "${srcdir}/staged/build_overrides" -xf -

  cat > "${srcdir}/staged/build/config/gclient_args.gni" <<'EOF'
# Generated for standalone //build usage
android_ndk_version = ""
build_with_chromium = false
checkout_android = false
checkout_android_prebuilts_build_tools = false
checkout_clang_coverage_tools = false
checkout_copybara = false
checkout_fuchsia = false
checkout_glic_e2e_tests = false
checkout_ios_webkit = false
checkout_mutter = false
checkout_openxr = false
checkout_snap_runtime = false
checkout_src_internal = false
checkout_src_internal_infra = false
checkout_clusterfuzz_data = false
cros_boards = ""
cros_boards_with_qemu_images = ""
generate_location_tags = false
EOF

  local rev="0000000000000000000000000000000000000000"
  local ts="${SOURCE_DATE_EPOCH:-1763769600}"
  if git -C "${src_build}" rev-parse HEAD >/dev/null 2>&1; then
    rev="$(git -C "${src_build}" rev-parse HEAD)"
    ts="$(git -C "${src_build}" log -1 --format=%ct)"
  fi
  local year
  year="$(date -u -d "@${ts}" +%Y)"

  cat > "${srcdir}/staged/build/util/LASTCHANGE" <<EOF
LASTCHANGE=${rev}-${rev}
LASTCHANGE_YEAR=${year}
EOF
  printf '%s' "${ts}" > "${srcdir}/staged/build/util/LASTCHANGE.committime"
}

build() {
  chmod -R u+rwX,go+rX,go-w "${srcdir}/staged"

  cat > "${srcdir}/chromium-gn-env" <<'EOF'
#!/bin/sh
echo "CHROMIUM_BUILD_GN_DIR=/usr/share/chromium-build-gn"
EOF
  chmod 755 "${srcdir}/chromium-gn-env"
}

check() {
  test -f "${srcdir}/staged/build/config/BUILDCONFIG.gn"
  test -f "${srcdir}/staged/build/config/rust.gni"
  test -f "${srcdir}/staged/build/config/gclient_args.gni"
  test -f "${srcdir}/staged/build/util/LASTCHANGE"
  test -f "${srcdir}/staged/build/util/LASTCHANGE.committime"
  test -f "${srcdir}/staged/build/dotfile_settings.gni"
  test -f "${srcdir}/staged/build/toolchain/linux/BUILD.gn"
  test -f "${srcdir}/staged/build/toolchain/cros/BUILD.gn"
  test -f "${srcdir}/staged/build_overrides/build.gni"

  test "$("${srcdir}/chromium-gn-env")" = "CHROMIUM_BUILD_GN_DIR=/usr/share/chromium-build-gn"

  PYTHONDONTWRITEBYTECODE=1 python3 "${srcdir}/staged/build/compute_build_timestamp.py" default >/dev/null
  PYTHONDONTWRITEBYTECODE=1 python3 "${srcdir}/staged/build/compute_build_timestamp.py" official >/dev/null
}

package() {
  install -d -m755 "${pkgdir}/usr/share/chromium-build-gn/build"
  install -d -m755 "${pkgdir}/usr/share/chromium-build-gn/build_overrides"
  cp -a --no-preserve=ownership "${srcdir}/staged/build/." "${pkgdir}/usr/share/chromium-build-gn/build/"
  cp -a --no-preserve=ownership "${srcdir}/staged/build_overrides/." "${pkgdir}/usr/share/chromium-build-gn/build_overrides/"
  install -Dm755 "${srcdir}/chromium-gn-env" "${pkgdir}/usr/bin/chromium-gn-env"

  # Decoupled Ash build: per-component prebuilt stubs + the helper that applies
  # them to a Chromium source tree and emits the matching GN args.
  install -d -m755 "${pkgdir}/usr/share/chromium-build-gn/ash/stubs"
  cp -a --no-preserve=ownership "${startdir}/ash/chromium-ash-apply-prebuilt" \
    "${pkgdir}/usr/share/chromium-build-gn/ash/"
  cp -a --no-preserve=ownership "${startdir}/ash/stubs/." \
    "${pkgdir}/usr/share/chromium-build-gn/ash/stubs/"
  install -Dm755 "${startdir}/ash/chromium-ash-apply-prebuilt" \
    "${pkgdir}/usr/bin/chromium-ash-apply-prebuilt"
  install -d -m755 "${pkgdir}/usr/share/chromium-build-gn/ash/fixes"
  cp -a --no-preserve=ownership "${startdir}/ash/fixes/." \
    "${pkgdir}/usr/share/chromium-build-gn/ash/fixes/"
  install -Dm755 "${startdir}/ash/chromium-ash-apply-fixes" \
    "${pkgdir}/usr/bin/chromium-ash-apply-fixes"
}

