# Certificate authority trust review

Review date: 2026-12-07 Pacific / 2026-12-08 UTC.

Reviewed revision: `9ce235f56f8ca9479defc35240f62b9893bd6f7c`.
Published release evidence: RM1PE `v0.1.0`.

This document records the source configuration and pinned upstream inputs
at that revision. It does not assert the contents of every deployed
device's trust store or describe later firmware changes.

## Summary

SecureKVM builds its system TLS CA bundle through Buildroot rather than
importing the OEM firmware's bundle. No SecureKVM-specific public-CA
additions or emSign/eMudhra removal rules were found in the reviewed build
hooks, overlays, or patches.

The pinned Debian CA package explicitly excludes **emSign ECC Root CA -
G3**, while retaining the other three emSign roots examined here. This
exclusion is inherited from Debian, not a SecureKVM-specific hardening
change. A policy of trusting no eMudhra public roots is therefore **not**
enforced by the reviewed configuration.

System TLS trust, firmware-update signing trust, and the web interface's
server identity are separate mechanisms.

## 1. System TLS CA provenance

```text
SecureKVM board configuration
  -> Buildroot 2025.02.20
    -> Debian ca-certificates 20260816+nmu1
      -> Mozilla/NSS certificate data plus Debian blacklist
        -> /etc/ssl/certs/ca-certificates.crt
```

Both board configurations enable `BR2_PACKAGE_CA_CERTIFICATES=y` and
GnuTLS:

