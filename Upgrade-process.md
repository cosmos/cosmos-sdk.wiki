In order to upgrade a genesis file between versions, we offer a migrate script that upgrade from one version to the next one:

```bash
# if using a 0.34.7 chain
git checkout v0.34.7 && make install

# export your current state into a genesis file
gaiad export > v0_34_7_genesis.json

# reset all data
gaiad unsafe-reset-all

# checkout the current release
git checkout v0.36.0 && make build-genesis-migrate

# modify the genesis to be compatible with 0.34
./build/migrate genesis v0.36 v0_34_7_genesis.json --time <genesis-start-time-rfc3339> --chain-id=<new-chain-id> > [path_to_genesis.json]
```

The resulting genesis will be importable into the targeted version of the dapp (in this example `gaia`) using the SDK.

## Example with testnet

Before doing a migration on mainnet, it is recommended to try the commands against the testnet.

Given a fresh machine, with a working go 12.5 environment, we could prove a 2 version upgrade with this meta-script:

```bash
ACCOUNT=myexample
NETWORK=gaia-13k


mkdir -p ${GOPATH}/src/github.com/cosmos/cosmos-sdk
cd ${GOPATH}/src/github.com/cosmos
git clone https://github.com/cosmos/cosmos-sdk.git
cd cosmos-sdk
git checkout v0.33.2
make install
gaiad init ${ACCOUNT} --chain-id ${NETWORK}
curl https://raw.githubusercontent.com/cosmos/testnets/master/${NETWORK}/genesis.json -o ~/.gaiad/config/genesis.json
sed -i '/persistent_peers = ""/c\persistent_peers = "c24f496b951148697f8a24fd749786075c128f00@35.203.176.214:26656"' .gaiad/config/config.toml
# gaiad start
# [kill gaiad]


# First we need to upgrade from 0.33 to 0.34
gaiad export > ~/v0_33_2_genesis.json
gaiad unsafe-reset-all
git checkout v0.34.7
make install
python3 contrib/migrate/v0.33.x-to-v0.34.0.py --chain-id=gaia-13k-034 ~/v0_33_2_genesis.json > ~/.gaiad/config/genesis.json
# OPTIONAL: is not mandatory to start gaia in this middle step
# gaiad start
# [kill gaiad]


# Now let's upgrade from 0.34 to 0.36
gaiad export > ~/v0_34_7_genesis.json
gaiad unsafe-reset-all
git checkout master # TODO: replace with v0.36.0 once the tag is released
make build-genesis-migrate
./build/migrate genesis v0.36 ~/v0_34_7_genesis.json --time <genesis-start-time-rfc3339> --chain-id <new-chain-id> > ~/.gaiad/config/genesis.json

# OPTIONAL SIMULATION TO CHECK CORRECTNESS
go test -mod=readonly github.com/cosmos/cosmos-sdk/simapp -run TestFullAppSimulation -SimulationEnabled=true -SimulationNumBlocks=100 -SimulationBlockSize=200 -SimulationCommit=true -SimulationSeed=99 -SimulationPeriod=5 -v -timeout 24h --SimulationGenesis ~/.gaiad/config/genesis.json
cd ${GOPATH}/src/github.com/cosmos

# Needed since v0.36.0 as gaia has been removed from the SDK repo
git clone https://github.com/cosmos/gaia.git
git checkout master # TODO: replace with proper tag when released
cd gaia
make install
gaiad start
```