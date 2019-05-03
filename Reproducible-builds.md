# This page is WIP

## Prerequisites

Make sure your system satisfy minimum requisites as outlined in https://github.com/devrandom/gitian-builder#prerequisites

All the following instructions have been tested on *Ubuntu 18.04.2 LTS* with *docker 18.06.1-ce*

## Clone repos

Checkout `alessio/reproducible-builds`, e.g.:

```sh
git clone -b alessio/reproducible-builds git@github.com:cosmos/cosmos-sdk.git
export SDK_REPO=`pwd`/cosmos-sdk
```

Clone `gitian`:

```sh
git clone https://github.com/devrandom/gitian-builder
```

## Prepare a build image

If you're using Docker:

```sh
cd gitian-builder
bin/make-base-vm --docker --suite bionic --arch amd64
export USE_DOCKER=1
```

If you want to use KVM:

```sh
cd gitian-builder
bin/make-base-vm --arch amd64
```

Download `go`:

```sh
mkdir inputs
gopkg=go1.12.4.linux-amd64.tar.gz ; \
curl -L https://dl.google.com/go/$gopkg > inputs/$gopkg
```

## Build and sign

Build:

```sh
bin/gbuild $SDK_REPO/cmd/gaia/contrib/gitian-descriptors/gitian-linux.yml \
  --commit cosmos-sdk=8f580605ff7766bf372e91ea959749304362b879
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
