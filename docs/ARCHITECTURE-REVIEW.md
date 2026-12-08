# SecureKVM: architecture, independence, and five-year adoption review

Review date: 2026-12-07 Pacific / 2026-12-08 UTC.

Repository examined: `MJWaters1985/securekvm`, HEAD
`93d190dbd0630941707978bb0807251d1a338be1`.
Published artifacts examined: RM1PE v0.1.0, whose tag is
`1b1b696d073db94fd4cbb963878b1da838cfb019`.

Target: GL.iNet Comet PoE GL-RM1PE, with the supplied RV1126B-P EVB V14,
1 GB RAM / 32 GB eMMC hardware description. During evidence collection,
no connection to the device was made and no firmware, fuse, repository
source, or Git history was changed.

This document records the assessment at the reviewed revision; it is not
a statement of the current firmware's security or support status. Source
citations are pinned to that revision so their line numbers remain useful.
The [security summary](../SECURITY-REVIEW.md) and this report were
subsequently committed as documentation only, without firmware fixes.

## Executive decision

**This is a genuine replacement kernel and userland for your model, not
just a collection of stock-firmware tweaks. However, it is not a
from-reset, independently rebuildable firmware stack, and it is not a
general-purpose Linux distribution.**

Its most important achievement is replacing the vendor's Linux media
modules and application stack with buildable public-source components.
Its most important remaining dependencies are the retained factory boot
chain, Rockchip's heavily specialized kernel/media interfaces, and the
HDMI bridge's existing firmware. Its most important organizational
weakness is that the public project has one observed contributor and only
days of release history.

For a security-focused KVM appliance, it is a promising laboratory
candidate. **I would not yet adopt it as an unattended, independently
maintained five-year platform.** Two high-confidence security findings,
incomplete manual recovery validation, and source-release reproducibility
gaps should be resolved first. For Asterisk, Tailscale, and general server
applications, use a separate conventional Linux machine unless you
deliberately want to become an embedded-distribution maintainer.

