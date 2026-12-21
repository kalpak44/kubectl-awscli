# Changelog

## v0.8.0 — 2026-12-21

| tool | from | to |
|------|------|----|
| kubectl | v1.37.4 | v1.38.0 |
| alpine | 3.24 | 3.25 |

Updates kubectl from v1.37.4 to upstream stable v1.38.0 and moves the base image from Alpine 3.24 to 3.25. kubectl v1.38 adds auto-completion to `kubectl explain` and makes the `kubectl debug` sysadmin profile detect Windows nodes and use Host Process containers, along with several CLI bug fixes. The apk-installed tools follow Alpine 3.25, including bash 5.3.9-r2, ca-certificates 20261020-r0, curl 8.24.0-r0, and jq 1.8.2-r0.


### Fixed

- **busybox** 1.37.0-r32 — 4 High: CVE-2026-124747, CVE-2026-38753, CVE-2026-38754, CVE-2026-38755
- **busybox-binsh** 1.37.0-r32 — 4 High: CVE-2026-124747, CVE-2026-38753, CVE-2026-38754, CVE-2026-38755
- **ssl_client** 1.37.0-r32 — 4 High: CVE-2026-124747, CVE-2026-38753, CVE-2026-38754, CVE-2026-38755
- **stdlib** go1.26.11 — 3 High: GO-2026-7037, GO-2026-7051, GO-2026-7052

### Contents

| tool | version |
|------|---------|
| alpine | 3.25.1 |
| kubectl | v1.38.0 |
| bash | 5.3.9 |
| curl | 8.24.0 |
| jq | 1.8.2 |
| musl | 1.2.6-r7 |
| openssl | 3.5.10-r0 |
| ca-certificates | 20261020-r0 |

## v0.7.2 — 2026-12-14

| tool | from | to |
|------|------|----|
| kubectl | v1.37.3 | v1.37.4 |
| alpine | 3.24 | 3.25 |

Moves the base image from Alpine 3.24 to 3.25 and updates kubectl from v1.37.3 to upstream stable v1.37.4. The apk-installed tools follow Alpine 3.25, including bash 5.3.9-r2, ca-certificates 20261020-r0, curl 8.23.0-r0, and jq 1.8.2-r0.


Security remediation was applied after the table above was written. The image
published for this version is alpine 3.24, kubectl v1.37.4, scanning as 0 Critical and 0 High.

### Fixed

- **golang.org/x/net** v0.57.0 — 1 Critical, 5 High: GO-2026-6603, GO-2026-6610, GO-2026-6611, GO-2026-6612, GO-2026-6617, GO-2026-6860
- **golang.org/x/text** v0.40.0 — 1 High: GO-2026-6629

### Contents

| tool | version |
|------|---------|
| alpine | 3.24.4 |
| kubectl | v1.37.4 |
| bash | 5.3.9 |
| curl | 8.23.0 |
| jq | 1.8.2 |
| musl | 1.2.6-r3 |
| openssl | 3.5.10-r0 |
| ca-certificates | 20261020-r0 |

## v0.7.1 — 2026-12-07

| tool | from | to |
|------|------|----|
| alpine | 3.24 | 3.25 |

Moves the base image from Alpine 3.24 to 3.25. The apk-installed tools follow the new release, including bash 5.3.9-r2, curl 8.23.0-r0, and jq 1.8.2-r0. kubectl remains at upstream stable v1.37.3.


Security remediation was applied after the table above was written. The image
published for this version is alpine 3.24, kubectl v1.37.3, scanning as 1 Critical and 6 High.

### Fixed

- **busybox** 1.37.0-r31 — 1 High: CVE-2026-140044
- **busybox-binsh** 1.37.0-r31 — 1 High: CVE-2026-140044
- **libcrypto3** 3.5.9-r1 — 5 High: CVE-2026-107493, CVE-2026-107494, CVE-2026-121482, CVE-2026-124709, CVE-2026-84786
- **libssl3** 3.5.9-r1 — 5 High: CVE-2026-107493, CVE-2026-107494, CVE-2026-121482, CVE-2026-124709, CVE-2026-84786
- **ssl_client** 1.37.0-r31 — 1 High: CVE-2026-140044

