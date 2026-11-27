# Maintainer: Shadichy <shadichy@blisslabs.org>
# chromium-ash-de: Chromium for ChromeOS with the Ash desktop stack - Arch
# Linux package. Built from upstream Chromium with the Ash platform enabled;
# set CROS_LOCAL_SRC to a local ChromiumOS checkout to build it instead of the
# upstream git URL.

pkgname=('chromium-ash-de')
pkgver=160.0.8177.0
pkgrel=1
pkgdesc='Chromium for ChromeOS with the Ash desktop environment'
url='https://chromium.googlesource.com/chromium/src.git'
arch=('x86_64')
license=('BSD-3-Clause')
provides=('chromium-ash' 'chromium-ash-shell')
options=('!strip' '!debug')

depends=(
  'alsa-lib'
  'dbus'
  'expat'
  'fontconfig'
  'glibc'
  'libdrm'
  'libffi'
  'libgcc'
  'libglvnd'
  'libx11'
  'libxau'
  'libxcb'
  'libxcomposite'
  'libxdamage'
  'libxdmcp'
  'libxext'
  'libxfixes'
  'libxkbcommon'
  'libxrandr'
  'libxrender'
  'libxtst'
  'mesa'
  'nspr'
  'nss'
  'seatd'
  'systemd-libs'
  'wayland'
)

