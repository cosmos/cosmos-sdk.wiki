# This page is WIP

This page contains all instructions required to build and sign reproducible Gaia binaries for Linux, Mac OS X, and Windows.

## Prerequisites

Make sure your system satisfy minimum requisites as outlined in https://github.com/devrandom/gitian-builder#prerequisites

All the following instructions have been tested on *Ubuntu 18.04.2 LTS* with *docker 18.06.1-ce*.

If you are on Mac OS X, make sure you have prepended your `PATH` environment variable with GNU coreutils's path before running the build script:

```
export PATH=/usr/local/opt/coreutils/libexec/gnubin/:$PATH
```

## Build

```
git clone -b alessio/reproducible-builds \
  git@github.com:cosmos/cosmos-sdk && cd cosmos-sdk
```

You should use absolute paths in the following commands.

The target folder DIST is by default `gitian-build-$(date +%Y-%m-%d-%H%M%S)`, can be overridden using the `-d DIRNAME` parameter in the build command.

Build Linux binaries:

```
bash cmd/gaia/contrib/gitian-build.sh linux ${cosmos_sdk_local_clone}
```

Build Mac OS X binaries:

```
bash cmd/gaia/contrib/gitian-build.sh osx ${cosmos_sdk_local_clone}
```

Sign (replace `quadrispro@gmail.com` with your GPG identity):

```
cd ${DIST} ; mkdir sigs/ ; \
bin/gsign -p 'gpg --detach-sign --armor' -d sigs/ \
  -s quadrispro@gmail.com --release=gaia-0.34.3 \
  $SDK_REPO/cmd/gaia/contrib/gitian-descriptors/gitian-linux.yml
```

At the end of the procedure, you should have produced two files in `DIST`:

```
$ ls -l sigs/gaia-0.34.3/quadrispro@gmail.com/
total 32
-rw-rw-r-- 1 alessio alessio 24746 May  3 00:20 gaia-0.34.3-build.assert
-rw-rw-r-- 1 alessio alessio   862 May  3 00:20 gaia-0.34.3-build.assert.asc
```

# Troubleshooting

## Docker gitian-target container cannot be killed

The issue is due to a relatively recent kernel apparmor change, [see here](https://github.com/moby/moby/issues/36809#issuecomment-379325713) for more information on a potential mitigation for the issue.

On Ubuntu 18.04, when the container hangs and `docker` is unable to kill it you can try to use `pkill`:

```
sudo pkill containerd-shim
docker system prune
```

# References

* https://github.com/cosmos/cosmos-sdk/pull/4262
* https://github.com/golang/go/issues/16860
* https://github.com/golang/go/issues/22491
* https://wiki.debian.org/ReproducibleBuilds
* https://salsa.debian.org/go-team/packages/dh-golang/blob/master/lib/Debian/Debhelper/Buildsystem/golang.pm
* https://docs.docker.com/engine/security/apparmor/
* https://go-review.googlesource.com/c/go/+/73291/