### Contents

| tool | version |
|------|---------|
| alpine | 3.24.4 |
| kubectl | v1.37.3 |
| bash | 5.3.9 |
| curl | 8.23.0 |
| jq | 1.8.2 |
| musl | 1.2.6-r3 |
| openssl | 3.5.10-r0 |
| ca-certificates | 20261020-r0 |

## v0.7.0 — 2026-11-30

| tool | from | to |
|------|------|----|
| kubectl | v1.37.2 | v1.37.3 |

Updates the bundled kubectl client to upstream stable v1.37.3. Alpine remains on 3.24, so the apk-installed tools and base packages are unchanged.


Security remediation was applied after the table above was written. The image
published for this version is alpine 3.24, kubectl v1.37.3, scanning as 1 Critical and 16 High.

### Fixed

- **libcrypto3** 3.5.9-r0 — 4 High: CVE-2026-107496, CVE-2026-88823, CVE-2026-95691, CVE-2026-95692
- **libssl3** 3.5.9-r0 — 4 High: CVE-2026-107496, CVE-2026-88823, CVE-2026-95691, CVE-2026-95692
- **openssl** 3.5.9-r0 — 9 High: CVE-2026-107493, CVE-2026-107494, CVE-2026-107496, CVE-2026-121482, CVE-2026-124709, CVE-2026-84786, CVE-2026-88823, CVE-2026-95691, CVE-2026-95692
- **zlib** 1.3.2-r1 — 1 Critical: CVE-2026-4738

### Contents

| tool | version |
|------|---------|
| alpine | 3.24.4 |
| kubectl | v1.37.3 |
| bash | 5.3.9 |
| curl | 8.23.0 |
| jq | 1.8.2 |
| musl | 1.2.6-r3 |
| openssl | 3.5.9-r1 |
| ca-certificates | 20261020-r0 |

## v0.6.4 — 2026-11-02

| tool | from | to |
|------|------|----|
| kubectl | v1.37.1 | v1.37.2 |

Updates the bundled kubectl client to upstream stable v1.37.2. Alpine remains on 3.24, so the apk-installed tools and base packages are unchanged.

The newest `## vX.Y.Z` heading below is the version this repository publishes — the
release workflow reads it from this file. Entries are written by the monthly release
agent (`.github/workflows/release.yml`).


### Fixed

- **brotli-libs** 1.2.0-r1 — 1 Critical: CVE-2026-111497
- **curl** 8.22.0-r0 — 7 Critical, 17 High: CVE-2026-107928, CVE-2026-107929, CVE-2026-86409, CVE-2026-86410, CVE-2026-86411, CVE-2026-86412, CVE-2026-86413, CVE-2026-86414, CVE-2026-86415, CVE-2026-87861, CVE-2026-87862, CVE-2026-87863, CVE-2026-87864, CVE-2026-87865, CVE-2026-87866, CVE-2026-92386, CVE-2026-92387, CVE-2026-92388, CVE-2026-92389, CVE-2026-92390, CVE-2026-92391, CVE-2026-92392, CVE-2026-94265, CVE-2026-94266
- **libcurl** 8.22.0-r0 — 7 Critical, 17 High: CVE-2026-107928, CVE-2026-107929, CVE-2026-86409, CVE-2026-86410, CVE-2026-86411, CVE-2026-86412, CVE-2026-86413, CVE-2026-86414, CVE-2026-86415, CVE-2026-87861, CVE-2026-87862, CVE-2026-87863, CVE-2026-87864, CVE-2026-87865, CVE-2026-87866, CVE-2026-92386, CVE-2026-92387, CVE-2026-92388, CVE-2026-92389, CVE-2026-92390, CVE-2026-92391, CVE-2026-92392, CVE-2026-94265, CVE-2026-94266
- **stdlib** go1.26.8 — 2 Critical, 9 High: GO-2026-6603, GO-2026-6604, GO-2026-6605, GO-2026-6607, GO-2026-6608, GO-2026-6609, GO-2026-6610, GO-2026-6611, GO-2026-6612, GO-2026-6613, GO-2026-6617

### Contents

