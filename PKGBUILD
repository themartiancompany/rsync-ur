# SPDX-License-Identifier: AGPL-3.0

#    -----------------------------------------------------
#    Copyright © 2024, 2025, 2026  Pellegrino Prevete
#
#    All rights reserved
#    -----------------------------------------------------
#
#    This program is free software: you can redistribute
#    it and/or modify it under the terms of the
#    GNU Affero General Public License as published by
#    the Free Software Foundation, either version 3 of
#    the License, or (at your option) any later version.
#
#    This program is distributed in the hope that it
#    will be useful, but WITHOUT ANY WARRANTY;
#    without even the implied warranty of
#    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
#    See the GNU Affero General Public License for
#    more details.
#
#    You should have received a copy of the
#    GNU Affero General Public License
#    along with this program.
#    If not, see <https://www.gnu.org/licenses/>.

# Maintainers:
#   Truocolo
#     <truocolo@aol.com>
#     <truocolo@0x6E5163fC4BFc1511Dbe06bB605cc14a3e462332b>
#   Pellegrino Prevete (dvorak)
#     <pellegrinoprevete@gmail.com>
#     <dvorak@0x87003Bd6C074C713783df04f36517451fF34CBEf>
# Contributors:
#   Christian Hesse
#     <mail@eworm.de>
#   T.J. Townsend
#     <blakkheim@archlinux.org>

_os="$(
  uname \
    -o)"
if [[ "${_os}" == "Android" ]]; then
  _libc="ndk-sysroot"
  _compiler="clang"
  _libcompiler="llvm-libs"
elif [[ "${_os}" == "GNU/Linux" ]]; then
  _libc="glibc"
  _compiler="gcc"
  _libcompiler="libgcc"
elif [[ "${_os}" == "Msys" ]]; then
  _libc="msys2-w32api-runtime"
  _libc_headers="msys2-w32api-headers"
  _compiler="gcc"
  _libcompiler="gcc-libs"
  _sh="sh"
else
  _msg=(
    "Unknown operating"
    "system '${_os}'."
  )
  msg \
    "${_msg[*]}"
  _libc="msys2-w32api-runtime"
  _libc_headers="msys2-w32api-headers"
  _compiler="gcc"
  _libcompiler="gcc-libs"
  _sh="sh"
fi
_evmfs_available="$(
  command \
    -v \
    "evmfs" || \
    true)"
if [[ ! -v "_evmfs" ]]; then
  if [[ "${_evmfs_available}" != "" ]]; then
    _evmfs="true"
  elif [[ "${_evmfs_available}" == "" ]]; then
    _evmfs="false"
  fi
fi
if [[ ! -v "_ns" ]]; then
  _ns="RsyncProject"
  _ns="themartiancompany"
fi
if [[ ! -v "_git_service" ]]; then
  _git_service="github"
fi
if [[ ! -v "_tag_name" ]]; then
  if [[ "${_git}" == "true" ]]; then
    _tag_name="commit"
  elif [[ "${_git}" == "false" ]]; then
    _tag_name="commit"
  fi
fi
if [[ ! -v "_archive_format" ]]; then
  if [[ "${_git}" == "true" ]]; then
    if [[ "${_evmfs}" == "true" ]]; then
      _archive_format="bundle"
    elif [[ "${_evmfs}" == "false" ]]; then
      _archive_format="git"
    fi
  elif [[ "${_git}" == "false" ]]; then
    if [[ "${_git_service}" == "github" ]]; then
      _archive_format="zip"
    elif [[ "${_git_service}" == "gitlab" ]]; then
      _archive_format="tar.gz"
    fi
  fi
fi
if [[ ! -v "_systemd" ]]; then
  if [[ "${_os}" == "GNU/Linux" ]]; then
    _systemd="true"
  fi
fi
if [[ ! -v "_docs" ]]; then
  _docs="true"
fi
_py="python"
_pkg=rsync
pkgbase="${_pkg}"
pkgname=(
  "${_pkg}"
)
_bundle_commit="f5fa55672db9c65dffb8698eeab3173a93692e16"
_commit="f26f747b8017b321d3776becc69f330dd889fa21"
pkgver=3.4.4
if [[ ! -v "_tag" ]]; then
  if [[ "${_tag_name}" == "commit" ]]; then
    _tag="${_commit}"
  elif [[ "${_tag_name}" == "pkgver" ]]; then
    _tag="${pkgver}"
  fi
