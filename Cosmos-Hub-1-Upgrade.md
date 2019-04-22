# Instructions

The following document describes the necessary steps involved that a full node
must take in order to upgrade from `cosmoshub-1` to `cosmoshub-2`. The Cosmos team
will post an official updated genesis file, but it is recommended that validators
execute the following instructions in order to verify the resulting genesis file.


## Risks

As a validator performing the upgrade procedure on your consensus nodes carries a heightened risk of double-signing and being slashed. The most important piece of this procedure is verifying your software version and genesis file hash before starting your validator and signing.

The riskiest thing a validator can do is discover that they made a mistake and repeat the upgrade procedure again during the network startup. If you discover a mistake in the process, the best thing to do wait for the network to start before correcting it. If they network is halted and you have started with a different genesis file than the expected one, seek advice from a Tendermint developer before resetting your validator.

## Preliminary

Given the acceptance of the transfers enablement proposal which encompasses the
v0.34.0 release of the SDK, the Cosmos network, `cosmoshub-1`, will halt at
block 500,000 and will upgrade to `cosmoshub-2` using the v0.34.0 (`0f7877c2`) release
of the SDK.

Since v0.33.x, the SDK has upgraded to use Golang's new [module](https://github.com/golang/go/wiki/Modules)
system. If you see any errors when building or installing relating to your `$GOPATH`,
you must set the environment variable `GO111MODULE=on` before building or installing.

## Steps

1. The version of the SDK, v0.33.0, which currently all full nodes in the network
run, contains a zero height export bug related to distribution. This bug has been
fixed in a hotfix release v0.33.2 (`dba33693`). (skip this step if you already have v0.33.1+)

   * Checkout and install the v0.33.2 release

   ```shell
   $ git checkout v0.33.2; make install
   ```

   * Verify the binary versions

   ```shell
   $ gaiacli version --long
   cosmos-sdk: 0.33.2
   git commit: dba33693c4b714db7c01eb3926edf780be12a8e5
   vendor hash: 9aaf52ef4de69f6422b4e43f397a544d7bc02fcd
   build tags: netgo ledger
   go version go1.12.1 darwin/amd64
   ```

   ```shell
   $ gaiad version --long
   cosmos-sdk: 0.33.2
   git commit: dba33693c4b714db7c01eb3926edf780be12a8e5
   vendor hash: 9aaf52ef4de69f6422b4e43f397a544d7bc02fcd
   build tags: netgo ledger
   go version go1.12.1 darwin/amd64
   ```

2. Export existing state from `cosmoshub-1`.

   * Export genesis state to file

   ```shell
   $ gaiad export --for-zero-height --height=500000 > cosmoshub_1_genesis_export.json
   ```

   * Verify the SHA256 of the (sorted) generated export file

   ```shell
   $ jq -S -c -M '' cosmoshub_1_genesis_export.json | shasum -a 256
   470de0ef2f6d3dac0c6d24cb00bcb55f9866f66a89958cc29f00dd15250bf534  cosmoshub_1_genesis_export.json
   ```

3. At this point you now have a valid exported genesis state. All further steps
now require the v0.34.1 release of the SDK.

   * Checkout and install the v0.34.1 release

   ```shell
   $ git checkout v0.34.1; make install
   ```

   * Verify the binary versions

   ```shell
   $ gaiacli version --long
   cosmos-sdk: 0.34.1
   git commit: b85371ae512da9b0f035587ea977d728ff5fdfdc
   vendor hash: b0ee613acca9a3a572b558d0481ec7baa008f732431392af81db3555c92c8dd7
   build tags: netgo ledger
   go version go1.12 linux/amd64
   ```

   ```shell
   $ gaiad version --long
   cosmos-sdk: 0.34.1
   git commit: b85371ae512da9b0f035587ea977d728ff5fdfdc
   vendor hash: b0ee613acca9a3a572b558d0481ec7baa008f732431392af81db3555c92c8dd7
   build tags: netgo ledger
   go version go1.12 linux/amd64
   ```

4. The exported genesis state generated in step (2) must now be modified to
include the agreed upon parameter changes in the governance proposal(s). Note, it
is recommended to review the script to make sure all agreed upon parameters exist
and are modified as expected.

```
$ python contrib/export/v0.33.x-to-v0.34.0.py cosmoshub_1_genesis_export.json \
  --chain-id=cosmoshub-2 --start-time=2019-04-22T17:00:00Z | jq -S -c -M '' > genesis.json
```

Verify the SHA256 of the final genesis JSON:

```
$ sha256sum genesis.json
1e349fb39b85f7707ee78d39879f9d5d61f4d30f67980bb0bf07bd35b2f8bf30  genesis.json
```

5. Reset state

```
$ gaiad unsafe-reset-all
```

6. Restart the node!