| tool | version |
|------|---------|
| alpine | 3.24.3 |
| kubectl | v1.37.2 |
| bash | 5.3.9 |
| curl | 8.23.0 |
| jq | 1.8.2 |
| musl | 1.2.6-r3 |
| openssl | 3.5.9-r0 |
| ca-certificates | 20261020-r0 |

## v0.6.3 — 2026-10-19

Security rebuild. The previous image scanned as 3 Critical and 27 High; this one scans as 3 Critical and 14 High. The release notes list what remains and why.

### Fixed

- **libcrypto3** 3.5.8-r0 — 4 High: CVE-2026-54873, CVE-2026-72897, CVE-2026-84782, CVE-2026-84784
- **libssl3** 3.5.8-r0 — 4 High: CVE-2026-54873, CVE-2026-72897, CVE-2026-84782, CVE-2026-84784
- **openssl** 3.5.8-r0 — 4 High: CVE-2026-54873, CVE-2026-72897, CVE-2026-84782, CVE-2026-84784
- **zlib** 1.3.2-r0 — 1 High: CVE-2026-85091

### Contents

| tool | version |
|------|---------|
| alpine | 3.24.2 |
| kubectl | v1.37.1 |
| bash | 5.3.9 |
| curl | 8.22.0 |
| jq | 1.8.2 |
| musl | 1.2.6-r2 |
| openssl | 3.5.9-r0 |
| ca-certificates | 20260909-r0 |

## v0.6.2 — 2026-09-28

| tool | from | to |
|------|------|----|
| kubectl | v1.37.0 | v1.37.1 |

kubectl moves from v1.37.0 to v1.37.1, the current stable release published at
dl.k8s.io. This is a patch bump, so no new client features or flags are expected. The
base image stays on Alpine 3.24, so the apk-installed tools (bash, ca-certificates,
curl, jq, openssl) are unchanged and continue to track that branch.

Removed the AWS CLI. On Alpine it is the Python build: it pulled in a Python runtime and
around sixty packages, and every Critical and all but one High finding in the image came
from two of them, with no fixed version Alpine had packaged. The image now ships kubectl,
curl, jq and bash.

Breaking for anything that called `aws` inside this image.


### Fixed

- **cryptography** 47.0.0 — 3 High: GHSA-537c-gmf6-5ccf, GHSA-g6cj-pr64-35w5, GHSA-jwv3-5hgf-82ww
- **libexpat** 2.8.4-r0 — 1 High: CVE-2026-93990
- **py3-cryptography** 47.0.0-r0 — 2 High: CVE-2026-69247, CVE-2026-69249
- **py3-jmespath** 1.0.1-r6 — 2 Critical: CVE-2022-32511, CVE-2026-54133

### Contents

| tool | version |
|------|---------|
| alpine | 3.24.2 |
| kubectl | v1.37.1 |
| bash | 5.3.9 |
| curl | 8.22.0 |
| jq | 1.8.2 |
| musl | 1.2.6-r2 |
| openssl | 3.5.8-r0 |
| ca-certificates | 20260909-r0 |

## v0.6.1 — 2026-09-14

Security rebuild. The previous image scanned as 10 Critical and 38 High; this one scans as 2 Critical and 3 High. The release notes list what remains and why.

### Fixed

- **curl** 8.21.0-r0 — 2 Critical, 7 High: CVE-2026-13608, CVE-2026-18924, CVE-2026-19931, CVE-2026-80229, CVE-2026-80230, CVE-2026-80231, CVE-2026-80255, CVE-2026-82208, CVE-2026-82209
- **jq** 1.8.1-r0 — 3 High: CVE-2026-32316, CVE-2026-40164, CVE-2026-49839
- **libcrypto3** 3.5.7-r0 — 2 Critical, 7 High: CVE-2026-14456, CVE-2026-14457, CVE-2026-18798, CVE-2026-54874, CVE-2026-63072, CVE-2026-63073, CVE-2026-63075, CVE-2026-63076, CVE-2026-75803
- **libcurl** 8.21.0-r0 — 2 Critical, 7 High: CVE-2026-13608, CVE-2026-18924, CVE-2026-19931, CVE-2026-80229, CVE-2026-80230, CVE-2026-80231, CVE-2026-80255, CVE-2026-82208, CVE-2026-82209
- **libexpat** 2.8.3-r0 — 4 High: CVE-2026-66046, CVE-2026-76641, CVE-2026-76956, CVE-2026-76957
- **libssl3** 3.5.7-r0 — 2 Critical, 7 High: CVE-2026-14456, CVE-2026-14457, CVE-2026-18798, CVE-2026-54874, CVE-2026-63072, CVE-2026-63073, CVE-2026-63075, CVE-2026-63076, CVE-2026-75803

