The cardano-db-sync node connects to a locally running cardano-node (ie one connected to other nodes in the Cardano network over the internet with TCP/IP) using a Unix domain socket, retrieves blocks and stores parts of each block in a local PostgreSQL database. The database does not store things like cryptographic signatures but does store enough information to follow the chain of blocks and look at the transactions within blocks.


### Set up and run a local node
```bash
git clone https://github.com/input-output-hk/cardano-node
cd cardano-node
nix-build -A scripts.mainnet.node -o mainnet-node-local
./mainnet-node-local
```

### Set up and run the db-sync node
```bash
git clone https://github.com/input-output-hk/cardano-db-sync
cd cardano-db-sync
nix-build -A cardano-db-sync -o db-sync-node
PGPASSFILE=config/pgpass scripts/postgresql-setup.sh --createdb
PGPASSFILE=config/pgpass db-sync-node/bin/cardano-db-sync \
    --config config/mainnet-config.yaml \
    --socket-path ../cardano-node/state-node-mainnet/node.socket \
    --schema-dir schema/
```
`PGPASSFILE` is just an environment vairable to indicate where pgpass is

once you do that you may incur in this:
```bash
$ psql
psql: error: FATAL:  database "bswan" does not exist
```
that is because you are trying to connect to the default database that is called as the username but that was not setup from the cardano-db-sync setup.
The Cardano database is called `cexplorer` (for Cardano Ecplorer) so to enter in that database do:
```bash
$ psql cexplorer
```
to list available databases do:
```postgress
postgres=# \l
```