- [RM1PE configuration](../br2-external/configs/securekvm_rm1pe_defconfig#L47).
- [RM4PE configuration](../br2-external/configs/securekvm_rm4pe_defconfig#L48).

[sources.lock](../sources.lock#L4) pins Buildroot to `2025.02.20`.
That version's
[CA package recipe](https://github.com/buildroot/buildroot/blob/2025.02.20/package/ca-certificates/ca-certificates.mk)
selects:

- Version: `20260816+nmu1`.
- Archive: `ca-certificates_20260816+nmu1.tar.xz`.
- Site:
  `https://snapshot.debian.org/archive/debian/20261020T202723Z/pool/main/c/ca-certificates`.
- SHA-256, from the
  [Buildroot hash file](https://github.com/buildroot/buildroot/blob/2025.02.20/package/ca-certificates/ca-certificates.hash):
  `914416a1e44a25733aff51092fe4e27fdec1c9f6e8d1db0b8364922486153134`.

The downloaded archive matched that hash. The published v0.1.0 target
source manifest also identifies this package version and source site;
that manifest is `legal-info/rm1pe/manifest.csv` in the
[corresponding-source release archive](https://github.com/MJWaters1985/securekvm/releases/download/v0.1.0/securekvm-v0.1.0-source.tar).

Inside the
[pinned Debian archive](https://snapshot.debian.org/archive/debian/20261020T202723Z/pool/main/c/ca-certificates/ca-certificates_20260816+nmu1.tar.xz),
the relevant files are:

| Archive member | Role |
|---|---|
| `ca-certificates/mozilla/certdata.txt` | Mozilla/NSS certificates and trust attributes |
| `ca-certificates/mozilla/blacklist.txt` | Debian exclusions |
| `ca-certificates/mozilla/certdata2pem.py` | Emits TLS-trusted certificates after applying the blacklist |
| `ca-certificates/mozilla/Makefile` | Builds and installs the generated certificates; its update target obtains Mozilla's NSS data |

The converter selects certificates whose NSS server-authentication trust
is `CKT_NSS_TRUSTED_DELEGATOR`, unless their label is blacklisted.

The Buildroot recipe installs certificates under
`/usr/share/ca-certificates`, creates individual and hashed links in
`/etc/ssl/certs`, and assembles
`/etc/ssl/certs/ca-certificates.crt` at build time.

## 2. Verified emSign certificate mappings

The four mappings below were verified by decoding the certificates'
`CKA_VALUE` octal DER data, computing SHA-256, and checking the parsed
certificate subject against its NSS label.

| Certificate common name | SHA-256 fingerprint | Expected clean-build inclusion |
|---|---|---|
| emSign ECC Root CA - C3 | `BC:4D:80:9B:15:18:9D:78:DB:3E:1D:8C:F4:F9:72:6A:79:5D:A1:64:3C:A5:F1:35:8E:1D:DB:0E:DC:0D:7E:B3` | Included |
| emSign ECC Root CA - G3 | `86:A1:EC:BA:08:9C:4A:8D:3B:BE:27:34:C6:12:BA:34:1D:81:3E:04:3C:F9:E8:A8:62:CD:5C:57:A3:6B:BE:6B` | **Excluded by Debian blacklist** |
| emSign Root CA - C1 | `12:56:09:AA:30:1D:A0:A2:49:B9:7A:82:39:CB:6A:34:21:6F:44:DC:AC:9F:39:54:B1:42:92:F2:E8:C8:60:8F` | Included |
| emSign Root CA - G1 | `40:F6:AF:03:46:A9:9A:A1:CD:1D:55:5A:4E:9C:CE:62:C7:F9:63:46:03:EE:40:66:15:83:3D:C8:C8:D0:03:67` | Included |

All four have NSS server-authentication trust set to
`CKT_NSS_TRUSTED_DELEGATOR` in this source snapshot. Debian's
`mozilla/blacklist.txt` nevertheless contains the explicit entry:

```text
"emSign ECC Root CA - G3"
```

The converter therefore does not emit that root. The other three are not
blacklisted and are selected for the generated bundle.

This is a source/build-rule result, not a direct extraction of the final
firmware image's CA bundle. The complete OEM trust store was not obtained
or compared, so this is not an exhaustive OEM-versus-SecureKVM CA diff.

## 3. Consumers and trust-store updates

The
[Buildroot GnuTLS recipe](https://github.com/buildroot/buildroot/blob/2025.02.20/package/gnutls/gnutls.mk)
sets `/etc/ssl/certs/ca-certificates.crt` as the default trust-store file
when CA certificates are enabled and p11-kit is not selected. The
published RM1PE v0.1.0 expanded configuration has CA certificates and
GnuTLS enabled and p11-kit disabled. That configuration is
`legal-info/rm1pe/buildroot.config` in the corresponding-source archive.

Chrony's NTS-authenticated time service is a relevant consumer of this
system trust. The checked-in
[chrony configuration](../br2-external/board/common/rootfs-overlay/etc/chrony.conf)
does not specify a custom `ntstrustedcerts` store; the
[default sources](../br2-external/board/common/rootfs-overlay/etc/securekvm/ntp-default.sources)
use NTS for Cloudflare, Netnod, and PTB.

The Buildroot CA recipe removes `/usr/sbin/update-ca-certificates` from
the target image. This is a build-time trust bundle, not a dynamically
updated Debian installation. Reproducible trust-policy changes belong in
the image build, followed by deployment of the rebuilt firmware.

## 4. Firmware-update signing trust is separate

Firmware verification does not use the system public TLS CA bundle:

- Release roots are the public certificates in
  [keys/update-roots](../keys/update-roots).
- The
  [post-build hook](../br2-external/board/common/post-build.sh#L94)
  copies them into `/etc/securekvm/update-roots`; development images may
  additionally include certificates from `device/update-roots`.
- [devicePolicy](../skvmd/updatecmd.go#L82) constructs a fresh certificate
  pool from those files.
- [Signature verification](../skvmd/update/bundle.go#L196) explicitly
  supplies that pool and requires the code-signing extended key usage.

The reviewed release root is
[securekvm-root-2026.pem](../keys/update-roots/securekvm-root-2026.pem),
with subject and issuer `CN=SecureKVM update root 2026` and SHA-256:

```text
D2:6E:10:86:C0:87:5A:D5:43:2B:92:E3:0B:61:52:C8:82:34:83:C6:DE:DF:9F:49:F0:27:F9:49:C9:7A:6C:CB
```

Consequently, a certificate issued by a public TLS CA does not, by itself,
authorize a firmware update. See also the
[update-signing documentation](../keys/README.md).

## 5. Web-server identity is another separate mechanism

The [HTTPS certificate store](../skvmd/certs/certs.go#L3) generates a
self-signed server certificate on the device or uses a certificate chain
installed by its owner. This is the identity presented to the browser,
not the list of public CAs trusted for outbound TLS or firmware signing.

## Validation and limits

Performed:

- Read the board configurations, build hooks, relevant overlays and
  patches, pinned Buildroot CA/GnuTLS recipes, and update trust-loading
  and verification code.
- Checked the published target source manifest and expanded Buildroot
  configuration retained from the architectural review.
- Downloaded and SHA-256-verified the exact Debian CA source archive.
- Inspected its Mozilla data, blacklist, converter, and build rules.
- Computed all four emSign certificate fingerprints from DER and checked
  the subjects and source-level inclusion decisions.
- Inspected the separate firmware-signing root with OpenSSL.

Not performed:

- A fresh firmware build or extraction of the final image's CA bundle.
- Inspection of a running device's effective CA store or live NTS traffic.
- An exhaustive OEM CA comparison or an independent audit of Mozilla's
  or Debian's CA-governance decisions.

No trust policy or firmware behavior was changed by this review.