fi
pkgrel=1
_pkgdesc=(
  'A fast and versatile file'
  'copying tool for remote and'
  'local files.'
)
arch=(
  'aarch64'
  'arm'
  'armv7l'
  'armv8l'
  'i686'
  'mips'
  'pentium4'
  'powerpc'
  'x86_64'
)
url="https://${_pkg}.samba.org"
license=(
  'GPL-3.0-or-later'
)
depends=(
  'acl'
  'libacl.so'
  'libxxhash.so'
  'lz4'
  'openssl'
  'popt'
  'xxhash'
  'zlib'
  'zstd'
)
optdepends=(
  "${_py}: for r${_pkg}"
  "systemd: to use rsync with systemd"
)
makedepends=(
  "${_libc}"
  "${_compiler}"
  "${_py}-commonmark"
)
if [[ "${_os}" == "Msys" ]]; then
  makedepends+=(
    "${_libc_headers}"
    "windows-default-manifest"
  )
fi
if [[ "${_evmfs}" == "true" ]]; then
  makedepends+=(
    "evmfs"
  )
fi
if [[ "${_git}" == "true" ]]; then
  makedepends+=(
    "git"
  )
fi
backup=(
  "etc/${_pkg}d.conf"
)
_bundle_sum="b6ae450b49b209a174e30c98870afa3ca41fd77f90c1e638af49b193be57d152"
_bundle_sig_sum="2153cae628d9974af12006d995ab0a63a476fd7e199e4c09c28e42bb1036b5e6"
_github_sum="f0b355f37c9de1c127de4203f64aa522388fc71f5649b4c47ccef396eb0828e5"
_github_sig_sum="3b1af94db5dc3ab474a8c749dec1860355fc4a56e523b29002f6abc368a78fba"
_rsync_sum='a5269af1aa7233d453e89f9438c37e4a0268de256c2889dd0195a5cb820674cc'
if [[ "${_evmfs}" == "true" ]]; then
  if [[ "${_git}" == "true" ]]; then
    _sum="${_bundle_sum}"
    _sig_sum="${_bundle_sig_sum}"
  fi
elif [[ "${_evmfs}" == "false" ]]; then
  if [[ "${_ns}" == "RsyncProject" ]]; then
    _sum="${_rsync_sum}"
    _sig_sum="${_rsync_sig_sum}"
  elif [[ "${_ns}" == "themartiancompany" ]]; then
    _sum="${_github_sum}"
    _sig_sum="${_github_sig_sum}"
  fi
fi
_tarname="${_pkg}-${_tag}"
_tarfile="${_tarname}.${_archive_format}"
_evmfs_ns="0x1c21301dda7456856B56Af181fcfEA9Ff3Fd419B"
# Dvorak
_sig_ns="0x87003Bd6C074C713783df04f36517451fF34CBEf"
_chain_id="100"
_evmfs_address="0x69470b18f8b8b5f92b48f6199dcb147b4be96571"
_evmfs_dir="evmfs://${_chain_id}/${_evmfs_address}/${_evmfs_ns}"
_evmfs_sig_dir="evmfs://${_chain_id}/${_evmfs_address}/${_sig_ns}"
_evmfs_uri="${_evmfs_dir}/${_sum}"
_sig_uri="${_evmfs_dir}/${_sig_sum}"
_sig_src="${_tarfile}.sig::${_sig_uri}"
_http="https://${_git_service}.com"
_url="${_http}/${_ns}/${_pkg}"
source=(
  "${_pkg}d.conf"
)
sha256sums=(
  '733ccb571721433c3a6262c58b658253ca6553bec79c2bdd0011810bb4f2156b'
)
if [[ "${_evmfs}" == "true" ]]; then
  if [[ "${_git}" == "true" ]]; then
    _uri="${_evmfs_uri}"
    source+=(
      "${_sig_src}"
    )
    sha256sums+=(
      "${_sig_sum}"
    )
  fi
elif [[ "${_evmfs}" == "false" ]]; then
  if [[ "${_git}" == "true" ]]; then
    _uri="git+${_url}.git?signed#tag=v${pkgver}"
  elif [[ "${_git}" == "false" ]]; then
    _uri=""
    if [[ "${_git_service}" == "github" ]]; then
      if [[ "${_tag_name}" == "commit" ]]; then
        _uri="${_url}/archive/${_commit}.${_archive_format}"
        _sum="${_github_sum}"
      fi
    elif [[ "${_git_service}" == "gitlab" ]]; then
      if [[ "${_tag_name}" == "commit" ]]; then
        _uri="${_url}/-/archive/${_tag}/${_tag}.${_archive_format}"
      fi
    fi
  fi
