# ccollect RPM Packaging

[![Tag](https://img.shields.io/github/tag/jfut/ccollect-rpm.svg)](https://github.com/jfut/ccollect-rpm/releases)
[![License](https://img.shields.io/badge/license-GPLv3-blue)](https://github.com/jfut/ccollect-rpm/blob/main/LICENSE)

[ccollect](https://www.nico.schottelius.org/software/ccollect/) RPM Packaging for RHEL, AlmaLinux, Rocky Linux, and other compatible distributions.

## Installation

Download an RPM package from the [Releases](https://github.com/jfut/ccollect-rpm/releases) page, or configure the RPM repository below on RHEL-compatible distributions.

### Install with dnf-plugin-anyrepo

First, install [dnf-plugin-anyrepo](https://github.com/jfut/dnf-plugin-anyrepo) by following its installation instructions.

Next, import the RPM public signing key, add the repository, and install the package with `dnf`.

```bash
rpm --import https://raw.githubusercontent.com/jfut/ccollect-rpm/refs/heads/main/RPM-GPG-KEY-jfut-github
dnf-anyrepo add https://github.com/jfut/ccollect-rpm
dnf install ccollect
```

To upgrade the package, run:

```bash
dnf upgrade ccollect
```

## Usage

```bash
Usage:
    build [-d] [-s] [-h] BUILD_IMAGE_NAME

    Options:
        -d Debug mode.
        -s Sign RPMs after building.

    Signing environment variables:
        GPG_KEY_PATH Path to an ASCII-armored private key file.
        GPG_FINGERPRINT Optional GPG fingerprint or key ID used for rpmsign.
        GPG_PASSPHRASE Passphrase for the private key.

    Build for RHEL/AlmaLinux/Rocky Linux 10:
        build almalinux:10

    Build for RHEL/AlmaLinux/Rocky Linux 9:
        build almalinux:9

    Build for RHEL/AlmaLinux/Rocky Linux 8:
        build almalinux:8
```

## Build RPM Packages with Docker

You can build RPM packages in Docker.

```bash
BUILD_HOSTNAME=el10.example.org ./build almalinux:10
```

- Build and sign RPMs

```bash
export GPG_KEY_PATH=/path/to/rpm-signing-key.asc
read -r -s -p "GPG_PASSPHRASE: " GPG_PASSPHRASE; printf '\n'; export GPG_PASSPHRASE
BUILD_HOSTNAME=el10.example.org ./build -s almalinux:10
```

If the key file contains multiple secret keys, set `GPG_FINGERPRINT` explicitly.

- Debug shell

```bash
BUILD_HOSTNAME=el10.example.org ./build -d almalinux:10
/pkg/build-rpm /pkg/rpmbuild ccollect.spec
```

## Release

1. Run `git tag -s vX.Y.Z -m vX.Y.Z`.
2. Run `git push origin vX.Y.Z` and wait for the Release to be created.
3. Edit the created Release.
4. Press the `Generate release notes` button and edit the release notes.
5. Press the `Update release` button.

## License

GPLv3
