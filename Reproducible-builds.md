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

```
git clone -b alessio/reproducible-builds \
  git@github.com:cosmos/cosmos-sdk && cd cosmos-sdk
```

You should use absolute paths in the following commands.

The target folder DIST is by default `gitian-build`, can be overridden using the `-d DIRNAME` parameter in the build command. Run the following command to build binaries for all platforms (`darwin`, `linux`, and `windows`):

```
git clone -b alessio/reproducible-builds \
  git@github.com:cosmos/cosmos-sdk && cd cosmos-sdk
for platform in darwin linux windows; do ./cmd/gaia/contrib/gitian-build.sh $platform `pwd`; done
```

If you want to generate a signed build, just pass your GPG user via the flag `-s`, e.g.:

```
for platform in darwin linux windows; do ./cmd/gaia/contrib/gitian-build.sh -s quadrispro@gmail.com $platform `pwd`; done
```

At the end of the procedure, build results can be found in the `./gaia.sigs` directory:

```
$ ls -lh gaia.sigs/
total 12K
drwxrwxr-x 3 alessio alessio 4.0K May  7 17:41 0.34.3-147-g7999a5fb-darwin
drwxrwxr-x 3 alessio alessio 4.0K May  7 17:49 0.34.3-147-g7999a5fb-linux
drwxrwxr-x 3 alessio alessio 4.0K May  7 17:53 0.34.3-147-g7999a5fb-windows
```

Refer to the `cmd/gaia/contrib/gitian-build.sh`'s help screen for further information on its usage:

```
$ ./cmd/gaia/contrib/gitian-build.sh -h
Usage: gitian-build.sh [-h] GOOS GIT_REPO
Launch a gitian build from the local clone of cosmos-sdk available at GIT_REPO.

  Options:
   -h               display this help and exit
   -d DIRNAME       set working directory name and skip gitian-builder download
   -s IDENTITY      sign build as IDENTITY

If a GPG identity is supplied via the -s flag, the build will be signed and verified.
The signature will be saved in 'gaia.sigs/'. An alternative output directory
for signatures can be supplied via the environment variable $GAIA_SIGS.

The default signing command used to sign the build is 'gpg --detach-sign'.
An alternative signing command can be supplied via the environment
variable $SIGN_COMMAND.
```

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