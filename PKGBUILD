# Maintainer: Shadichy <shadichy@blisslabs.org>
# chromium-ash-de: Chromium for ChromeOS with the Ash desktop stack - Arch
# Linux package. Consumes all canonical Tier 0-3 chromium-ash-* prebuilt
# packages and compiles only the final executables (chrome,
# chrome_crashpad_handler, chrome_sandbox, mojo_proxy) and data assets.
# Set CROS_LOCAL_SRC to a local ChromiumOS checkout to build from it instead
# of the upstream lite tarball.

pkgname=('chromium-ash-de')
pkgver=160.0.8177.0
pkgrel=20
pkgdesc='Chromium for ChromeOS with the Ash desktop environment'
url='https://chromium.googlesource.com/chromium/src.git'
arch=('x86_64')
license=('BSD-3-Clause')
provides=('chromium-ash' 'chromium-ash-shell')
options=('!strip' '!debug')

depends=(
  'alsa-lib'
  'aom'
  'brotli'
  'dav1d'
  'dbus'
  'expat'
  'flac'
  'fontconfig'
  'glibc'
  'libdrm'
  'libffi'
  'libgcc'
  'libglvnd'
  'libjpeg-turbo'
  'libusb'
  'libwebp'
  'libx11'
  'libxau'
  'libxcb'
  'libxcomposite'
  'libxdamage'
  'libxdmcp'
  'libxext'
  'libxfixes'
  'libxkbcommon'
  'libxml2'
  'libxrandr'
  'libxrender'
  'libxslt'
  'libxtst'
  'mesa'
  'nspr'
  'nss'
  'opus'
  'seatd'
  'systemd-libs'
  'wayland'
  'cros-chromium-core-libs'
  'cros-chromium-gpu-libs'
  'cros-chromium-media-libs'
  'cros-chromium-pdfium'
  'chromium-ash-base'
  'chromium-ash-skia'
  'chromium-ash-v8'
  'chromium-ash-net'
  'chromium-ash-ozone'
  'chromium-ash-gpu-viz'
  'chromium-ash-aura'
  'chromium-ash-blink'
  'chromium-ash-content'
  'chromium-ash-components'
  'chromium-ash-lib'
  'chromium-ash-exo'
  'chromium-ash-app-settings'
  'chromium-ash-app-files'
  'chromium-ash-app-camera'
  'chromium-ash-app-media'
  'chromium-ash-app-diagnostics'
)

makedepends=(
  'alsa-lib'
  'aom'
  'at-spi2-core'
  'bison'
  'bluez-libs'
  'brotli'
  'cairo'
  'chromium-build-gn'
  'clang>=24'
  'clang-libs'
  'compiler-rt>=24'
  'crubit'
  'dav1d'
  'dbus'
  'flac'
  'flex'
  'git'
  'gn'
  'go'
  'gperf'
  'gtk3'
  'jsoncpp'
  'krb5'
  'libcups'
  'libdrm'
  'libevdev'
  'libffi'
  'libinput'
  'libjpeg-turbo'
  'libpulse'
  'libsecret'
  'libusb'
  'libva'
  'libwebp'
  'libxkbcommon'
  'libxml2'
  'libxslt'
  'libxtst'
  'libxss'
  'lld>=24'
  'llvm>=24'
  'mesa'
  'minizip'
  'ninja'
  'nodejs'
  'nspr'
  'nss'
  'opus'
  'pango'
  'pciutils'
  'pipewire'
  'pkgconf'
  'python'
  'python-jinja'
  're2'
  'rustup'
  'rust-bindgen'
  'seatd'
  'snappy'
  'speech-dispatcher'
  'vulkan-headers'
  'wayland'
  'wayland-protocols'
  'cros-dbus-client-headers'
  'cros-protofiles'
)

_local_src_dir=""