makedepends=(
  'alsa-lib'
  'at-spi2-core'
  'bison'
  'bluez-libs'
  'cairo'
  'chromium-build-gn'
  'clang>=24'
  'compiler-rt>=24'
  'crubit'
  'dav1d'
  'dbus'
  'flac'
  'flex'
  'git'
  'gn'
  'gperf'
  'gtk3'
  'jsoncpp'
  'krb5'
  'libcups'
  'libdrm'
  'libevdev'
  'libffi'
  'libinput'
  'libpulse'
  'libsecret'
  'libusb'
  'libva'
  'libxkbcommon'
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
  'rust'
  'seatd'
  'snappy'
  'speech-dispatcher'
  'vulkan-headers'
  'wayland'
  'wayland-protocols'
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
  source=("src::git+https://chromium.googlesource.com/chromium/src.git#tag=${pkgver}")
  sha256sums=('SKIP')
fi

source+=(
  'patches/0001-exo-wayland-protocols-xdg-and-cursor.patch'
  'patches/0002-exo-wayland-text-input-v3-and-input-method-v2.patch'
  'patches/0003-ozone-drm-evdev-libseat-support.patch'
  'patches/0004-ash-arch-standalone-gn-and-flags.patch'
  'patches/0005-ash-sni-appindicator-tray-host.patch'
  'patches/0006-ash-freedesktop-notifications-host.patch'
  'patches/0007-ash-xdg-desktop-app-publisher-and-shelf.patch'
  'patches/0008-ash-neo-lacros-shell-only-mode.patch'
  'patches/0009-ash-kimpanel-host.patch'
  'patches/0010-ash-m160-arch-compile-fixes.patch'
  'patches/0011-ash-drm-non-cros-display-and-egl.patch'
  'patches/0012-ash-kimpanel-dbus-and-drm-shell.patch'
  'LICENSE'
)
sha256sums+=(
  'df0dc5cac13dff36ef35229d740fba00e21826ce85db2a49cfffca6851500814'
  '58f665188c3b8ee9380399376c9521f83936797c9b589e317081900356a218ee'
  'd6ddf9631c23010c6c7aa81c6c2fe60424d601f881b2c8337cf7c64897d01a28'
  '42e2287cf11ec03546fcf09f0f58b22d245e116fa9a3ec870903d38081edf625'
  '8f633186ff429fcded8e159080c6d1704aca71c5b8f9bb021e62e8027d684e42'
  '3d172bf8952010926e99e0c156cd65ee63f08e1dc393e6371607f701ff596c8b'
  '735154aad8c66516a987c7a9f550cb28e88b10d81469fa6c698a7a93b33bf98e'
  '5dc95291d9a96e13eb95238f08e5aa358e8fcc331557739967eadcbb8668d79a'
  'c41f9ea7bf7fdb183eba1e9cb419320350af927063ccebfa969b7aa5b0bfb745'
  '02f4e4f280ff1a5babea7819b17eb8644f1007cb4cd1385b1d6baf4f0dd5b636'
  '27f6087691bec7983b154001a33ebcb2560ae5124a8bac63a46efbcbfc0023ca'
  'aa5df74ba7c7c69001e18bae88e221d7f84203ef3bcc42e44edf405c07984230'
  'abc028edc33b694f90cc4a6cbf8abd75112a255a744505df63cab3c57e4f201c'
)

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
    [[ "$name" == ".git" ]] && continue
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

  local -a touched=()
  mapfile -t touched < <(
    grep -hE "^(---|\+\+\+) [ab]/" \
      "$srcdir"/000[1-9]*.patch \
      "$srcdir"/001[0-9]-*.patch \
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
  for sub in ui/webui ui/file_manager ash/webui chrome/browser/resources components/webui; do
    if [[ -L "$work_root/$sub" ]]; then
      rm "$work_root/$sub"
      cp -a --reflink=auto "$src_root/$sub" "$work_root/$sub"
    fi
  done
}

prepare() {
  export PATH="/usr/local/bin:$PATH"
  local clang_base_path
  clang_base_path="$(dirname "$(dirname "$(readlink -f "$(command -v clang)")")")"

  _resolve_local_src
  if [[ -n "${_local_src_dir}" ]]; then
    _prepare_local_overlay "${_local_src_dir}" "$srcdir/src"
  fi

  cd "$srcdir/src"
  local _patch
  for _patch in \
    "$srcdir/0001-exo-wayland-protocols-xdg-and-cursor.patch" \
    "$srcdir/0002-exo-wayland-text-input-v3-and-input-method-v2.patch" \
    "$srcdir/0003-ozone-drm-evdev-libseat-support.patch" \
    "$srcdir/0004-ash-arch-standalone-gn-and-flags.patch" \
    "$srcdir/0005-ash-sni-appindicator-tray-host.patch" \
    "$srcdir/0006-ash-freedesktop-notifications-host.patch" \
    "$srcdir/0007-ash-xdg-desktop-app-publisher-and-shelf.patch" \
    "$srcdir/0008-ash-neo-lacros-shell-only-mode.patch" \
    "$srcdir/0009-ash-kimpanel-host.patch" \
    "$srcdir/0010-ash-m160-arch-compile-fixes.patch" \
    "$srcdir/0011-ash-drm-non-cros-display-and-egl.patch" \
    "$srcdir/0012-ash-kimpanel-dbus-and-drm-shell.patch"
  do
    patch -Np1 --fuzz=0 < "$_patch"
  done

  gn gen "$srcdir/out/Default" --args="
    clang_base_path=\"${clang_base_path}\"
    clang_use_chrome_plugins=false
    target_os=\"chromeos\"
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
    use_libseat=true
    use_system_libffi=true
  "
}

build() {
  export PATH="/usr/local/bin:$PATH"
  ninja -j"$(nproc)" -C "$srcdir/out/Default" chrome chrome_crashpad_handler
}

package() {
  cd "$srcdir/out/Default"

  install -d \
    "$pkgdir/usr/bin" \
    "$pkgdir/usr/lib/chromium-ash-de" \
    "$pkgdir/usr/lib/chromium-ash-de/locales"

  install -Dm755 chrome "$pkgdir/usr/lib/chromium-ash-de/chrome"
  install -Dm755 chrome_crashpad_handler "$pkgdir/usr/lib/chromium-ash-de/chrome_crashpad_handler"
  install -Dm755 chrome_sandbox "$pkgdir/usr/lib/chromium-ash-de/chrome_sandbox"
  install -Dm755 mojo_proxy "$pkgdir/usr/lib/chromium-ash-de/mojo_proxy"

  install -Dm644 icudtl.dat "$pkgdir/usr/lib/chromium-ash-de/icudtl.dat"
  install -Dm644 snapshot_blob.bin "$pkgdir/usr/lib/chromium-ash-de/snapshot_blob.bin"
  install -Dm644 vk_swiftshader_icd.json "$pkgdir/usr/lib/chromium-ash-de/vk_swiftshader_icd.json"
  install -Dm644 metadata.json "$pkgdir/usr/lib/chromium-ash-de/metadata.json"

  install -Dm644 chrome_100_percent.pak "$pkgdir/usr/lib/chromium-ash-de/chrome_100_percent.pak"
  install -Dm644 chrome_200_percent.pak "$pkgdir/usr/lib/chromium-ash-de/chrome_200_percent.pak"
  install -Dm644 resources.pak "$pkgdir/usr/lib/chromium-ash-de/resources.pak"
  install -Dm644 keyboard_resources.pak "$pkgdir/usr/lib/chromium-ash-de/keyboard_resources.pak"
  install -Dm644 headless_command_resources.pak "$pkgdir/usr/lib/chromium-ash-de/headless_command_resources.pak"

  find . -maxdepth 1 -name '*.so*' ! -name '*.TOC' \
    -exec cp -a --no-preserve=ownership -t "$pkgdir/usr/lib/chromium-ash-de" {} +

  cp -a --no-preserve=ownership locales/*.pak "$pkgdir/usr/lib/chromium-ash-de/locales/"
  cp -a --no-preserve=ownership \
    resources \
    MEIPreload \
    IwaKeyDistribution \
    angledata \
    dbus \
    mojo_service_manager \
    "$pkgdir/usr/lib/chromium-ash-de/"

  chmod -R u+rwX,go+rX,go-w "$pkgdir/usr/lib/chromium-ash-de"

  cat > "$pkgdir/usr/bin/ash-shell" <<'EOF'
#!/usr/bin/env sh
exec /usr/lib/chromium-ash-de/chrome "$@"
EOF
  chmod 755 "$pkgdir/usr/bin/ash-shell"

  cat > "$pkgdir/usr/bin/chromium-ash" <<'EOF'
#!/usr/bin/env sh
exec /usr/lib/chromium-ash-de/chrome "$@"
EOF
  chmod 755 "$pkgdir/usr/bin/chromium-ash"

  install -Dm644 \
    "$srcdir/src/chrome/app/theme/chromium/linux/product_logo_128.png" \
    "$pkgdir/usr/share/pixmaps/chromium-ash-de.png"
  install -Dm644 "$srcdir/LICENSE" "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