### Contents

| tool | version |
|------|---------|
| alpine | 3.24.1 |
| kubectl | v1.37.0 |
| aws-cli | 2.34.63 |
| bash | 5.3.9 |
| curl | 8.22.0 |
| jq | 1.8.2 |
| python3 | 3.14.7 |
| musl | 1.2.6-r2 |
| openssl | 3.5.8-r0 |
| ca-certificates | 20260611-r0 |

## v0.6.0 — 2026-08-31

| tool | from | to |
|------|------|----|
| kubectl | v1.36.4 | v1.37.0 |

kubectl moves up a minor release to v1.37.0, which now bundles Kustomize v5.8.1.
Alpine stays on 3.24, so aws-cli remains the version that release ships
(2.34.63) and nothing else moved.


### Fixed

- **stdlib** go1.26.5 — 13 High: CVE-2026-33818, CVE-2026-46600, CVE-2026-56853, CVE-2026-56859, CVE-2026-56862, CVE-2026-56864, CVE-2026-56865, GO-2026-5026, GO-2026-5942, GO-2026-5972, GO-2026-6088, GO-2026-6089, GO-2026-6090

### Contents

| tool | version |
|------|---------|
| alpine | 3.24.1 |
| kubectl | v1.37.0 |
| aws-cli | 2.34.63 |
| bash | 5.3.9 |
| curl | 8.21.0 |
| jq | 1.8.1 |
| python3 | 3.14.7 |
| musl | 1.2.6-r2 |
| openssl | 3.5.7-r0 |
| ca-certificates | 20260611-r0 |

## v0.5.1 — 2026-08-25

Rebuild against current Alpine packages. No pinned version changed.

### Contents

| tool | version |
|------|---------|
| alpine | 3.24.1 |
| kubectl | v1.36.4 |
| aws-cli | 2.34.63 |
| bash | 5.3.9 |
| curl | 8.21.0 |
| jq | 1.8.1 |
| python3 | 3.14.7 |
| musl | 1.2.6-r2 |
| openssl | 3.5.7-r0 |
| ca-certificates | 20260611-r0 |

## v0.5.0 — 2026-08-24

| tool | from | to |
|------|------|----|
| alpine | 3.22 | 3.24 |
| aws-cli | 2.27.25 | 2.34.63 |

Security rebuild. The previous image scanned as 8 Critical and 36 High; this one scans as 2 Critical and 18 High. The release notes list what remains and why.

## v0.4.0 — 2026-08-24

| tool | from | to |
|------|------|----|
| alpine | 3.21 | 3.22 |

The base image moves from Alpine 3.21 to 3.22, so aws-cli follows along and is now
2.27.25 from the 3.22 package repository. kubectl stays pinned at v1.36.4, which is
still the current stable release. Picking this image up pulls in the newer Alpine
userspace, curl, and aws-cli updates.

## v0.3.0 — 2026-08-24

| tool | from | to |
|------|------|----|
| alpine | 3.20 | 3.21 |

The base image moves from Alpine 3.20 to 3.21, so aws-cli follows along and is now
2.22.10 from the 3.21 package repository. kubectl stays pinned at v1.36.4, which is
still the current stable release. Picking this image up pulls in the newer Alpine
userspace, curl, and aws-cli updates.

## v0.2.0 — 2026-08-24

| tool | from | to |
|------|------|----|
| kubectl | (unpinned) | v1.36.4 |

kubectl was previously resolved from `dl.k8s.io/release/stable.txt` at build time,
so every rebuild silently produced a different image. It is now pinned in the
Dockerfile and moved deliberately by the monthly release agent. Alpine stays at 3.20
and aws-cli continues to follow it.

## v0.1.0

Initial image: Alpine with kubectl and the AWS CLI.