_resolve_local_src() {
  _local_src_dir=""
  if [[ -n "${CROS_LOCAL_SRC:-}" ]]; then
    if [[ -d "${CROS_LOCAL_SRC}/chromium/src/ash" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/chromium/src"
    elif [[ -d "${CROS_LOCAL_SRC}/src/ash" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}/src"
    elif [[ -d "${CROS_LOCAL_SRC}/ash" && -f "${CROS_LOCAL_SRC}/BUILD.gn" ]]; then
      _local_src_dir="${CROS_LOCAL_SRC}"
    fi
  fi
}

_resolve_local_src
if [[ -n "${_local_src_dir}" ]]; then
  source=()
  sha256sums=()
else
  source=("https://commondatastorage.googleapis.com/chromium-browser-official/chromium-${pkgver}-lite.tar.xz")
  sha256sums=('SKIP')
fi

source+=('LICENSE')
sha256sums+=('abc028edc33b694f90cc4a6cbf8abd75112a255a744505df63cab3c57e4f201c')

_materialize_overlay_dir() {
  local work_root="$1"
  local src_root="$2"
  local rel="$3"
  local dst="$work_root"
  local orig="$src_root"
  if [[ -n "$rel" ]]; then
    dst="$work_root/$rel"
    orig="$src_root/$rel"
  fi
  if [[ -L "$dst" ]]; then
    rm "$dst"
  fi
  mkdir -p "$dst"
  local entry name
  shopt -s dotglob nullglob
  for entry in "$orig"/*; do
    name="$(basename "$entry")"
    [[ "$name" == ".git" || "$name" == "out" ]] && continue
    [[ -e "$dst/$name" || -L "$dst/$name" ]] && continue
    ln -s "$entry" "$dst/$name"
  done
  shopt -u dotglob nullglob
}

_prepare_local_overlay() {
  local src_root="$1"
  local work_root="$2"
  rm -rf "$work_root"
  mkdir -p "$work_root"
  _materialize_overlay_dir "$work_root" "$src_root" ""

  local _gn_share="${CHROMIUM_BUILD_GN_DIR:-/usr/share/chromium-build-gn}"
  local -a touched=()
  mapfile -t touched < <(
    grep -hE "^(---|\+\+\+) [ab]/" \
      "$_gn_share"/ash/fixes/*.patch \
      "$_gn_share"/ash/stubs/*.patch \
      | sed -E "s#^(---|\+\+\+) [ab]/##" \
      | cut -f1 \
      | sort -u
  )

  local rel dir cur p
  for rel in "${touched[@]}"; do
    dir="$(dirname "$rel")"
    cur=""
    if [[ "$dir" != "." ]]; then
      IFS=/ read -ra parts <<< "$dir"
      for p in "${parts[@]}"; do
        if [[ -z "$cur" ]]; then cur="$p"; else cur="$cur/$p"; fi
        if [[ -d "$src_root/$cur" ]]; then
          _materialize_overlay_dir "$work_root" "$src_root" "$cur"
        else
          mkdir -p "$work_root/$cur"
        fi
      done
    fi
    if [[ -L "$work_root/$rel" ]]; then
      rm "$work_root/$rel"
      cp -a --reflink=auto "$src_root/$rel" "$work_root/$rel"
    fi
  done

  # Materialize script/path-sensitive WebUI, Dawn, and metrics directories.
  local sub entry name
  _materialize_overlay_dir "$work_root" "$src_root" "tools"
  for sub in typescript polymer grit metrics; do
    if [[ -L "$work_root/tools/$sub" ]]; then
      rm "$work_root/tools/$sub"
      cp -a --reflink=auto "$src_root/tools/$sub" "$work_root/tools/$sub"
    fi
  done

  _materialize_overlay_dir "$work_root" "$src_root" "third_party"
  for sub in typescript material_web_components node polymer lit cros-components d3 lottie; do
    if [[ -L "$work_root/third_party/$sub" ]]; then
      rm "$work_root/third_party/$sub"
      cp -a --reflink=auto "$src_root/third_party/$sub" "$work_root/third_party/$sub"
    fi
  done
  if [[ -L "$work_root/third_party/dawn" ]]; then
    rm "$work_root/third_party/dawn"
    mkdir -p "$work_root/third_party/dawn"
    shopt -s dotglob nullglob
    for entry in "$src_root/third_party/dawn"/*; do
      name="$(basename "$entry")"
      [[ "$name" == ".git" ]] && continue
      if [[ "$name" == "test" || "$name" == "third_party" ]]; then
        ln -s "$entry" "$work_root/third_party/dawn/$name"
      else
        cp -a --reflink=auto "$entry" "$work_root/third_party/dawn/$name"
      fi
    done
    shopt -u dotglob nullglob
  fi
  if [[ -L "$work_root/third_party/devtools-frontend" ]]; then
    rm "$work_root/third_party/devtools-frontend"
    mkdir -p "$work_root/third_party/devtools-frontend/src"
    shopt -s dotglob nullglob
    for entry in "$src_root/third_party/devtools-frontend"/*; do
      name="$(basename "$entry")"
      [[ "$name" == ".git" || "$name" == "src" ]] && continue
      cp -a --reflink=auto "$entry" "$work_root/third_party/devtools-frontend/$name"
    done
    for entry in "$src_root/third_party/devtools-frontend/src"/*; do
      name="$(basename "$entry")"
      [[ "$name" == ".git" ]] && continue
      if [[ "$name" == "test" ]]; then
        ln -s "$entry" "$work_root/third_party/devtools-frontend/src/$name"
      else
        cp -a --reflink=auto "$entry" "$work_root/third_party/devtools-frontend/src/$name"
      fi
    done
    shopt -u dotglob nullglob
  fi
  for rel in third_party/brotli third_party/dav1d third_party/flac third_party/libaom third_party/libdrm third_party/libusb third_party/libwebp third_party/libxml third_party/libxslt third_party/opus; do
    if [[ -L "$work_root/$rel" ]]; then
      _materialize_overlay_dir "$work_root" "$src_root" "$rel"
    fi
    if [[ -L "$work_root/$rel/BUILD.gn" ]]; then
      cp --remove-destination "$src_root/$rel/BUILD.gn" "$work_root/$rel/BUILD.gn"
    fi
  done
  if [[ -L "$work_root/third_party/libjpeg.gni" ]]; then
    cp --remove-destination "$src_root/third_party/libjpeg.gni" "$work_root/third_party/libjpeg.gni"
  fi
  for sub in ui/webui ui/file_manager ash/webui chrome/browser/resources components/webui; do
    if [[ -L "$work_root/$sub" ]]; then
      rm "$work_root/$sub"
      cp -a --reflink=auto "$src_root/$sub" "$work_root/$sub"
    fi
  done
}

_rust_sysroot=""
_setup_rust() {
  if [[ -x "${srcdir}/src/third_party/rust-toolchain/bin/rustc" ]]; then
    _rust_sysroot=""
    return
  fi
  export HOME="${HOME:-${srcdir}}"
  [[ -w "${HOME}" ]] || export HOME="${srcdir}"
  export RUSTUP_HOME="${RUSTUP_HOME:-${srcdir}/rustup}"
  export CARGO_HOME="${CARGO_HOME:-${srcdir}/cargo}"
  local tc="nightly-2026-11-20" drv_so="" drv_info=""
  drv_so="$(ldd /opt/crubit/bin/cc_bindings_from_rs 2>/dev/null | awk '/librustc_driver/{print $3; exit}')"
  drv_info="$(grep -aoE '1\.[0-9]+\.[0-9]+-nightly \([0-9a-f]+ [0-9-]+\)' /opt/crubit/lib/librustc_driver-*.so ${drv_so:+"$drv_so"} 2>/dev/null | head -n1 || true)"
  if [[ "$drv_info" =~ ([0-9]{4}-[0-9]{2}-[0-9]{2}) ]]; then
    tc="nightly-$(date -d "${BASH_REMATCH[1]} + 1 day" +%F)"
  fi
  _rust_sysroot="${RUSTUP_HOME}/toolchains/${tc}-x86_64-unknown-linux-gnu"
  if [[ ! -x "${_rust_sysroot}/bin/rustc" || ! -x "${_rust_sysroot}/bin/rustfmt" ]]; then
    rustup toolchain install "${tc}" --profile minimal --no-self-update -c rust-src -c rustfmt >&2
  fi
  export RUSTUP_TOOLCHAIN="${tc}"
  export PATH="${_rust_sysroot}/bin:${PATH}"
}

_gn_args() {
  local clang_base py_platlib
  clang_base="$(dirname "$(dirname "$(readlink -f "$(command -v clang)")")")"
  py_platlib="$(python3 -c 'import sysconfig; print(sysconfig.get_path("platlib"))')"
  local rust_args=""
  if [[ -n "${_rust_sysroot}" ]]; then
    local rver rlib_dir removed_rlibs="" added_rlibs="" rlib
    rver="$(rustc -V)"
    rlib_dir="$(rustc --print target-libdir 2>/dev/null || true)"
    if [[ -n "$rlib_dir" && -d "$rlib_dir" ]]; then
      for rlib in memchr object profiler_builtins; do
        compgen -G "${rlib_dir}/lib${rlib}-*.rlib" >/dev/null || removed_rlibs+="${removed_rlibs:+,}\"${rlib}\""
      done
      for rlib in addr2line adler2 gimli miniz_oxide; do
        compgen -G "${rlib_dir}/lib${rlib}-*.rlib" >/dev/null && added_rlibs+="${added_rlibs:+,}\"${rlib}\""
      done
    fi
    rust_args="
rust_sysroot_absolute=\"${_rust_sysroot}\"
rust_bindgen_root=\"/usr\"
rust_crubit_root=\"/opt/crubit\"
rustc_version=\"${rver}\"
added_rust_stdlib_libs=[${added_rlibs}]
removed_rust_stdlib_libs=[${removed_rlibs}]"
  fi
  cat <<EOF
clang_base_path="${clang_base}"
clang_use_chrome_plugins=false
target_os="chromeos"
is_component_build=true
is_debug=false
dcheck_always_on=false
symbol_level=0
blink_symbol_level=0
use_sysroot=false
use_thin_lto=false
concurrent_links=1
treat_warnings_as_errors=false
chrome_pgo_phase=0
use_clang_modules=false
use_system_libffi=true
use_system_libjpeg=true
v8_metagen_libclang_so="/usr/lib/libclang.so"
v8_metagen_libclang_bindings_dir="${py_platlib}"
use_libseat=true${rust_args}
EOF
}

prepare() {
  _resolve_local_src
  # CROS_KEEP_SRC=1 reuses an existing staged tree (dirty/incremental builds).
  if [[ "${CROS_KEEP_SRC:-0}" == 1 && -d "${srcdir}/src" ]]; then
    :
  elif [[ -n "${_local_src_dir}" ]]; then
    _prepare_local_overlay "${_local_src_dir}" "${srcdir}/src"
  elif [[ -d "${srcdir}/chromium-${pkgver}" ]]; then
    rm -rf "${srcdir}/src"
    ln -s "${srcdir}/chromium-${pkgver}" "${srcdir}/src"
  fi
  if [[ ! -x "${srcdir}/src/third_party/node/linux/node-linux-x64/bin/node" ]]; then
    mkdir -p "${srcdir}/src/third_party/node/linux/node-linux-x64/bin"
    ln -sf /usr/bin/node "${srcdir}/src/third_party/node/linux/node-linux-x64/bin/node"
  fi
  if [[ ! -x "${srcdir}/src/third_party/cpython3/host/bin/python3" ]]; then
    mkdir -p "${srcdir}/src/third_party/cpython3/host/bin"
    ln -sf /usr/bin/python3 "${srcdir}/src/third_party/cpython3/host/bin/python3"
  fi
  if [[ ! -x "${srcdir}/src/third_party/dawn/tools/golang/linux-amd64/bin/go" ]]; then
    mkdir -p "${srcdir}/src/third_party/dawn/tools/golang/linux-amd64/bin"
    ln -sf /usr/bin/go "${srcdir}/src/third_party/dawn/tools/golang/linux-amd64/bin/go"
  fi
  if [[ ! -e "${srcdir}/src/third_party/brotli/BUILD.gn.orig" ]]; then
    python3 "${srcdir}/src/build/linux/unbundle/replace_gn_files.py" --system-libraries brotli dav1d flac libaom libdrm libjpeg libusb libwebp libxml libxslt opus
  fi

  chromium-ash-apply-fixes --src "${srcdir}/src"
}

build() {
  # Build images can ship protobuf.pc and protobuf-lite.pc with a Conflicts
  # rule for identical versions; the conflict is spurious for our builds.
  export PKG_CONFIG_IGNORE_CONFLICTS=1
  export RUSTC_BOOTSTRAP=1
  # The overlay stages sources as symlinks; esbuild resolves importer paths to
  # the real checkout, so tell the devtools esbuild fallback where it lives.
  export CROS_REAL_SRC="${_local_src_dir}"
  export NODE_OPTIONS="--preserve-symlinks-main --preserve-symlinks"
  export PATH="/usr/local/bin:/opt/chromium-clang/bin:${PATH}"
  export LD_LIBRARY_PATH="/usr/lib/chromium-ash-de${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
  _setup_rust
  cd "${srcdir}/src"
  local stub_args
  stub_args="$(chromium-ash-apply-prebuilt --src "${srcdir}/src" \
    --exclude //chrome:chrome_initial \
    --exclude //chromeos/ash/components/mojo_proxy/service:mojo_proxy \
    --exclude //components/crash/core/app:chrome_crashpad_handler \
    --exclude //sandbox/linux:chrome_sandbox \
    base skia all)"
  # Host tools (e.g. make_top_domain_list_variables) link the prebuilt
  # Chromium DSOs. Those DSOs leave Rust std symbols to the chrome binary at
  # runtime, so build-time tools get harmless stub definitions instead.
  local _stub_dir="${srcdir}/rust-stub" _stub_sym _stub_i=0
  if compgen -G "/usr/lib/chromium-ash-de/*.so" > /dev/null; then
    mkdir -p "${_stub_dir}"
    nm -D --undefined-only /usr/lib/chromium-ash-de/*.so 2>/dev/null |
      awk '$2 ~ /^_R/ {print $2}' | sort -u > "${_stub_dir}/syms.txt" || true
    if [[ -s "${_stub_dir}/syms.txt" ]]; then
      {
        echo 'extern "C" {'
        while read -r _stub_sym; do
          echo "void s${_stub_i}() asm(\"${_stub_sym}\"); void s${_stub_i}() {}"
          _stub_i=$((_stub_i + 1))
        done < "${_stub_dir}/syms.txt"
        echo '}'
      } > "${_stub_dir}/stub.cc"
      clang++ -shared -fPIC -O1 -o "${_stub_dir}/libash_rust_stub.so" "${_stub_dir}/stub.cc"
      export LD_PRELOAD="${_stub_dir}/libash_rust_stub.so${LD_PRELOAD:+:${LD_PRELOAD}}"
    fi
  fi
  # Write args.gn directly (and log it) instead of relying on --args: the CI
  # build hit the "Missing sysroot" assert as if none of these args were
  # applied, and this makes the effective args visible in the build log.
  local _gn_arg_str
  _gn_arg_str="$(_gn_args) ${stub_args}"
  mkdir -p "${srcdir}/out/Default"
  printf '%s\n' "${_gn_arg_str}" > "${srcdir}/out/Default/args.gn"
  echo "==> gn args: ${_gn_arg_str}" >&2
  gn gen "${srcdir}/out/Default"
  # Codegen targets whose generated headers are consumed by chrome's sources, but
  # which the prebuilt stubbing removes from chrome's target graph: build them
  # in a separate pass so the generated headers exist before compiling.
  local -a _gn_codegen_targets=(
    'components/web_package/mojom:mojom'
    'gen/services/network/trust_tokens/proto/public.pb.h'
    'chromeos/ash/components/phonehub/proto:proto'
    'chromeos/ash/services/cros_healthd/public/mojom:event_reporter'
    'device/vr/public/mojom:vr_service'
  )
  ninja -j"$(nproc)" -C "${srcdir}/out/Default" "${_gn_codegen_targets[@]}"
  ninja -j"$(nproc)" -C "${srcdir}/out/Default" chrome chrome_crashpad_handler chrome_sandbox mojo_proxy
}

package() {
  cd "${srcdir}/out/Default"

  install -d \
    "${pkgdir}/usr/bin" \
    "${pkgdir}/usr/lib/chromium-ash-de" \
    "${pkgdir}/usr/lib/chromium-ash-de/locales"

  install -Dm755 chrome "${pkgdir}/usr/lib/chromium-ash-de/chrome"
  install -Dm755 chrome_crashpad_handler "${pkgdir}/usr/lib/chromium-ash-de/chrome_crashpad_handler"
  install -Dm755 chrome_sandbox "${pkgdir}/usr/lib/chromium-ash-de/chrome_sandbox"
  install -Dm755 mojo_proxy "${pkgdir}/usr/lib/chromium-ash-de/mojo_proxy"

  install -Dm644 icudtl.dat "${pkgdir}/usr/lib/chromium-ash-de/icudtl.dat"
  install -Dm644 snapshot_blob.bin "${pkgdir}/usr/lib/chromium-ash-de/snapshot_blob.bin"
  install -Dm644 vk_swiftshader_icd.json "${pkgdir}/usr/lib/chromium-ash-de/vk_swiftshader_icd.json"
  install -Dm644 metadata.json "${pkgdir}/usr/lib/chromium-ash-de/metadata.json"

  install -Dm644 chrome_100_percent.pak "${pkgdir}/usr/lib/chromium-ash-de/chrome_100_percent.pak"
  install -Dm644 chrome_200_percent.pak "${pkgdir}/usr/lib/chromium-ash-de/chrome_200_percent.pak"
  install -Dm644 resources.pak "${pkgdir}/usr/lib/chromium-ash-de/resources.pak"
  install -Dm644 keyboard_resources.pak "${pkgdir}/usr/lib/chromium-ash-de/keyboard_resources.pak"
  install -Dm644 headless_command_resources.pak "${pkgdir}/usr/lib/chromium-ash-de/headless_command_resources.pak"

  cp -a --no-preserve=ownership locales/*.pak "${pkgdir}/usr/lib/chromium-ash-de/locales/"
  cp -a --no-preserve=ownership \
    resources \
    MEIPreload \
    IwaKeyDistribution \
    angledata \
    dbus \
    mojo_service_manager \
    "${pkgdir}/usr/lib/chromium-ash-de/"

  chmod -R u+rwX,go+rX,go-w "${pkgdir}/usr/lib/chromium-ash-de"

  cat > "${pkgdir}/usr/bin/ash-shell" <<'EOF'
#!/usr/bin/env sh
exec /usr/lib/chromium-ash-de/chrome "$@"
EOF
  chmod 755 "${pkgdir}/usr/bin/ash-shell"

  cat > "${pkgdir}/usr/bin/chromium-ash" <<'EOF'
#!/usr/bin/env sh
exec /usr/lib/chromium-ash-de/chrome "$@"
EOF
  chmod 755 "${pkgdir}/usr/bin/chromium-ash"

  install -Dm644 \
    "${srcdir}/src/chrome/app/theme/chromium/linux/product_logo_128.png" \
    "${pkgdir}/usr/share/pixmaps/chromium-ash-de.png"
  install -Dm644 "${srcdir}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
