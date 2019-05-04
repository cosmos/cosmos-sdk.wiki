# This page is WIP

## Prerequisites

Make sure your system satisfy minimum requisites as outlined in https://github.com/devrandom/gitian-builder#prerequisites

All the following instructions have been tested on *Ubuntu 18.04.2 LTS* with *docker 18.06.1-ce*

If you are on Mac OS X, make sure you have aliased `gdate` as `date` before running the build script:

```
alias date=gdate
```

## Build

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
mkdir sigs/ ; \
bin/gsign -p 'gpg --detach-sign --armor' -d sigs/ \
  -s quadrispro@gmail.com --release gaia-0.34.3 \
  $SDK_REPO/cmd/gaia/contrib/gitian-descriptors/gitian-linux.yml
```


At the end of the procedure, you should have produced two files in `dist/`:

```
$ ls -l sigs/gaia-0.34.3/quadrispro@gmail.com/
total 32
-rw-rw-r-- 1 alessio alessio 24746 May  3 00:20 gaia-0.34.3-build.assert
-rw-rw-r-- 1 alessio alessio   862 May  3 00:20 gaia-0.34.3-build.assert.asc
```
