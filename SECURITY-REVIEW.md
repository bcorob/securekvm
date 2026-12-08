# Security review summary

Review date: 2026-12-08 UTC.

Reviewed revision: `93d190dbd0630941707978bb0807251d1a338be1`.
Published release also considered: `v0.1.0`
(`1b1b696d073db94fd4cbb963878b1da838cfb019`).

This is a read-only source review supporting an architectural assessment
of SecureKVM on GL-RM1PE. Findings below are not claims of successful
hardware exploitation. No fixes are included in this document.

Consistent with the [security policy](SECURITY.md), coordinate disclosure
privately before publishing unresolved findings. Committing this summary
locally does not submit a vulnerability report or publish an advisory.

## Confirmed source-level findings

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | 🟠 HIGH | [skvmd/server.go](skvmd/server.go#L389) | 389 | Live WebRTC KVM access survives session logout, expiry, or revocation | 9/10 |
| 2 | 🟠 HIGH | [skvmd/privd.go](skvmd/privd.go#L232) | 232 | Compromised web-service UID can authorize persistent root SSH through privileged RPCs | 9/10 |

Both findings apply to the reviewed HEAD and v0.1.0.

### 1. Revoked sessions retain live KVM access

**Prerequisite:** an attacker has a valid or stolen authenticated session
and establishes a WebRTC connection before it is revoked or expires.

**Impact:** existing video/audio and keyboard/mouse access can continue
after logout, session expiration, or password rotation. Revoking the HTTP
session therefore does not reliably terminate an intruder's existing KVM
control.

Evidence:

- [WebRTC negotiation](skvmd/server.go#L382) passes the client address,
  rather than an authenticated session identity, to the streaming layer.
- [Peer/control association](skvmd/stream/hub.go#L290) stores peers by
  address, and [HID callbacks](skvmd/stream/hub.go#L344) do not independently
  reauthorize the originating session.
- [Password changes](skvmd/auth/auth.go#L305) revoke other HTTP sessions,
  while [logout and expiration](skvmd/auth/auth.go#L358) remove session-map
  entries without disconnecting the corresponding WebRTC peers.
- [The logout handler](skvmd/server.go#L361) does not close those peers.

Recommended remediation:

1. Associate each WebRTC peer with its authenticated session.
2. Terminate media and data channels on logout, revocation, and absolute
   expiration, enforced server-side.
3. Release held HID state when control ends.
4. Add focused regression tests demonstrating that already-established
   peers lose both viewing and control access when their session ends.

### 2. Web-service compromise can become persistent root access

**Prerequisite:** code execution as the unprivileged `skvm` service UID.
This review did **not** identify an unauthenticated remote-code-execution
entry point.

**Impact:** that UID can ask the root helper to add an SSH authorized key,
change SSH authentication policy, and enable root SSH without an
independently verified owner password/TOTP approval. The privilege split
does not provide a strong containment boundary against eventual device-root
compromise.

Evidence:

- [Privileged IPC authentication](skvmd/priv/server.go#L65) checks the
  connecting UID.
- [SSH-management RPC handlers](skvmd/privd.go#L215) accept key-addition,
  authentication-policy, and enablement requests from that UID without an
  independently verified owner-authorization proof.
- [SSH key persistence](skvmd/settings/ssh.go#L286) and
  [application](skvmd/settings/ssh.go#L358) update the root-login state.
- [SSH enablement](skvmd/settings/ssh.go#L145) starts Dropbear and changes
  firewall access through [S50dropbear](br2-external/board/common/rootfs-overlay/etc/init.d/S50dropbear#L14).
- [Owner reauthentication](skvmd/server.go#L893) is performed in the
  less-trusted web process.
- [Application state ownership](br2-external/board/common/rootfs-overlay/etc/init.d/S01data#L26)
  makes the web credential directory writable by `skvm`, so simply moving
  a password comparison into the helper would not establish an independent
  authority.

Recommended remediation:

1. Independently authorize root-account and SSH-management operations
   using root-controlled authorization state or physical confirmation.
2. Review all privileged RPCs against the same compromised-web-process
   threat model.
3. Test that an authorized service UID, without owner approval, cannot
   obtain persistent root access.

Until that boundary is strengthened, operational threat models should
treat web-service code execution as potentially leading to device root.

## Security architecture and adoption observations

These are limitations or hardening observations, not additional confirmed
exploitable vulnerabilities.

- **Meaningful hardening exists.** The
  [kernel fragment](kernel/hardening.config#L1) enables substantial
  self-protection and removes modules and unnecessary interfaces;
  [build checks](scripts/kernel-build.sh#L73) reject unapplied fragment
  settings. The web service
  [drops privilege](skvmd/main.go#L114) and uses
  [Landlock/seccomp](skvmd/sandbox/sandbox.go#L34). Complete Landlock coverage
  across Go threads and final ELF mitigation properties still need
  validation.
- **Default network exposure is relatively small.**
  [HTTPS](skvmd/main.go#L82) and
  [WebRTC](skvmd/stream/hub.go#L179) provide KVM access; SSH is
  [off in release images](br2-external/board/common/post-build.sh#L60).
  [Firewall rules](br2-external/board/common/rootfs-overlay/etc/nftables.conf#L3)
  are port/protocol-based rather than destination/process allowlists.
  [Firewall initialization](br2-external/board/common/rootfs-overlay/etc/init.d/S30firewall#L1)
  does not stop boot when loading rules fails.
- **No identified vendor relay is configured.**
  [WebRTC setup](skvmd/stream/hub.go#L195) is ICE-lite without configured
  external STUN/TURN servers.
  [The build blacklist](scripts/check-forbidden.sh#L9) is not proof of
  universal telemetry absence. External
  [NTS time services](br2-external/board/common/rootfs-overlay/etc/securekvm/ntp-default.sources#L1)
  are intentional.
- **Provisioning needs a trusted network.**
  [First-run setup](skvmd/auth/auth.go#L109) permits initial ownership for
  15 minutes after boot while unprovisioned, without physical-presence
  confirmation.
- **Secrets are not hardware-sealed or storage-encrypted.**
  [Persistent state](br2-external/board/common/rootfs-overlay/etc/init.d/S01data#L12)
  uses ordinary ext4; password hashes, TOTP secrets, and TLS keys are local
  files. [Audit logs](skvmd/audit/audit.go#L69) are local rotated files,
  not tamper-proof evidence against their owning service UID.
- **Signed updates do not establish secure boot.**
  [Bundle validation](skvmd/update/bundle.go#L171) authenticates update
  input, and [verity configuration](scripts/kernel-build.sh#L44) binds the
  rootfs to the kernel. But [FIT creation](scripts/build-fit.sh#L43) adds
  hashes, not an authenticated boot signature chain. The
  [retained bootloader limitation](SECURITY.md#known-limits-not-vulnerabilities)
  remains material.
- **Rollback/revocation are software policies.**
  [Rollback comparison](skvmd/update/bundle.go#L245) uses the running
  image's index, currently [zero](keys/rollback-index); equal-index older
  releases are not necessarily refused. Root CLI can override downgrades.
  Revocations are distributed with installed images, not a live feed.
- **Release installation behavior differs from HEAD.**
  [The README](README.md#installing) documents that v0.1.0's installer
  predates host-side signed-bundle verification; directory installation
  checksums alone are not independent publisher authentication.
- **Source-release reproducibility needs improvement.**
  [Source archiving](scripts/source-bundle.sh#L37) does not inject
  `.version`/`.source-date-epoch` into its Git archive, despite the build
  [depending on those fallback inputs](scripts/in-container.sh#L17).
  The published source archive lacks those files and does not separately
  preserve the externally supplied Go runtime/toolchain sources or a
  complete build-host source/dependency closure.
- **Kernel update and recovery assurances remain limited.**
  [Stable-merge resolutions](kernel/stable/README.md#conflict-resolutions-37-files)
  include selectively omitted upstream changes.
  [Health checks](br2-external/board/common/rootfs-overlay/usr/sbin/skvm-update#L83)
  do not prove working HDMI/HID/audio.
  [Manual recovery](docs/RECOVERY.md#slot-a-doesnt-start) includes untested
  UART/U-Boot steps and unresolved forced-Loader entry.
- **Some CPU mitigation applicability remains unknown.**
  The [base configuration](kernel/rm1pe_defconfig#L23) disables several
  errata options. Silicon revision/platform conditions were not collected;
  this alone is not a confirmed vulnerability.

## Validation and limits

Performed:

- Static source/configuration review of the relevant application,
  privileged IPC, update, platform, build, and recovery paths.
- Downloaded RM1PE v0.1.0 install archive: all 11 listed checksums matched.
- Independently verified the published signed bundle's certificate chain
  to the checked-in root, SHA-384 manifest signature, and all three image
  hashes/sizes against the published install folder.
- Inspected the published source manifest and expanded Buildroot
  configuration. The latter enables PIE, strong SSP, full RELRO, and
  FORTIFY level 1; this is not a final per-ELF verification.
- POSIX shell syntax checks on 36 scripts, with Windows checkout CRLF
  normalized in memory only.

Not performed:

- Hardware exploitation, flashing, fuse programming, live traffic/socket
  measurement, or stock-firmware security testing.
- Full image build, local Go tests, independent reproducible rebuild,
  exhaustive upstream CVE/source audit, final ELF inspection, or live
  sandbox/recovery validation.

The [security policy](SECURITY.md#reporting-a-problem) promises a reply to
private reports within a week and supports security fixes for the latest
release. That is not a guaranteed remediation deadline or a five-year
maintenance commitment.

Recommendation: resolve the two high-confidence findings and prove the
exact board's recovery and independent-build procedures before unattended
deployment. Keep the device isolated behind owner-controlled access
infrastructure.