fi
_src="${_tarfile}::${_uri}"
source+=(
  "${_src}"
)
sha256sums+=(
  "${_sum}"
)
validpgpkeys=(
  # Wayne Davison
  #   <wayned@users.sourceforge.net>
  '0048C8B026D4C96F0E589C2F6C859FB14B96A8C5'  
  # Andrew Tridgell
  #   <andrew@tridgell.net
  '9FEF112DCE19A0DC7E882CB81BB24997A8535F6F'
  # Truocolo
  #   <truocolo@aol.com>
  '97E989E6CF1D2C7F7A41FF9F95684DBE23D6A3E9'
  'DD6732B02E6C88E9E27E2E0D5FC6652B9D9A6C01'
  # Pellegrino Prevete (dvorak)
  #   <dvorak@0x87003Bd6C074C713783df04f36517451fF34CBEf>
  '12D8E3D7888F741E89F86EE0FEC8567A644F1D16'
)

_backports=(
)

_reverts=(
)

_git_unbundle() {
  local \
    _tarname="${1}" \
    _bundle \
    _repo \
    _msg=()
  _bundle="${srcdir}/${_tarname}.bundle"
  _repo="${srcdir}/${_tarname}"
  _msg=(
    "Cloning '${_bundle}' into '${_repo}'."
  )
  msg \
    "${_msg[*]}"
  git \
    clone \
      "${_bundle}" \
      "${_repo}" || \
  git \
    -C \
      "${_repo}" \
      pull || \
  true
}

prepare() {
  local \
    _bash_files=() \
    _commit \
    _like
    _file \
    _os \
    _src
  _like="never-gonna-give-you-up"
  if [[ "${_evmfs}" == "true" ]]; then
    if [[ "${_git}" == "false" ]]; then
      ur \
        "${_like}"
    elif [[ "${_git}" == "true" ]]; then
      _git_unbundle \
        "${_tarname}"
    fi
  fi
  cd \
    "${_tarname}"
  for _commit in "${_backports[@]}"; do
    if [[ ${_commit} == *..* ]]; then
      git \
        log \
          --oneline \
          --reverse \
          "${_commit}"
    else
      git \
        log \
          --oneline \
          -1 \
          "${_commit}"
    fi
    git \
      cherry-pick \
        -n \
        -m1 \
        "${_commit}"
  done
  for _commit in "${_reverts[@]}"; do
    git \
      log \
        --oneline \
        -1 \
        "${_commit}"
    git \
      revert \
        -n \
        "${_commit}"
  done
  if [[ "${_systemd}" == "true" ]]; then
    # For historic reasons we install the
    # systemd unit as `rsyncd.*`, instead of
    # just `rsync.*`.
    # Let's make it conflict as expected with these names.
    sed \
      -i \
      '/^Conflicts=/s|'"${_pkg}.service"'|'"${_pkg}d.service"'|' \
      "packaging/systemd/${_pkg}.socket"
  fi
}

build() {
  local \
    _make_opts=()
  _make_opts+=(
    --prefix="/usr"
    --enable-ipv6
    --disable-debug
    --with-r${_pkg}
    --with-included-popt="no"
    --with-included-zlib="no"
  )
  cd \
    "${_tarname}"
  ./configure \
    "${_configure_opts[@]}"
  make
}

check() {
  local \
    _msg=()
  cd \
    "${_tarname}"
  # check for IPv6 support
  # https://gitlab.archlinux.org/archlinux/packaging/packages/rsync/-/commit/8936e33b245da170e7b5488b4ca35727ac9c4b68
  if rsync \
       -V | \
       grep \
         -q \
         'no IPv6'; then
    _msg=(
      'Built without IPv6 support!'
    )
    echo \
      "${_msg[*]}" \
      >&2
    exit \
      1
  fi
  make \
    test
}

package() {
  local \
    _file \
    _make_opts=()
  _make_opts+=(
    DESTDIR="${pkgdir}"
  )
  cd \
    "${_tarname}"
  make \
    "${_make_opts[@]}" \
    install
  if [[ "${_docs}" == "true" ]]; then
    # install support scripts to doc
    for _file in "support/"*; do
      install \
        -vDm0644 \
        "${_file}" \
        "${pkgdir}/usr/share/doc/${_pkg}/${_file}"
    done
    install \
      -vDm0644 \
      "tech_report.tex" \
      "${pkgdir}/usr/share/doc/${_pkg}/tech_report.tex"
  fi
  install \
    -vDm0644 \
    "../${_pkg}rd.conf" \
    "${pkgdir}/etc/${_pkg}d.conf"
  if [[ "${_systemd}" == "true" ]]; then
    install \
      -vDm0644 \
      "packaging/systemd/${_pkg}.service" \
      "${pkgdir}/usr/lib/systemd/system/rsyncd.service"
    install \
      -vDm0644 \
      "packaging/systemd/${_pkg}.socket" \
      "${pkgdir}/usr/lib/systemd/system/${_pkg}d.socket"
    install \
      -vDm0644 \
      "packaging/systemd/${_pkg}@.service" \
      "${pkgdir}/usr/lib/systemd/system/${_pkg}d@.service"
  fi
}