Evidence: [project status](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/README.md#L7),
[open encoder configuration](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/rm1pe.config#L1),
[retained boot-chain design](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L34),
[project non-goals](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L21), and the
security/recovery evidence below. Recommendations and scores are
judgments, not measured certifications.

## Evidence and validation limits

This review distinguishes:

- **Source fact:** implemented or selected by the inspected code/configuration.
- **Project-reported test:** hardware behavior described by the maintainer,
  not reproduced on your device.
- **Review inference:** an engineering consequence of that evidence.
- **Unknown:** evidence not present or not independently established.

I inspected build scripts, Buildroot configuration and hooks, source pins,
kernel fragments and patches, board device trees, media/HID implementation,
installation and recovery scripts, update state handling, release
instructions, CI, application security code through a specialized
read-only security review, Git history, and live GitHub release/activity
metadata.

I also downloaded the actual published RM1PE install archive, signed
bundle, and corresponding-source archive:

- All **11 entries** in the install folder's SHA256SUMS matched.
- The signed bundle's certificate chained to the checked-in root; its
  SHA-384 manifest signature verified with OpenSSL. Its leaf is a P-384
  non-CA code-signing certificate.
- All three image hashes and sizes in that signed manifest matched the
  downloaded install folder.
- The root fingerprint matched the fingerprint published in
  [README](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/README.md#L156).
- The source archive was listed and its target manifest, expanded
  Buildroot configuration, repository archive metadata, and selected MPP
  source-package contents were inspected.
- POSIX shell syntax passed for 36 scripts, after normalizing this Windows
  checkout's CRLF line endings in memory. An initial direct Windows-file
  check failed because of those line endings; repository files were not
  rewritten.
- The current GitHub `check` workflow was successful at the reviewed HEAD:
  [run 47477651580](https://github.com/MJWaters1985/securekvm/actions/runs/47477651580).

**Not performed:** a full image build, an independent reproducible rebuild,
Go tests locally, comprehensive binary disassembly, a recursive audit of
every upstream source file, live socket/traffic measurements, a stock
firmware audit, or any device/recovery test. The readily available Windows
environment did not have a working Go/Python build toolchain. Successful
artifact verification proves consistency and signature provenance, not
absence of vulnerabilities or trustworthy execution on a particular
device.

Published evidence is available in these
[v0.1.0 release](https://github.com/MJWaters1985/securekvm/releases/tag/v0.1.0)
archives:

- [RM1PE install archive](https://github.com/MJWaters1985/securekvm/releases/download/v0.1.0/rm1pe-v0.1.0.tar):
  `sbom.spdx.json` (runtime SBOM).
- [Corresponding-source archive](https://github.com/MJWaters1985/securekvm/releases/download/v0.1.0/securekvm-v0.1.0-source.tar):
  `legal-info/rm1pe/manifest.csv` (target source manifest) and
  `legal-info/rm1pe/buildroot.config` (expanded Buildroot configuration).
- [Signed RM1PE update bundle](https://github.com/MJWaters1985/securekvm/releases/download/v0.1.0/securekvm-rm1pe-v0.1.0.skvm):
  `manifest.json` (signed release manifest).

Extracted-evidence links below download the enclosing archives, not
individual files. File paths and configuration line numbers refer to
their extracted contents. The archives are not checked into this
repository; their continued availability depends on the release host.

## 1. Repository overview

### Purpose and supported platforms

The stated purpose is hardened, auditable firmware for RV1126B KVM-over-IP
devices, removing vendor cloud management and unnecessary services.
The targets are explicitly **GL-RM1PE** and **GL-RM4PE**. The project says
one unit of each has been tested. The RM4PE's local console is explicitly
not yet supported as a tested feature.

Evidence: [README](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/README.md#L3),
[board table](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L62),
[RM4PE limitations](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L169).

**Your Comet PoE is explicitly targeted, not merely indirectly compatible.**
However, there is no separate EVB V14 qualification matrix. The installer
checks the stock model/version, partition sizes, and U-Boot hash; it does
not establish compatibility by the board revision you supplied.
Your stock Linux 6.1.141 version alone is insufficient to pass that check:
the expected stock versions are RM1PE V1.5.1 release2 or V1.10.3 release1.

Evidence: [installer checks](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/install.sh#L172),
[known stock firmware](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/stock-firmware.txt#L10).

Other Rockchip boards and the non-PoE Comet should not be assumed supported.
The Comet Q/RMQ1 is described as a different Axera platform and future
work, not an available equivalent image.

Evidence: [supported Buildroot board configurations](https://github.com/MJWaters1985/securekvm/tree/93d190dbd0630941707978bb0807251d1a338be1/br2-external/configs),
[RMQ1 discussion](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L457),
[build board selection](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/kernel-build.sh#L19).

### What is replaced

Included:

- A separately built Linux kernel, board DTBs, local kernel patches, and
  RM4PE-specific drivers.
- Buildroot/glibc/BusyBox userland and init scripts.
- A new Go/C KVM application, `skvmd`: HTTPS/UI, authentication, direct
  WebRTC, capture/encoding, HID, virtual media, settings, and privileged
  hardware/update operations.
- Firewall, time synchronization, optional SSH, verity image generation,
  signing/verification, installation, update, and recovery helper scripts.

It does **not** retain kvmd, Janus, nginx, ttyd, or the stock vendor
management daemons as its running application architecture.

Evidence: [image build](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/build-image.sh#L41),
[application build](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/build-skvmd.sh#L21),
[userland description](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L208),
[excluded components](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L260).

### Complete replacement or vendor layer?

The precise answer is **replacement OS above a retained vendor platform**:

- Not a stock-userland modification layer: it boots its own kernel and rootfs.
- Not a complete bare-eMMC/factory firmware: no replacement DDR loader,
  TF-A/ATF, or U-Boot is built.
- It reuses the factory GPT and existing data/media filesystems.
- Stock OEM binaries and settings remain on storage by default, although
  they are not mounted into the normal replacement root or selected to run.
  Removing them is an installation option.

Evidence: [boot-chain boundary](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L34),
[installer preservation/removal behavior](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/install.sh#L399),
[persistent-data mounting](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/etc/init.d/S01data#L12).

## 2. Build and supply chain

### Source to flash, end to end

1. **Prepare the build container.** The wrapper selects podman/docker and
   tags its image from the Containerfile hash. The container uses Debian 12
   by image digest and Debian package repositories at a fixed snapshot.
   Go 1.27.4 is downloaded as a precompiled Linux-amd64 distribution and
   checked against a literal SHA-256.

   Evidence: [wrapper](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/in-container.sh#L6),
   [Containerfile](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/container/Containerfile#L8).

2. **Fetch Buildroot 2025.02.20.** It is shallow-fetched from the official
   Buildroot GitLab repository. The board defconfig selects ARM64
   Cortex-A53, Buildroot's own glibc/C++ toolchain, GCC 13, BusyBox init,
   squashfs/Zstandard, and the target packages.

   Evidence: [source pins](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/sources.lock#L3),
   [fetch helper](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/lib.sh#L9),
   [board defconfig](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/configs/securekvm_rm1pe_defconfig#L1).

3. **Build target tools/libraries, then `skvmd`.** Buildroot first builds
   its toolchain, MPP, tinyalsa, and Opus. Go/cgo then builds the ARM64
   application using that target compiler/sysroot and checked-in vendored
   Go modules. It does not need your stock Python installation or media
   modules.

   Evidence: [build ordering](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/build-image.sh#L41),
   [Go/cgo invocation](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/build-skvmd.sh#L13),
   [module pins](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/go.mod#L3).

4. **Assemble rootfs and licensing.** Buildroot applies the overlay and
   hooks; the hooks install `skvmd`, configure release/dev credentials,
   install update roots, reject modules and forbidden components, and set
   up runtime account files. `make legal-info` supplies target package
   licenses; an additional collector adds kernel/Go/module licensing.
   Rootfs is rebuilt with the resulting license index.

   Evidence: [post-build hook](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/post-build.sh#L17),
   [post-fakeroot hook](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/post-fakeroot.sh#L7),
   [license collection](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/collect-licenses.py#L59),
   [build passes](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/build-image.sh#L47).

5. **Append dm-verity data.** The squashfs is padded to 4 KiB blocks and
   receives a SHA-256 hash tree, with a deterministic image-derived salt.

   Evidence: [verity implementation](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/verity.py#L23).

6. **Prepare and compile two kernels.** Fetch the pinned Rockchip commit;
   verify/apply the compressed stable merge; copy board sources and local
   drivers; apply the five local patch files. Merge the GL-derived
   defconfig, hardening, board, and per-slot command-line configuration.
   Debian's `aarch64-linux-gnu-` compiler builds the kernel, distinct from
   Buildroot's userspace compiler. Configuration checks reject requested
   fragment settings that did not survive Kconfig resolution.

   Evidence: [kernel preparation](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/kernel-prepare.sh#L24),
   [kernel build](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/kernel-build.sh#L19),
   [configuration enforcement](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/kernel-build.sh#L73).

7. **Pack FIT images.** Build a Rockchip resource image with the board DTB,
   include the kernel/DTB/resource in FIT, and use `mkimage`. RM4PE adds a
   source-rendered front-panel logo. These FITs contain hashes, not a
   verified-boot signing chain.

   Evidence: [FIT packing](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/build-fit.sh#L25),
   [FIT configuration](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/build-fit.sh#L43).

8. **Enforce slot sizes and produce release metadata.** Rootfs including
   verity must fit 32 MiB; each boot image must fit 32 MiB. Generate an
   SPDX SBOM, release folder/checksums, and a signed `.skvm` bundle with
   manifest and signing certificate.

   Evidence: [rootfs limit/SBOM](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/build-image.sh#L75),
   [boot limit](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/build-fit.sh#L72),
   [release folder](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/release-dir.sh#L19),
   [bundle construction](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/make-bundle.sh#L47).

9. **Install by SSH from stock.** The installer validates the device,
   writes/verifies slot B, boots it once, confirms its services, makes B
   the normal boot temporarily, and then writes/verifies A. It does not
   produce or flash a new whole-device Rockchip factory image.

   Evidence: [installation flow](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/install.sh#L293),
   [normal-boot transition](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/install.sh#L377).

### External runtime dependency inventory

The actual v0.1.0 SBOM has **50 package entries**: the image aggregate,
SecureKVM itself, and the following **48 external components**. The
published target manifest provides the full glibc/MPP revisions and source
sites. Versions below are artifact evidence, not guesses from package
names.

| Non-Go-module component | Published version / pin |
|---|---|
| Linux | 6.1.193, Rockchip base plus described changes |
| GCC runtime: libgcc_s, libstdc++ | 13.4.0 |
| glibc | 2.41-167-gf247c0a2fb5b3e48a771d2d23efc9a45c64e957d |
| BusyBox | 1.37.0 |
| libxcrypt | 4.4.38 |
| ca-certificates | 20260816+nmu1 |
| chrony | 4.6.1 |
| GnuTLS | 3.8.13 |
| libtasn1 | 4.21.0 |
| libunistring | 1.3 |
| nettle | 3.10.1 |
| GMP | 6.3.0 |
| libcap | 2.73 |
| Dropbear | 2026.93 |
| libmnl | 1.0.5 |
| libnftnl | 1.2.7 |
| nftables | 1.1.0 |
| Opus | 1.4 |
| tinyalsa | 2.0.0 |
| tzdata | 2026e |
| Rockchip MPP | 9b56348cc61393c84662e6d6dd78feae67773a36 |
| Go standard library/runtime | go1.27.4 |

Evidence for every row:
[published SBOM](https://github.com/MJWaters1985/securekvm/releases/download/v0.1.0/rm1pe-v0.1.0.tar) and
[published target manifest](https://github.com/MJWaters1985/securekvm/releases/download/v0.1.0/securekvm-v0.1.0-source.tar).
The source mechanisms are
[license collection](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/collect-licenses.py#L73),
[SBOM generation](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/sbom.py#L70), and
[MPP package definition](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/package/rockchip-mpp/rockchip-mpp.mk#L8).

All 26 Go modules are pinned in
[go.mod](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/go.mod#L5) and represented in
[vendor/modules.txt](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/vendor/modules.txt#L1):

| Module | Version |
|---|---|
| github.com/google/uuid | v1.6.0 |
| github.com/pion/datachannel | v1.6.4 |
| github.com/pion/dtls/v3 | v3.1.16 |
| github.com/pion/ice/v4 | v4.4.10 |
| github.com/pion/interceptor | v0.1.53 |
| github.com/pion/logging | v0.2.4 |
| github.com/pion/mdns/v2 | v2.2.2 |
| github.com/pion/randutil | v0.1.0 |
| github.com/pion/rtcp | v1.2.20 |
| github.com/pion/rtp | v1.10.6 |
| github.com/pion/sctp | v1.12.2 |
| github.com/pion/sdp/v3 | v3.0.20 |
| github.com/pion/srtp/v3 | v3.1.3 |
| github.com/pion/stun/v4 | v4.0.1 |
| github.com/pion/transport/v5 | v5.1.6 |
| github.com/pion/turn/v5 | v5.1.4 |
| github.com/pion/webrtc/v4 | v4.2.29 |
| github.com/wlynxg/anet | v0.0.5 |
| golang.org/x/crypto | v0.59.0 |
| golang.org/x/image | v0.48.0 |
| golang.org/x/net | v0.63.0 |
| golang.org/x/sys | v0.50.0 |
| golang.org/x/term | v0.48.0 |
| golang.org/x/text | v0.44.0 |
| golang.org/x/time | v0.16.0 |
| rsc.io/qr | v0.2.0 |

The presence of STUN/TURN/mDNS libraries as transitive source dependencies
does not mean those external services are used. The runtime WebRTC
configuration disables discovery and configures no external ICE servers.
Evidence: [WebRTC setup](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/stream/hub.go#L195).

The source/build also uses Linux userspace headers **6.1.192**,
Buildroot's common/SysV skeletons, and Buildroot package patches. Headers
being one stable revision behind the runtime kernel is not by itself a
kernel ABI defect. The directly maintained extra userspace patch fixes
tinyalsa's installed headers.

Evidence: [published target manifest](https://github.com/MJWaters1985/securekvm/releases/download/v0.1.0/securekvm-v0.1.0-source.tar),
[tinyalsa patch](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/patches/tinyalsa/0001-meson-install-attributes.h.patch#L1).

### Build, signing, installation, and service dependencies

- **Host/container:** Linux, podman or Docker, Debian base image and its
  preinstalled packages, Debian snapshot infrastructure and archive keys.
  Explicitly installed packages are `bc`, `bison`, `build-essential`,
  `ca-certificates`, `cpio`, `curl`, `device-tree-compiler`, `file`, `flex`,
  `gcc-aarch64-linux-gnu`, `git`, `kmod`, `libelf-dev`, `libncurses-dev`,
  `libssl-dev`, `patch`, `perl`, `python3`, `rsync`, `u-boot-tools`, `unzip`,
  `wget`, `xz-utils`, `binutils-aarch64-linux-gnu`,
  `gcc-12-plugin-dev-aarch64-linux-gnu`, and `libgmp-dev`.
  Evidence: [Containerfile](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/container/Containerfile#L22).
- **Buildroot host tools:** the pinned Buildroot tree selects its
  cross-toolchain and per-package build tooling, including the CMake/Meson
  infrastructure used for MPP/tinyalsa and squashfs image tooling.
  The expanded configuration records binutils 2.43.1 and GCC 13.4.0.
  **No complete built-container package inventory or Buildroot
  host-manifest is published in the examined source archive. I cannot
  certify an exhaustive, versioned inventory of every transitive
  build-host dependency.** The target SBOM is not such an inventory.
  Evidence: [expanded configuration](https://github.com/MJWaters1985/securekvm/releases/download/v0.1.0/securekvm-v0.1.0-source.tar),
  [target-only collection](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/collect-licenses.py#L73),
  [source archive selection](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/source-bundle.sh#L58).
- **Signing:** OpenSSL or an external signing command. The documented PIV
  path additionally needs Python >=3.9, `uv`, a YubiKey/PIV/PCSC stack, and
  `yubikey-manager==5.9.2`; the Python transitive dependency graph is not
  hash-locked here. Evidence:
  [PIV helper](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/piv-sign.py#L3),
  [signing commands](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/signing.sh#L25).
- **Installation/uninstallation:** trusted macOS/Linux host tools, SSH,
  ssh-keygen, curl, checksumming/tar/core tools; OpenSSL for signed
  installation, Python 3 for stock-image parsing. Initial installation
  also executes through stock root and uses stock Python/dropbearkey.
  Evidence: [installer requirements](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/install.sh#L90),
  [stock prerequisites](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/install.sh#L200),
  [uninstaller](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/uninstall.sh#L70).
- **USB recovery:** an externally supplied `rkdeveloptool` and working
  device-specific loader-mode entry. No pinned build of that tool or
  proven matching USB loader is supplied.
  Evidence: [USB restore](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/usb-restore.sh#L8),
  [unresolved loader choice](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/RECOVERY.md#L78).
- **CI:** GitHub Actions, pinned checkout/setup-go action commits, hosted
  Ubuntu 24.04, and an apt-installed `cryptsetup-bin` for verity tests.
  Evidence: [workflow](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/.github/workflows/check.yml#L18).
- **Operational external services:** DHCP/DNS as configured and default
  NTS time services at Cloudflare, Netnod, and PTB. No online update feed
  is required by the implementation. Evidence:
  [time sources](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/etc/securekvm/ntp-default.sources#L1).

Source/download locations are distributed across the pins, Buildroot
recipes, the MPP package, Go module metadata, and Containerfile; they are
**not all in sources.lock**. Most target archive provenance is inherited
from Buildroot's recipes/hashes. The custom MPP package pins a commit but
has no adjacent `.hash` file in the examined tree. Buildroot itself is
pinned to a tag rather than a literal commit; the fetch helper does not
verify upstream Git signatures.

Evidence: [sources.lock](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/sources.lock#L1),
[MPP package directory](https://github.com/MJWaters1985/securekvm/tree/93d190dbd0630941707978bb0807251d1a338be1/br2-external/package/rockchip-mpp),
[fetch helper](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/lib.sh#L9).

### Vendor-supplied, precompiled, proprietary, and opaque components

| Item | What the evidence supports |
|---|---|
| GL board DTS and RM1PE defconfig | Vendor source incorporated into this repository, with the upstream GL commit recorded; auditable source, not a binary dependency fetched during ordinary builds. |
| Rockchip kernel, SoC drivers, and MPP | Vendor-maintained public source. Vendor-specific does not mean proprietary. |
| Factory DDR/SPL/idblock, TF-A/ATF, U-Boot | Retained device boot chain, not built or fully inventoried here. U-Boot hash checking covers known stock U-Boot partitions only. Exact first-stage/EL3 contents, versions, source correspondence, and licensing are not established. Do not label every retained stage proprietary merely from its name. |
| LT6911C internal/SPI firmware | Existing opaque bridge firmware is used, not rebuilt. The patch documents its firmware area, HDCP-key area, and separate EDID area. No firmware source/replacement build is provided. |
| eMMC controller/other silicon firmware | Not inventoried by this repository. A whole-hardware-stack audit cannot be claimed. |
| Stock OEM/settings files left on disk | Preserved by default; optional deletion. Contents of your particular device have not been audited. They are not the replacement rootfs. |
| Build container and Debian tools | Precompiled build-host executables, pinned through image digest/snapshot, not bootstrapped from source by this project. |
| Go distribution | Explicit precompiled Go toolchain input, checksum-pinned. The application/runtime is then compiled for the target. |
| MPP source archive development helpers | The pinned upstream archive contains `tools/AStyle.exe` and `tools/TextEncoding.exe` (Windows PE), plus `tools/astyle` (x86-64 ELF). I classified these without executing them. They are development/formatting helpers, not evidence of proprietary ARM64 media libraries in the firmware; their own source correspondence was not established. `tools/yuvplay` is a shell script, not a binary. |
| Kernel stable `.patch.xz` | Compressed source patch, not a precompiled kernel. Its SHA-256 matched the checked-in checksum. |
| Shipped target executables | Naturally compiled release outputs; build recipes and SBOM indicate public-source components. I did not perform an independent rootfs binary-for-binary provenance census. |

Evidence: [GL provenance](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/sources.lock#L5),
[kernel preparation](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/kernel-prepare.sh#L24),
[encoder choice](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/rm1pe.config#L1),
[retained loader checks](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/install.sh#L223),
[bridge flash layout](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/patches/0005-lt6911c-edid-write.patch#L18),
[container inputs](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/container/Containerfile#L8),
[MPP pin](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/package/rockchip-mpp/rockchip-mpp.mk#L8),
and the MPP archive in the
[published source release](https://github.com/MJWaters1985/securekvm/releases/tag/v0.1.0).
The upstream helper paths can also be inspected at the
[pinned MPP tools directory](https://github.com/rockchip-linux/mpp/tree/9b56348cc61393c84662e6d6dd78feae67773a36/tools).

No evidence was found that the replacement Linux image requires the
stock `kmpp.ko`, `kmpp_smart`, `rockit*`, closed vendor daemons, or a
precompiled vendor ARM64 userspace media library. The source selection and
module-removal guard substantiate that narrower claim. They do not prove
the entire physical device is free of opaque firmware.

Evidence: [encoder explanation](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L189),
[module rejection](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/post-build.sh#L17),
[MPP source build](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/package/rockchip-mpp/rockchip-mpp.mk#L13).

### Can it be reproduced entirely from source?

**Replacement Linux kernel/rootfs: designed to be source-buildable.
Whole bootable device: no. Independently reproduced by this review: no.**

The reproducibility work is meaningful: fixed container inputs,
SOURCE_DATE_EPOCH, Buildroot reproducibility, fixed kernel identity,
trimmed Go paths/build IDs, deterministic verity salt, and a comparison
script. The project reports a second clean build on the same machine,
not independent-machine reproduction.

Evidence: [epoch handling](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/in-container.sh#L17),
[kernel timestamps](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/kernel-build.sh#L54),
[Go flags](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/build-skvmd.sh#L20),
[comparison script](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/repro-check.sh#L15),
[remaining reproducibility work](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L694).

Important limitations found:

1. **Published source tar is not a turnkey reproducible checkout.**
   Its nested repository archive has neither `.git` nor `.version` nor
   `.source-date-epoch`. The source-bundle script uses `git archive` but
   does not inject the two fallback files. Following the source archive's
   generic README instructions therefore loses version/epoch inputs:
   the wrapper can fall back to current time and the post-build hook to
   `unknown`. A knowledgeable maintainer can recover the values from the
   release/tag/SBOM, but that is missing automation/documentation, not
   out-of-the-box reproduction.
   Evidence: [archive construction](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/source-bundle.sh#L37),
   [ignored metadata](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/.gitignore#L12),
   [epoch fallback](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/in-container.sh#L20),
   [version fallback](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/post-build.sh#L83).
   Absence was also checked in the actual published nested archive.
2. **The archive is not an offline build environment.** It preserves the
   repository, Buildroot, kernel, and target source packages, but the
   normal build still fetches upstreams and needs the container/host build
   dependency closure. Host-manifest and host-source closure are absent.
   Evidence: [archive contents](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/source-bundle.sh#L11),
   [build fetch](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/build-image.sh#L22).
3. **Go standard-library/runtime sources are not separately preserved in
   the source release.** Their license/version is collected from GOROOT,
   but source-bundle only archives repository/kernel/Buildroot/target
   sources. The actual archive contains no Go toolchain/runtime source
   archive. Public Go sources remain obtainable; archival completeness
   should nevertheless be improved. This is not a legal-compliance ruling.
   Evidence: [Go collection](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/collect-licenses.py#L96),
   [source selection](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/source-bundle.sh#L47).
4. **The signed envelope is not bit-reproducible as a whole.**
   `make-bundle.sh` uses signing-time wall clock and a fresh ECDSA
   signature. The reproducibility script compares images and SBOM, not
   an identical `.skvm` file.
   Evidence: [manifest creation](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/make-bundle.sh#L47),
   [comparison targets](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/repro-check.sh#L16).
5. **Build-host bootstrap trust remains.** Debian and Go executables are
   trusted binary inputs; there is no independently bootstrapped or
   diverse-double-compiled toolchain. Go's Linux-amd64 download also makes
   the nominally generic Linux container practically an x86-64 build path.
   Evidence: [Containerfile](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/container/Containerfile#L32).

The SBOM is useful but deliberately records `filesAnalyzed: false`,
`downloadLocation: NOASSERTION`, and numerous unnormalized license
expressions as comments. It is an inventory, not a file-level provenance
attestation or vulnerability clearance.
Evidence: [SBOM fields](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/sbom.py#L77).

## 3. Firmware architecture: boot, storage, updates, reset

### Bootloader and boot chain

The project documents the retained chain as idbloader / TF-A / U-Boot.
The installer identifies the raw first-stage area beginning at eMMC
sector 64 and checks the `uboot` partition against known vendor images.
The factory loader hash is displayed, not validated against a known
batch-specific reference. There is no bootloader source checkout,
configuration, build target, or upgrade mechanism here that replaces
that chain.

Evidence: [layer boundary](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L34),
[raw loader hashing](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/install.sh#L185),
[loader parser](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/rkloader-match.py#L2),
[future own-loader requirement](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/RECOVERY.md#L98).

Exact ROM policy/fuse state, DDR firmware, BL31/TEE contents, and U-Boot
configuration of your unit remain unknown. The repository documents
unsigned boot, but I did not inspect your hardware's boot log or OTP.

### Expected partition layout

This is the existing stock layout, not a newly generated disk image:

| Partition | Expected size | SecureKVM use |
|---|---:|---|
| `uboot` | 4 MiB | Retained vendor bootloader partition |
| `misc` | 4 MiB | Retained; updater writes only its boot-recovery command field |
| `boot` | 32 MiB | Slot A FIT |
| `recovery` | 32 MiB | Slot B FIT, replacing stock recovery contents |
| `backup` / p5 | 32 MiB | Slot B squashfs plus verity |
| `rootfs` / p6 | 1024 MiB | Slot A squashfs plus verity |
| `oem` | 192 MiB | Not used by replacement OS; retained or optionally zeroed |
| `userdata` | 1024 MiB | Existing ext4; SecureKVM uses its `securekvm` directory |
| `factory` | 1 MiB | Retained; startup reads the MAC at offset 0x0a |
| `media` | Remaining device-specific space | Existing exFAT, with vfat fallback, for virtual-media images |

Evidence for expected sizes:
[installer layout validation](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/install.sh#L202).
Evidence for p5/p6:
[slot command lines](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/kernel-build.sh#L27).
Evidence for `misc`:
[boot-switch implementation](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/usr/sbin/skvm-update#L26).
Evidence for MAC:
[S10mac](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/etc/init.d/S10mac#L1).
Evidence for media:
[S01data](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/etc/init.d/S01data#L30).

The USB test script records recovery at LBA 0x18000, backup at 0x28000,
and rootfs at 0x38000. I did not infer unrecorded exact LBAs or exact usable
media capacity from your nominal 32 GB specification.
Evidence: [USB layout checks](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/usb-test-flash.sh#L20).

### Root filesystem and persistence

- Root is read-only squashfs through dm-verity, configured by the kernel's
  forced built-in command line; there is no required early initramfs.
- There is **no writable overlay over the root**, despite the inherited
  kernel configuration containing OverlayFS capability.
- Existing userdata mounts at `/run/userdata`; its `securekvm` subdirectory
  bind-mounts at `/data`, with `nosuid,nodev,noexec`.
- `/data/skvmd` holds application credentials, TLS keys, audit state, and
  uploads; other `/data` files hold network, SSH, time, and device settings.
- `/tmp` and `/run` are each capped at 16 MiB. Ordinary logs are volatile
  through the Buildroot `/var/log` arrangement; the application's audit
  log is separately persistent. Media mounts at `/run/vmedia`.

Evidence: [verity root command line](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/kernel-build.sh#L44),
[persistence mount](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/etc/init.d/S01data#L12),
[fstab](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/etc/fstab#L1),
[persistent audit handling](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/audit/audit.go#L69).

### Boot and update diagram

```mermaid
flowchart TD
    ROM["Rockchip boot ROM"]
    LOADER["Retained factory idblock / DDR / SPL"]
    EL3["Retained TF-A/ATF stage (documented; exact artifacts unknown)"]
    UB["Retained GL U-Boot"]
    CHOOSE{"Boot selection"}
    A["boot: slot-A FIT + DTB + resource"]
    B["recovery: slot-B FIT + DTB + resource"]
    KA["Kernel A: forced root + verity hash"]
    KB["Kernel B: forced root + verity hash"]
    RA["rootfs / p6 -> dm-verity -> squashfs"]
    RB["backup / p5 -> dm-verity -> squashfs"]
    INIT["BusyBox init + watchdog + mount /data"]
    SERVICE["skvmd privd + unprivileged serve"]
    UP["Owner uploads signed .skvm"]
    VERIFY["Privileged signature, board, rollback, payload checks"]
    STAGE["Write/verify B; stage boot-a + state on /data"]
    TRIAL["One-shot recovery reboot into B"]
    HEALTH{"Version + verity + HTTPS + IP + stable processes?"}
    SWITCH["Set persistent misc boot-recovery"]
    COPY["Copy/verify new root + kernel into A"]
    DONE["Clear update state/switch; reboot A"]
    FAIL["Discard trial; reboot unchanged A"]

    ROM --> LOADER --> EL3 --> UB --> CHOOSE
    CHOOSE -->|"normal default"| A --> KA --> RA --> INIT
    CHOOSE -->|"one-shot recovery OR persistent misc switch"| B --> KB --> RB --> INIT
    INIT --> SERVICE
    SERVICE --> UP --> VERIFY --> STAGE --> TRIAL --> HEALTH
    HEALTH -->|"no"| FAIL
    HEALTH -->|"yes"| SWITCH --> COPY --> DONE
    SWITCH -. "power loss during copy returns to B" .-> CHOOSE
    RA -. "detected corruption: one recovery reboot" .-> B
```

The diagram's boot-stage names are the documented architecture, not a
claim that every factory payload was extracted and identified.
Evidence: [boot layers](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L34),
[update state machine](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/usr/sbin/skvm-update#L83).

### Upgrade behavior and important qualifications

The root helper verifies a signed bundle; payloads are hash-checked while
written and read back. Slot A is left running while B and the staged A
kernel are prepared. A one-shot recovery reboot starts B. B has up to
three minutes to demonstrate the expected version, verity root, two
application processes, HTTPS listener, and IPv4 address, followed by
30 seconds with unchanged process IDs.

If B fails, normal boot returns to A. If it passes, B writes a persistent
`boot-recovery` command at offset 16 KiB in `misc`, copies the new root and
kernel to A, verifies them, clears the switch, and reboots. An interrupted
promotion can resume from B.

Evidence: [bundle install](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/update/install.go#L29),
[trial checks](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/usr/sbin/skvm-update#L83),
[promotion](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/usr/sbin/skvm-update#L109).

Important consequences:

- **This is trial-then-mirror, not permanent new/old releases.** After
  promotion, A and B normally contain the new release. The previous good
  release is not retained as a third rescue image.
- **Health checks do not prove KVM functionality.** Broken HDMI, HID,
  audio, virtual media, wrong network reachability beyond obtaining an
  address, or a delayed application regression can pass.
- **Shared `/data` is not rolled back with the OS.** No general
  application-state snapshot/transaction mechanism is shown.
- **A/B is not a general boot-success fallback.** U-Boot has no project-used
  boot counter here. A damaged A kernel, failure before verity can run, or
  certain unrelated faults can repeatedly boot A without choosing B.
- Project-reported power-loss tests include a simulated half-written
  boot partition and a cut during trial; they are not an exhaustive
  physical power-interruption matrix.

Evidence: [promotion copy](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/usr/sbin/skvm-update#L113),
[shared persistence](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L481),
[reported tests](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L538),
[fallback limit](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L603).

### Reset behavior

Holding reset for ten seconds or requesting the authenticated settings
reset deletes SecureKVM settings and reopens first-run setup after reboot.
Audit logs and virtual media survive. The LT6911C's previously programmed
EDID also survives until changed again.

This is **settings reset**, not secure erasure, rootfs reinstallation, GPT
repair, removal of every stock file, or restoration of all chip firmware.

Evidence: [reset implementation](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/settings/reset.go#L21),
[documented reset details](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L416).

## 4. Kernel and platform sustainability

### Kernel lineage and divergence

The built kernel is labeled **6.1.193**, based on
`rockchip-linux/kernel` commit
`77168c8d5ab82399f65a80e9f807b50ba37cf483` from develop-6.1,
whose recorded base version is 6.1.172. It is a **Rockchip BSP fork with
project changes**, not mainline Linux and not simply GL's 6.1.141 binary
kernel.

Evidence: [pins](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/sources.lock#L3),
[stable merge description](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/stable/README.md#L1).

Visible additional patching consists of:

1. One compressed upstream-stable merge diff.
2. Five local patch files:
   - rkcif REQBUFS-before-format crash fix;
   - LT6911C capture/cold-lock fixes, derived from macpit;
   - dm-verity reboot-command parameter;
   - RM4PE driver build integration;
   - LT6911C EDID writing.
3. Copied project drivers, board DT sources, defconfig, and config
   fragments. RM4PE-only driver integration is present in the shared
   prepared tree even when not selected for RM1PE.

Evidence: [patch application order](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/kernel-prepare.sh#L26),
[patch directory](https://github.com/MJWaters1985/securekvm/tree/93d190dbd0630941707978bb0807251d1a338be1/kernel/patches),
[driver copying](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/kernel-prepare.sh#L40).

**The total divergence from upstream is not "five patches."** Those sit
on the entire Rockchip fork. A source-vs-upstream commit/diff inventory is
not published, and this review did not construct one. The exact count of
vendor-only commits or upstream-equivalent patches therefore remains
unknown.

The stable merge documents conflicts in **37 files**, including manually
merged USB, DMA-heap, memory-management, network, and power-domain code.
Some upstream changes were explicitly omitted because the project deemed
them irrelevant to selected hardware or already handled differently by
the BSP. Consequently, a 6.1.193 version string is not proof of an
unmodified upstream 6.1.193 codebase or inclusion of every upstream fix.

Evidence: [merge resolutions and omissions](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/stable/README.md#L21).

### Updating it

- **Further 6.1 stable updates:** feasible, but already demonstrably
  manual integration work. Someone must review conflicts and omitted
  fixes, rebuild both kernels, and run board regression tests.
- **New Rockchip BSP release:** requires rechecking driver behavior,
  patches, DT bindings, hardening dependencies, and MPP compatibility.
- **New upstream major/LTS kernel:** a significant port, not a version
  bump. The project itself says Rockchip develop-6.12 had no RV1126B
  support when assessed and treats mainline support and V4L2 M2M encoding
  as future phases. I did not independently verify every current
  upstream branch's support status.

Evidence: [kernel plan](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L72),
[future backend/board work](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L628).

### What is better than stock's kernel position?

The in-tree GPL `mpp_service`/RKVENC2 path and source-built MPP eliminate
the stock binary-module vermagic dependency. That is a major practical
improvement: a new kernel no longer has to preserve compatibility with
stock `kmpp.ko`. The maintainer reports approximately 58 fps 1080p H.264
on RM1PE with that path.

Evidence: [selected encoder](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/rm1pe.config#L1),
[reported encoder validation](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L189).

### Separate maintainability assessment

**Kernel/platform: low-to-moderate, approximately 3/10 for a five-year
small-community commitment today.** Source exists, but SoC integration,
capture, power/clock/IOMMU, and encoder support remain BSP-specialized,
with real stable-merge conflicts and no completed mainline migration.

**Userland/application/build integration: approximately 6/10.** Buildroot,
Go, Pion, standard Linux device interfaces, and a small source tree are
more approachable. But someone must still own all security triage,
custom application bugs, updates, and hardware testing.

These are judgments based on the cited architecture, not statements that
the BSP is impossible to maintain. There is no evidenced support promise
covering your entire five-plus-year horizon.

## 5. Hardware support assessment

This table identifies the implementation actually selected, rather than
equating a standard Linux API with proven mainline board support.

| Component | Support assessment and origin | Exact evidence |
|---|---|---|
| RV1126B-P SoC | Explicit target; Rockchip BSP SoC integration plus GL-derived/project board description. Complete mainline operation is not demonstrated. | [board DTS](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/dts/rv1126bp-gl-rm1-poe.dts#L6), [kernel pin](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/sources.lock#L3) |
| eMMC | Enabled non-removable 8-bit HS200 device; Linux MMC/DW-MMC core with Rockchip platform support and board tuning. No proprietary Linux eMMC driver selected by these files. Cold-boot/recovery qualification remains device testing. | [eMMC node](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/dts/rv1126bp-gl-rm1-poe.dts#L238), [MMC config](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/rm1pe_defconfig#L278) |
| Gigabit Ethernet | RGMII GMAC/MDIO with reset/delay configuration; stmmac plus Rockchip integration. A gigabit-compatible interface description is not an iperf throughput result. | [GMAC node](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/dts/rv1126bp-gl-rm1-poe.dts#L249), [network driver config](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/rm1pe_defconfig#L146) |
| PoE | The PoE SKU is explicitly targeted. No separate PoE-management driver or tested PSE/power-budget matrix is evidenced. Likely board-level power delivery is an inference, not proof of all PoE functions. | [supported targets](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/README.md#L4), [board power description](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/dts/rv1126bp-gl-rm1-poe.dts#L46) |
| USB gadget | Linux DWC3/configfs/HID/mass-storage mechanisms with Rockchip PHY/platform configuration and project Go control. High-speed USB is selected; host ports are deliberately disabled on RM1PE. | [USB controller](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/dts/rv1126bp-gl-rm1-poe.dts#L368), [gadget setup](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/hid/hid.go#L61), [host disable](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/dts/rv1126bp-gl-rm1-poe.dtsi#L562) |
| HDMI capture | LT6911C -> CSI-2/D-PHY -> Rockchip rkcif/ISP path. Public vendor/community/project kernel code, standard V4L2 userspace, but existing opaque bridge firmware remains. Not a demonstrated all-mainline capture path. | [capture wiring](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/dts/rv1126bp-gl-rm1-poe-cam.dtsi#L78), [LT patch](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/patches/0002-lt6911c-hdmi-capture-and-cold-lock.patch#L1), [capture code](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/media/media.c#L73) |
| Video encoding | Rockchip in-tree GPL RKVENC2/MPP service, source-built Apache/MIT MPP userspace, project C/cgo glue. No stock binary modules required. A mainline V4L2-M2M backend is future work. | [kernel options](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/rm1pe.config#L9), [MPP package](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/package/rockchip-mpp/rockchip-mpp.mk#L8), [encoder setup](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/media/media.c#L206) |
| GPIO | Standard Linux GPIO character API over BSP pinctrl/GPIO; project reset/LED mapping. RM1PE button gpio5:28, LEDs gpio5:26/27. General GPIO/ATX automation is not thereby supported. | [board map](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/settings/board.go#L11), [hardware interface description](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L50) |
| UART | 8250/DW support and Rockchip FIQ debugger console; BusyBox password-protected getty. Physical debug UART access remains a soldering/pad-identification task. | [serial config](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/rm1pe_defconfig#L161), [FIQ console](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/dts/rv1126bp-gl-rm1-poe.dtsi#L478), [getty](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/etc/inittab#L15) |
| Recovery/MaskROM | SoC ROM/vendor loader capability, not a Linux driver. Generic project wrappers exist, but forcing entry and selecting a working loader on RM1PE are unresolved/untested. | [recovery limitation](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/RECOVERY.md#L78), [USB wrapper](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/usb-restore.sh#L8) |

Project-reported operation on one RM1PE is useful compatibility evidence,
but not a qualification of your exact chip/PCB/eMMC/PHY/bridge-firmware
revision. Your RAM/storage capacities do not remove those dependencies.

## 6. Security review

### High-confidence findings

The following are source-traced findings, not claims of successful
exploitation on hardware. Both apply to the examined v0.1.0 and HEAD.

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | 🟠 HIGH | [server.go](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/server.go#L389) | 389 | Existing WebRTC KVM sessions survive HTTP-session logout, expiry, or revocation | 9/10 |
| 2 | 🟠 HIGH | [privd.go](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/privd.go#L232) | 232 | Code execution as the web-service UID can authorize a key and enable persistent root SSH through privileged RPCs | 9/10 |

**1. Session revocation does not revoke live KVM control.** WebRTC peers
are associated with addresses rather than the authenticated session
identity. Deleting/expiring an HTTP session does not close its existing
media/data channels. An attacker who obtained a valid session and
established WebRTC can therefore retain video/audio and keyboard/mouse
access after password rotation or logout. This is especially important
for an out-of-band management appliance.

Evidence: [negotiation](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/server.go#L382),
[peer/control association](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/stream/hub.go#L290),
[session deletion](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/auth/auth.go#L305),
[logout](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/server.go#L361).
Remediation: bind peers to authentication sessions and close/release their
media/HID state on revocation and expiry, enforced server-side.

**2. The web/root split is not a strong root-compromise boundary.** The
root helper authenticates the connecting UID, but that UID can request
SSH key addition, authentication-policy changes, and SSH enablement.
Owner password/TOTP checks occur in the web process rather than an
independently trusted authorization boundary. Compromising that process
can therefore lead to persistent device-root access. This is a
post-compromise escalation path, **not an identified unauthenticated
remote-code-execution vulnerability**.

Evidence: [IPC peer check](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/priv/server.go#L65),
[SSH RPCs](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/privd.go#L215),
[key storage/application](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/settings/ssh.go#L286),
[web-layer reauthentication](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/server.go#L893).
Remediation requires root-controlled authorization or an independent
physical/owner approval boundary; merely moving a password comparison
does not suffice while authoritative credential files are web-UID-owned.

### Default network surface

| Mechanism | Source-defined default |
|---|---|
| HTTPS | `skvmd` on TCP 443, not restricted to a particular listen address |
| WebRTC | UDP 8443, IPv4/IPv6; socket created when negotiation needs it |
| HTTP | Firewall permits TCP 80, but redirect listener is off by default; no intended HTTP login |
| SSH | Off in release images; TCP 22 opened when enabled; key-only unless owner deliberately enables password login |
| Chrony | Client-only; no NTP server or UDP command port |
| DHCP | Client traffic for initial IPv4 configuration |
| Privileged helper | Local Unix socket, root:skvm permissions; not a TCP service |

Evidence: [service defaults](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/main.go#L81),
[WebRTC sockets](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/stream/hub.go#L179),
[redirect control](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/redirect/redirect.go#L31),
[SSH release policy](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/post-build.sh#L60),
[chrony](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/etc/chrony.conf#L8),
[IPC socket](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/priv/server.go#L27).

The nftables policy is default-drop input/output/forward, with exceptions
for management/media, DHCP, DNS, NTP/NTS, established traffic, loopback,
and selected ICMP/ICMPv6. Outbound exceptions are port/protocol rules, not
per-process or per-destination allowlists. In particular, UDP source port
8443 can send to arbitrary destinations, rather than only established
WebRTC peers. Firewall-load failure prints an error but does not stop boot.

Evidence: [nftables](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/etc/nftables.conf#L3),
[firewall init](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/etc/init.d/S30firewall#L1).

### Remote access, cloud, telemetry

There is no identified vendor management agent, remote shell relay, or
configured cloud/STUN/TURN service in the replacement architecture.
The UI uses local assets. The intended remote-access mechanism is an
owner-operated external VPN/firewall.

The build blacklist is helpful but does not prove that no arbitrary
renamed code could communicate externally. Default external time
connections are intentional. The documentation's literal statement that
there are no outbound TLS clients overlooks NTS key exchange.

Evidence: [ICE-lite/no external servers](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/stream/hub.go#L195),
[local UI assets](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/web/index.html#L7),
[blacklist limits](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/check-forbidden.sh#L9),
[time sources](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/etc/securekvm/ntp-default.sources#L1),
[TLS wording](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L446).

### Authentication and secrets

- No default web password. First-run ownership is open for 15 minutes
  after each boot while unprovisioned. A reachable untrusted LAN client
  can claim it first; physical presence is not required.
- Single administrator; bcrypt cost 12; new passwords 12-72 bytes;
  per-address and global login throttling.
- Random 32-byte session tokens; 30-minute idle and 12-hour absolute
  limits; Secure/HttpOnly/SameSite=Strict cookies. These HTTP controls do
  not fix finding 1.
- Optional six-digit, 30-second TOTP. Replay state is memory-resident.
  Its clock-readiness guard is a date floor, not proof of Chrony sync.
- TLS starts with an on-device self-signed P-256 certificate, with
  owner certificate/CSR support. Initial certificate-warning acceptance
  is not independent protection against first-contact impersonation.
- Password hashes, TOTP secret, and TLS private keys live on ordinary
  persistent storage, not encrypted or hardware-sealed storage.
  Application secret files are mode 0600 under a skvm-owned directory.
  Root has a separately configured SHA-512-crypt password.
- Local rotated audit files are useful operational evidence, not a
  tamper-proof log against their owning service UID.

Evidence: [auth policy](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/auth/auth.go#L27),
[first run](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/auth/auth.go#L100),
[session implementation](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/auth/auth.go#L336),
[cookie](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/server.go#L321),
[TOTP](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/auth/totp.go#L21),
[TLS](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/certs/certs.go#L83),
[storage ownership](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/etc/init.d/S01data#L26),
[root password hashing](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/settings/sha512crypt.go#L17),
[audit rotation](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/audit/audit.go#L69).

### Update and boot trust

The bundle verifier enforces expected members, size bounds, strict
manifest/board fields, code-signing certificate validation, local signer
revocation fingerprints, ECDSA P-384/SHA-384 signatures, and SHA-256
payload hashes. The helper independently verifies the uploaded bundle.
I independently verified the published RM1PE bundle as described above.

Evidence: [bundle verifier](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/update/bundle.go#L109),
[certificate validation](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/update/bundle.go#L171),
[helper verification](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/privd.go#L371).

Limitations:

- Rollback protection compares the manifest index with the running
  image's index, not an OTP monotonic counter. Current index is 0.
  Equal-index older versions can be accepted; root CLI can override
  downgrade refusal.
- Revocation data comes with installed images; no live revocation feed
  or instantaneous fleet-wide signer revocation is provided.
- Certificate time policy uses wall time or the release file's timestamp,
  whichever is later, not trusted monotonic time.
- FIT has hashes but no signature section; kernel+verity can be replaced
  together by someone able to rewrite raw storage. No measured-boot
  attestation is implemented.
- Factory U-Boot matching is not a clean-room trust establishment:
  checks execute under stock root, and the first-stage loader is retained
  without a known batch-specific hash.
- HEAD's installer verifies signed bundles on the host. Published
  v0.1.0's installer predates that improvement and accepts its release
  directory via checksum verification only. Downloaded checksums alone
  do not independently authenticate a maliciously replaced download.

Evidence: [rollback policy](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/update/bundle.go#L245),
[index](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/keys/rollback-index#L1),
[root CLI policy](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/updatecmd.go#L45),
[time policy](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/updatecmd.go#L128),
[FIT](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/build-fit.sh#L43),
[stock trust checks](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/install.sh#L223),
[v0.1.0 distinction](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/README.md#L100).

### Hardening: real strengths and limits

Substantial kernel hardening is explicitly configured and checked during
build: no modules, no raw physical-memory interfaces, lockdown, Yama,
Landlock/seccomp, strong stack protection, FORTIFY, hardened allocation,
STACKLEAK, KPTI/software PAN, and removal of BPF syscall, user namespaces,
compat, io_uring, and other unneeded interfaces.

The web process drops privileges and enables no-new-privileges,
Landlock, and a thread-synchronized seccomp denylist. The privileged helper
still has broad hardware/account/update capabilities. Full Landlock
coverage across the multithreaded Go runtime was not demonstrated by this
review and should be tested. KASLR is configured, but the project notes
the retained bootloader does not supply the seed needed to activate it.

Evidence: [kernel hardening](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/hardening.config#L1),
[build checks](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/kernel-build.sh#L73),
[privilege drop](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/main.go#L97),
[sandbox implementation](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/sandbox/sandbox.go#L34),
[KASLR limitation](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L96).

The actual published expanded Buildroot configuration enables
PIE, strong SSP, full RELRO, and FORTIFY level 1. That is better evidence
than inferring defaults from the short defconfig. It does not establish
every final ELF property, especially for the separately built Go/cgo
application; those binaries were not inspected here.

Evidence: [published expanded configuration, lines 393-407](https://github.com/MJWaters1985/securekvm/releases/download/v0.1.0/securekvm-v0.1.0-source.tar),
[separate application flags](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/build-skvmd.sh#L21).

The GL-derived base defconfig also disables several Cortex-A53 errata
options and Spectre-BHB mitigation. Actual relevance depends on silicon
revision and platform conditions, not just option names. Your MIDR and
conditions were not collected; this is a hardware/security validation
question, not a confirmed exploitable vulnerability.

Evidence: [base errata selections](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/rm1pe_defconfig#L23),
[BHB selection](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/rm1pe_defconfig#L62),
[upstream applicability registry](https://docs.kernel.org/6.1/arm64/silicon-errata.html).

### Stronger or weaker than stock?

**Source-supported architectural advantages:** fewer selected services,
no vendor management relay, optional SSH, authenticated updates,
read-only verified root, no binary media modules, and explicit hardening.

**Reasons not to declare categorical superiority:** the new KVM server
and custom updater are young; two authorization/revocation issues were
found; recovery assurance is incomplete; stock firmware was not
independently examined. Vendor incident/CVE claims in the documentation
are project statements, not independently verified conclusions of this
review.

Evidence for the project's stock comparison:
[excluded stock components](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L329).
The actual replacement behavior is supported by the implementation
citations throughout this section.

## 7. Recovery and brick risk

### Recoverability by failure type

| Failure | Expected path | Confidence today |
|---|---|---|
| Trial update fails before promotion | One-shot B boot falls back to existing A; watchdog handles a hang | Moderate-to-good architecture; project-reported hardware tests |
| Power interruption during updater's A promotion | Persistent misc switch starts B and resumes copy | Moderate; project reports a simulated half-written A test |
| A rootfs block corruption after kernel starts | dm-verity requests one B boot; reinstall needed for lasting repair | Moderate; A-side behavior not fully destructive-tested |
| Forgotten password/TOTP | Physical reset; or configured root access | Good source evidence, physical behavior still to verify on your unit |
| Broken A FIT/kernel or failure before verity | No general automatic boot-counter failover; UART/U-Boot intervention | Low-to-moderate; published manual sequence untested |
| Both slots unusable | Proven UART repair capabilities or Loader/MaskROM/eMMC recovery required | Low; loader entry and exact loader unresolved |
| Damaged loader/GPT/eMMC | ROM/external programming/repair beyond normal updater | Low; no complete board-specific factory restoration recipe |

Evidence: [update state machine](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/usr/sbin/skvm-update#L145),
[reported tests](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L538),
[recovery guide](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/RECOVERY.md#L12).

### UART and USB realities

The documented RM1PE debug UART is UART2, **1,500,000 baud, 8N1, 3.3 V**,
with hardware flow control disabled. The RX pad is small and reportedly
requires soldering. Pad locations are not documented by this repository
as a verified board photograph/pinout. Ordinary serial root login also
requires a root password to have been configured; an unset password does
not magically provide a rescue shell. Interrupting U-Boot is a separate
physical recovery path.

Evidence: [UART requirements](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/RECOVERY.md#L45),
[serial login](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/etc/inittab#L15).

The proposed U-Boot repair copies B's recovery FIT onto A's boot partition,
then reinstalls A over the network. The guide explicitly labels that
manual operation untested. It should not be treated as a guaranteed
procedure until exercised on a spare of the same revision.

Evidence: [manual procedure](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/RECOVERY.md#L54).

`usb-restore.sh` and `usb-test-flash.sh` call `rkdeveloptool`, read GPT
information, write selected sectors, and verify readback. But the mere
existence of wrappers does not solve:

- how to force MaskROM/Loader entry with the intact factory boot chain;
- which eMMC pad/line is safe and effective on this PCB revision;
- which USB loader initializes this SoC/DRAM/eMMC;
- whether the USB port/cable exposes the required ROM interface;
- unreliable loader-mode reads, which another script reports as returning
  0xCC for some transfer sizes.

Evidence: [USB recovery gaps](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/RECOVERY.md#L78),
[USB wrapper requirements](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/usb-restore.sh#L16),
[reported read unreliability](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/ssh-test-flash.sh#L17).

**Do not rely on vendor web failsafe or easy reset-button USB recovery.**
The project says web failsafe does not work on this board and forced
MaskROM has not been worked out. Do not experiment with OTP secure boot:
it is unsupported and irreversible.

Evidence: [failsafe/MaskROM warning](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/RECOVERY.md#L78),
[secure-boot warning](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/RECOVERY.md#L86).

### Backup and first-install risks

`install.sh --full-backup` copies named partitions, **not the full raw
eMMC address space**. It excludes media and does not include the raw
pre-partition loader/GPT or establish backups of eMMC hardware boot areas.
`backup-device.sh` is even narrower: boot and backup only.
Conversely, `usb-restore.sh` expects a **whole-eMMC image**, not the
installer's partition-directory backup. These formats are not
interchangeable.

Evidence: [installer backup loop](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/install.sh#L261),
[limited helper](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/backup-device.sh#L10),
[whole-image USB restore](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/usb-restore.sh#L2).

Initial installation is not identical to the protected steady-state
updater. It rewrites the default `boot` partition first with B's FIT and
later with A's FIT. Readback detects failed writes after the fact, but a
power cut in the middle of either non-atomic raw boot write can leave
normal boot unusable before a persistent recovery switch protects it.
This is a reason for UART preparation and stable power, not a claim that
the installer routinely bricks devices.

Evidence: [initial boot writes](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/install.sh#L380),
[generic raw write](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/install.sh#L279),
[protected updater promotion](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/usr/sbin/skvm-update#L109).

**Overall:** reasonably recoverable software architecture when one
working Linux slot is reachable; insufficient evidence for dependable
hands-off unbricking when normal A boot is broken. Before adopting this
as your sole remote-management path, obtain and prove UART access,
archive vendor images and identity data, and establish a genuinely
complete recovery backup/procedure.

## 8. General-purpose Linux suitability

### Your desired applications

| Goal | Practical assessment |
|---|---|
| Asterisk | Not in the selected image or deployment design. Would require adding its build/dependencies/configuration/init/firewall policy and managing persistent state. USB audio/host assumptions must be checked because unused host paths are deliberately disabled. |
| WireGuard | The inherited kernel config explicitly enables WireGuard and TUN. However, the selected image does not include the necessary general deployment/configuration workflow or WireGuard tools, and the egress firewall needs intentional changes. It is technically plausible, not ready-made. |
| Tailscale | Direct conflict with project policy. Its normal filenames are rejected by the build's forbidden-component check; cloud/mesh additions are explicitly not accepted. A private fork would be required. |
| Nginx | Not included; `skvmd` serves HTTPS directly on 443. Adding nginx requires a deliberate port/proxy/headers/update architecture change, not simply starting an extra daemon. |
| Python services/pip | Stock Python 3.12.5 and pip 24.2 are not preserved. Neither is present in the published runtime inventory. They would need to be added and maintained in your image. |
| Custom applications | Feasible through a private Buildroot external package/overlay and coherent whole-image updates. Not an ordinary writable-root package installation model. |

Evidence: [selected packages](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/configs/securekvm_rm1pe_defconfig#L34),
[actual runtime inventory](https://github.com/MJWaters1985/securekvm/releases/download/v0.1.0/rm1pe-v0.1.0.tar),
[WireGuard/TUN](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/rm1pe_defconfig#L144),
[policy](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L21),
[forbidden files](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/check-forbidden.sh#L9),
[direct HTTPS listener](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/main.go#L81).

### Package management and application deployment

There is no selected apt/dpkg, rpm/dnf, opkg, or comparable on-device
package/repository lifecycle. Buildroot produces an appliance filesystem.
The maintainable way to add applications is to add source packages,
users, init/configuration, storage policy, and tests, then rebuild and
sign an entire coherent image.

Evidence: [board defconfig](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/configs/securekvm_rm1pe_defconfig#L1),
[external package integration](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/external.mk#L1),
[whole-image build](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/build-image.sh#L41).

Persistent application executables are not intended to run from `/data`,
which is noexec; a script interpreter could still read scripts if you
added one, so noexec should not be mistaken for a universal code-execution
ban. Bypassing the design ad hoc is not a sustainable package strategy.

The **32 MiB slot-B rootfs ceiling** is a more immediate growth limit than
the nominal 32 GB eMMC. Published rootfs plus verity is 11,796,480 bytes
(11.25 MiB); each FIT is 15,369,728 bytes. Larger application sets must be
measured against both boot/root limits. Repartitioning for a larger OS
would require coordinated changes to the installer, slot assumptions,
update/recovery paths, and possibly board boot expectations.

Evidence: [size checks](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/build-image.sh#L75),
[fixed root devices](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/kernel-build.sh#L27),
[installer layout checks](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/install.sh#L202),
and the verified published artifact sizes.

### Persistent storage and operations

The useful writable Unix settings area is within the **1 GiB userdata
partition**, shared with retained stock files unless removed. Most of the
remaining eMMC is mounted as exFAT/vfat virtual-media storage, not a normal
Unix application filesystem with per-file Unix ownership semantics.
Factory reset deletes additional `/data` application state unless its
preservation policy is deliberately extended.

Evidence: [partition checks](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/install.sh#L202),
[mount options](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/etc/init.d/S01data#L12),
[reset traversal](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/skvmd/settings/reset.go#L25).

You would own application CVE tracking, cross-builds, runtime users and
permissions, init supervision, resource budgets, firewall openings,
configuration migration, backups, monitoring, and regression testing.
There is no general application-state rollback/backup contract shown.
The updater's limited health predicate would need expansion for services
whose availability matters.

**Recommendation:** keep this device a minimal KVM appliance and put
telephony/VPN/general applications on a conventional Debian/Ubuntu
machine. If the goal is learning/maintaining an embedded Linux distro,
this is useful raw material; if the goal is reducing server maintenance
burden, it works against that goal.

## 9. Independence if GL.iNet disappears

| Area | What survives independently | What remains dependent or difficult |
|---|---|---|
| SecureKVM application/UI/auth/update code | Repository and vendored Go code can be forked and maintained | Custom security bugs and integration tests become community responsibility |
| Generic userland | Public Buildroot/libc/BusyBox/network/security packages | Need ongoing LTS migrations and CVE backports; no vendor package feed |
| Board files | GL-published RM1PE sources are already copied and licensed | Additional undocumented PCB revisions/peripheral initialization may require reverse engineering |
| Kernel/video | Existing Rockchip source and local fixes can be mirrored | Continuing SoC/media support, major kernel ports, and proprietary/undocumented hardware interfaces remain hard |
| Boot chain | Existing working devices continue to boot | Blank-eMMC provisioning, bootloader fixes, secure boot, and full source provenance are not solved |
| HDMI bridge | Existing firmware continues operating | No supplied source build to repair/replace that firmware if flash is corrupted or a flaw is found |
| Identity/storage layout | Factory MAC/data can be preserved in backups | Lost factory data or changed manufacturing layout is not automatically reconstructed |
| Stock restoration | Archived matching GL image or partition backups can restore changed OS partitions | Do not depend on GL's future download servers; images are not bundled into this repository |
| SecureKVM update signing | Owners can build images trusting their own root and sign their own bundles | Official signing-key custody is not community governance; owner key backup/rotation becomes your responsibility |

Evidence: [source archive](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/source-bundle.sh#L11),
[board provenance](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/sources.lock#L5),
[kernel dependencies](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L72),
[boot-chain work still needed](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/RECOVERY.md#L98),
[bridge flash layout](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/patches/0005-lt6911c-edid-write.patch#L18),
[stock restoration inputs](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/uninstall.sh#L11),
[owner update roots](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/post-build.sh#L94).

### Rockchip SDK and abandoned-fork questions

This is **not** a requirement to retain GL's entire Buildroot SDK or a
binary Rockchip camera SDK: generic userland is built with upstream
Buildroot, and encoding uses open MPP and an open BSP driver.
But the kernel/SoC/media ABI is still a Rockchip BSP dependency.

The macpit work is carried as local patches rather than fetched as a live
build dependency, so disappearance of that repository would not erase
those incorporated fixes. The same applies to the copied GL board files.
I found no basis to label any specific required fork "abandoned" from
this snapshot alone. The real risk is that future fixes/ports may stop,
not that the present pins inherently require a live third-party fork.

Evidence: [source pins](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/sources.lock#L3),
[carried macpit patch](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/patches/0002-lt6911c-hdmi-capture-and-cold-lock.patch#L4),
[MPP build](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/package/rockchip-mpp/rockchip-mpp.mk#L8).

A small community could realistically maintain the Go/UI/configuration,
package refreshes, signing, and routine stable-branch integration with
adequate hardware tests. Mainlining RV1126B video/power/clock support,
building a trustworthy replacement loader, and replacing bridge firmware
are a substantially different workload and should not be assumed solved
by having source for the application.

## 10. Bus factor and project health

### Observed snapshot

Live GitHub metadata and local main-branch history at review time showed:

- Repository created **2026-11-29**.
- **41 commits**, authored by one observed contributor, across
  November 29 through December 4.
- One public release, **v0.1.0**, published December 5 UTC.
- No observed pull requests or issues; one star and no forks at the
  moment queried.
- Successful current fast-check CI, not a public full firmware build.

These are metadata observations, not proof of the formal number of
maintainers or private testers. Contributor bus factor is approximately
**one on available evidence**. Stars and an empty issue tracker are not
reliability evidence.

Sources:
[commit history](https://github.com/MJWaters1985/securekvm/commits/main),
[contributors API](https://api.github.com/repos/MJWaters1985/securekvm/contributors),
[repository metadata](https://api.github.com/repos/MJWaters1985/securekvm),
[release](https://github.com/MJWaters1985/securekvm/releases/tag/v0.1.0),
[issues](https://github.com/MJWaters1985/securekvm/issues),
[pull requests](https://github.com/MJWaters1985/securekvm/pulls).

### Positive signals

- Unusually explicit architecture and recovery limitations, including
  unsupported features and untested rescue steps.
- Actual public images and a substantial corresponding-source archive,
  not merely a README and an aspirational build script.
- Source pins, license collection, SPDX inventory, signed bundles,
  hardware-backed signing workflow, and release/development separation.
- Reported install/update tests on both target boards and RM1PE
  uninstall/reinstall testing.
- The release checklist explicitly calls for board smoke tests and
  refreshing kernel, Buildroot, and Go.
- The security policy specifies private reporting, a reply within one
  week, and security fixes for the latest release only. This is a useful
  stated response policy, not a guaranteed fix deadline or five-year
  maintenance commitment.

Evidence: [recovery documentation](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/RECOVERY.md#L1),
[source publication](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/RELEASING.md#L83),
[release requirements](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/RELEASING.md#L7),
[reported install tests](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L658),
[signing custody description](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/keys/README.md#L26),
[security policy](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/SECURITY.md#L7).

### Negative signals / missing guarantees

- A roughly week-old repository and days-old first release provide
  essentially no longitudinal evidence for five-year maintenance.
- No multi-maintainer governance, succession, independent release
  builders, or documented guaranteed support horizon was evidenced.
- CI excludes the root application package, media, and stream packages
  from the Go vet/test set because they need target C libraries.
  It does not build either complete board image or exercise hardware.
- Full builds and releases are manually operated outside CI. No public
  hardware CI/power-loss harness, independent source-to-image attestation,
  or exhaustive boot/recovery qualification was evidenced.
- Two YubiKey signing keys are useful operational redundancy but do not
  establish two independent maintainers or a quorum.
- The actual source-release metadata omission weakens the strong
  reproducibility claim until corrected and independently exercised.

Evidence: [CI scope](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/.github/workflows/check.yml#L33),
[manual release procedure](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/RELEASING.md#L35),
[independent builder still missing](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/ARCHITECTURE.md#L694),
[source construction](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/scripts/source-bundle.sh#L37).

**Assessment:** impressive early engineering effort, insufficient evidence
of durable community maintenance. High activity during six days is not a
substitute for several release/security-response cycles.

## 11. What is missing versus a normal Debian/Ubuntu server?

| Capability | Current situation / work still needed |
|---|---|
| Package lifecycle | No on-device distro package manager, supported binary repositories, dependency resolution, or package-level security update stream |
| Security maintenance | Owner/maintainer must monitor upstreams, change pins/backport, build, test, sign, distribute, and install whole images; policy promises a reply within a week and latest-release fixes, not a guaranteed remediation deadline |
| Kernel maintenance | Custom Rockchip stable merges, board regression work, and eventually a new-LTS/mainline migration |
| Bootloader/firmware maintenance | No independently built loader/ATF/U-Boot or bridge-firmware source/update lifecycle |
| Normal writable Unix root | Read-only verity root; 32 MiB B-slot cap; no standard mutable `/usr`/`etc` package workflow |
| Application storage | 1 GiB userdata for settings; most eMMC treated as FAT-family virtual media; explicit persistent-data design needed for databases/services |
| Service management | BusyBox init/rc scripts and respawn for the two KVM processes, not the normal systemd unit/resource/dependency ecosystem |
| Container deployment | No supplied container runtime/image lifecycle; user namespaces and several kernel features are deliberately disabled. Feasibility would require a separate requirements review |
| Scheduling/admin tools | Cron and many account/storage/module applets deliberately removed |
| Monitoring/logging | Local status and audit UI, volatile ordinary logs, no evidenced standard remote-monitoring/central-log deployment; outbound policy would need coordinated exceptions |
| Configuration management | No fleet provisioning, declarative app deployment, general migration framework, or normal unattended upgrades |
| Backups/disaster recovery | No turnkey raw-device backup plus proven hardware unbrick procedure; settings/media/application backup policy must be built |
| General networking | Appliance-specific DHCP/static management and restrictive firewall; VPN/routing/telephony services require intentional additions |
| General peripheral support | Radios/host USB/unneeded gadget functions intentionally restricted; not a generic SBC peripheral configuration |
| Multiuser operations | Single web administrator plus optional root access; no complete server multiuser/RBAC administration model |

Evidence: [selected userland](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/configs/securekvm_rm1pe_defconfig#L1),
[init/service model](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/etc/inittab#L1),
[removed applets](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/busybox-release.fragment#L1),
[cron/network-server removals](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/busybox.fragment#L1),
[kernel restrictions](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/kernel/hardening.config#L103),
[storage](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/etc/init.d/S01data#L12),
[firewall](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/br2-external/board/common/rootfs-overlay/etc/nftables.conf#L3),
[backup/recovery](https://github.com/MJWaters1985/securekvm/blob/93d190dbd0630941707978bb0807251d1a338be1/docs/RECOVERY.md#L37).

These omissions are often sensible for a security appliance. They are
nonetheless real obstacles to treating this as a normal server.

## 12. Final recommendation and scores

### Strengths

- Explicit GL-RM1PE target and working source-level board integration.
- Genuine replacement kernel/application/userland, not dependence on a
  continuing GL cloud service.
- Open encoder path removes a major binary-module maintenance trap.
- Minimal, immutable OS architecture with substantial hardening,
  signed image updates, and a thoughtfully implemented trial/promotion
  mechanism.
- Public source artifacts and unusually candid limitations.

### Weaknesses and risks

- Two high-confidence security defects in live-session revocation and
  privileged account-control authorization.
- Retained opaque/unreproduced boot stages and bridge firmware; no full
  authenticated boot or attestation.
- BSP kernel integration burden, including selectively merged stable
  changes; no demonstrated major-kernel migration.
- Untested/incomplete last-resort UART/MaskROM recovery and no general
  boot-counter failover.
- Initial raw boot writes still create power-loss-sensitive windows.
- Single observed contributor, very small test sample, very short history.
- Appliance storage/deployment policy actively conflicts with your broad
  server and mesh-VPN goals.

### Important unknowns

- Your exact stock RK_VERSION, U-Boot/factory-loader identity, fuse state,
  PCB/peripheral variants, and chip revision.
- Complete vendor-kernel divergence from upstream and applicability of
  disabled CPU errata mitigations.
- Exact retained DDR/TF-A/TEE components and source correspondence.
- Independent-machine reproducibility and complete offline build closure.
- Final userspace ELF hardening and effective Landlock coverage on all Go
  threads.
- Actual PoE power-cycle behavior, Ethernet throughput/stability,
  thermal margin, eMMC wear, and long-duration media/HID reliability.
- A tested recipe to restore blank/corrupted eMMC on EVB V14.

The preceding sections provide the file evidence for these strengths,
limitations, and unknowns. Unknowns are not assumed failures.

### Hardware tests required before adoption

1. Confirm model, exact stock RK_VERSION, GPT, U-Boot hash, and board/chip
   revisions without bypassing installer checks.
2. Establish documented UART pads, voltage, reliable receive/transmit, and
   the ability to interrupt U-Boot on a spare unit.
3. Preserve vendor firmware, factory identity, raw loader/GPT information,
   and a verified recovery backup. Prove which backup format restores
   which region.
4. Exercise one-shot B boots and return-to-stock before replacing A.
5. Run signed update success/failure tests, realistic power interruptions
   during staging/promotion/first installation, and broken-A recovery on
   expendable hardware.
6. Verify HDMI modes/hotplug/EDID, long-running encoding/audio,
   BIOS/UEFI HID, virtual media, and host re-enumeration with your actual
   managed computers.
7. Test PoE cold starts, PSE resets, DHCP/static transitions, certificate
   renewal, clock bootstrap, reset behavior, and network isolation.
8. Validate security fixes, including termination of existing media/HID
   sessions after revocation and prevention of unapproved root-account
   changes from a compromised web-service context.
9. Complete a clean rebuild on another x86-64 Linux builder and compare
   images/SBOM; also test rebuilding from the published source archive
   with all required metadata and cached sources.
10. Demonstrate monitoring, configuration backup/restore, key rotation,
    and an upgrade to a subsequent patched kernel/Buildroot release.

Do not perform destructive power-loss, raw-flash, pad-shorting, or fuse
experiments on the only unit providing remote access to important systems.

### Scores

Scale: 1 = unsuitable/unsupported; 10 = mature, independently evidenced
confidence. These assess the present project for the stated use case,
not the theoretical maximum capability of the SoC.

| Category | Score | Reason |
|---|---:|---|
| Security | **5/10** | Strong minimization/integrity design, but two high-confidence defects and an unauthenticated retained boot chain |
| Auditability | **7/10** | Much of the running Linux stack is public and inspectable; boot/peripheral firmware and complete build provenance remain gaps |
| Maintainability | **4/10** | Reasonable generic userland, difficult BSP/boot boundaries, manual end-to-end maintenance |
| Recovery confidence | **4/10** | Good update-specific design; incomplete proof for broken default boot, both slots, or raw-device failure |
| Hardware support | **7/10** | Explicit RM1PE implementation with reported working KVM functions; only one reported unit, not your complete qualification matrix |
| Long-term sustainability | **3/10** | One observed contributor and days of release history; no demonstrated five-year kernel/community plan |
| Suitability as a stock GL.iNet firmware replacement | **6/10** | Promising for an isolated, deliberately minimal KVM appliance after fixes/testing; not a drop-in feature-complete or fully independent firmware |

For your separate goal of a normal general-purpose Debian/Ubuntu-like
server, I would rate suitability **2/10 without substantial redesign**.

### Adoption decision

**Proceed with a reversible lab evaluation, not a five-year production
commitment.** Gate adoption on fixing the two reported security findings,
independently reproducing an image, proving your board's UART/unbrick
path, and demonstrating at least one subsequent security-maintenance
cycle. Keep remote access on an external VPN/router and keep unrelated
applications off the KVM.

If your principal goal is independence from GL's running userland and
cloud, this repository materially advances it. If your principal goal is
independence from all vendor platform code and ordinary server-style
maintenance for years, it does not yet deliver that outcome.
