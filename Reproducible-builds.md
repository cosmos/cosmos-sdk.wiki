# Reproducible Builds

**This page is WIP**

This page contains all instructions required to build and sign reproducible Gaia binaries for Linux, Mac OS X, and Windows.

## Prerequisites

Make sure your system satisfy minimum requisites as outlined in https://github.com/devrandom/gitian-builder#prerequisites

All the following instructions have been tested on *Ubuntu 18.04.2 LTS* with *docker 18.06.1-ce*.

If you are on Mac OS X, make sure you have prepended your `PATH` environment variable with GNU coreutils's path before running the build script:

```
export PATH=/usr/local/opt/coreutils/libexec/gnubin/:$PATH
```

## Build and sign

Make sure you clone cosmos-sdk's `alessio/reproducible-branch`:
```
git clone -b alessio/reproducible-builds git@github.com:cosmos/cosmos-sdk
```

Run the following command to launch a build for `linux` and sign the final build report (replace `quadrispro@gmail.com` with the GPG identity you want to sign the report with):

```
cd cosmos-sdk/
./cmd/gaia/contrib/gitian-build.sh -s quadrispro@gmail.com linux `pwd`
```

The above command generates two directories in the current working directory:
* `gitian-build-linux` containing the `gitian-builder` clone used to drive the build process.
* `gaia.sigs` containing the signed build report.

Replace `linux` with `darwin` or `windows` to run builds for Mac OS X and Windows respectively.
Run the following command to build binaries for all platforms (`darwin`, `linux`, and `windows`):

```
cd cosmos-sdk/
for platform in darwin linux windows; do ./cmd/gaia/contrib/gitian-build.sh $platform `pwd`; done
```

If you want to generate unsigned builds, just remove the option `-s` from the command line:

```
./cmd/gaia/contrib/gitian-build.sh linux `pwd`
```

At the end of the procedure, build results can be found in the `./gaia.sigs` directory:

Please refer to the `cmd/gaia/contrib/gitian-build.sh`'s help screen for further information on its usage.

## Signatures upload

Once signatures are generated, they could be uploaded to a dedicated repository with a structure similar to https://github.com/alessio/gaia.sigs.

# Troubleshooting

## Docker gitian-target container cannot be killed

The issue is due to a relatively recent kernel apparmor change, [see here](https://github.com/moby/moby/issues/36809#issuecomment-379325713) for more information on a potential mitigation for the issue.

On Ubuntu 18.04, when the container hangs and `docker` is unable to kill it you can try to use `pkill`:

```
sudo pkill containerd-shim
docker system prune
```

***

# References

* https://github.com/cosmos/cosmos-sdk/pull/4262
* https://github.com/golang/go/issues/16860
* https://github.com/golang/go/issues/22491
* https://wiki.debian.org/ReproducibleBuilds
* https://salsa.debian.org/go-team/packages/dh-golang/blob/master/lib/Debian/Debhelper/Buildsystem/golang.pm
* https://docs.docker.com/engine/security/apparmor/
* https://go-review.googlesource.com/c/go/+/73291/
* https://github.com/letsencrypt/boulder/wiki/Notes-on-reproducible-builds
* https://github.com/tendermint/tendermint/issues/837#issuecomment-356660794
* https://salsa.debian.org/go-team/compiler/golang/tree/debian/1.12.4-1