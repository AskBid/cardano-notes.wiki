# Installation

The cardano-db-sync node connects to a locally running cardano-node (ie one connected to other nodes in the Cardano network over the internet with TCP/IP) using a Unix domain socket, retrieves blocks and stores parts of each block in a local PostgreSQL database. The database does not store things like cryptographic signatures but does store enough information to follow the chain of blocks and look at the transactions within blocks.


### Set up and run a local node
```bash
git clone https://github.com/input-output-hk/cardano-node
cd cardano-node
nix-build -A scripts.mainnet.node -o mainnet-node-local
./mainnet-node-local
```

### Set up and run the db-sync node
```
git fetch --all --tags
git checkout tags/5.0.3
```

```bash
git clone https://github.com/input-output-hk/cardano-db-sync
cd cardano-db-sync
nix-build -A cardano-db-sync -o db-sync-node
PGPASSFILE=config/pgpass-mainnet scripts/postgresql-setup.sh --createdb
PGPASSFILE=config/pgpass-mainnet db-sync-node/bin/cardano-db-sync \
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
If there isn't any `cexplorer` you should be able to use a default `psql postgress`

to list available databases do:
```postgress
postgres=# \l
```

<br>

# [`psql`](https://youtu.be/qw--VYLpxG4)

All commands once inside psql start with `\`, type `\?` for a list of commands.

<br>

### How to Connect to Databases

The previous was just a CLI to list all databases in postgress, but to actually play with a database you have to connect to it.

`psql --help` to see a list of the command options with the Connection options too.

```bash
psql -h localhost -p 5432 -U bswan cexplorer
```

but a better alternative way to connect is the following:
```bash
$ psql cexplorer
cexplorer=# \l
cexplorer=# \c cexplorer
```
to describe the structure (list of Tables) of the connected database:
```
cexplorer=# \d
```
to see all the table columns
```
cexplorer=# \d tableName
```
<br>

### Queries
```
SELECT * FROM tableName;
SELECT slot_no FROM block;
SELECT slot_no, slot_leader FROM block;
```
<br> 

# Install graphql

Proceed to [install cardano-graph-ql and Hasura](https://github.com/input-output-hk/cardano-graphql/wiki/Nix).
If the commands to start the servers don't work make sure that you are using the right psql password, which you can change by `cexplorer#= \password`

You had to install `cardano-db-sync-extended` by running:
```
nix-build -A cardano-db-sync-extended -o db-sync-node
PGPASSFILE=config/pgpass db-sync-node/bin/cardano-db-sync-extended \
    --config config/mainnet-config.yaml \
    --socket-path ../cardano-node/state-node-mainnet/node.socket \
    --schema-dir schema/
```
But in the end Hasura wasn't working so you gave up and decided to go direct from pstgresSQL database and try connect that to rails as database.





