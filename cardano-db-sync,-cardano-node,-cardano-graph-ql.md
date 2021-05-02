## Disk Space and Nix

after you installed cardano node and db-sync few times remove and isntall again, your hard drive got completely filled with space.
You later understood was nix-store taking up all that space.
You investigated the issue thanks to [those commans/tools](https://github.com/AskBid/unix_notes/wiki/Disk-Space)
then you cleaned up the nix store by simply running
```
nix-store --gc
```
which probably needs to be run every sometime??

----

## [`systemd` service ](https://github.com/AskBid/unix_notes/wiki/servicemd)
to see how to set up `cardano-db-sync` with `systemd` service 


----
-----
-----

None of the below was necessary, as you discovered the docker installation for `graphql` looks after everything else:
### [`graphql` Installation](https://github.com/input-output-hk/cardano-graphql)
```
git clone git@github.com:input-output-hk/cardano-graphql.git
cd cardano-graphql
```
Build and Run via Docker Compose

Builds @cardano-graphql/server and starts it along with cardano-node, cardano-db-sync-extended, postgresql, and hasura:
```
docker-compose up -d --build && docker-compose logs -f
```
information_source Omit the --build to use a pre-built image from Dockerhub (or locally cached from previous build)
Check Cardano DB sync progress

Use the GraphQL Playground in the browser at http://localhost:3100/graphql:
```
{ cardanoDbMeta { initialized syncPercentage }}
```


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

```bash
git clone https://github.com/input-output-hk/cardano-db-sync
cd cardano-db-sync
git fetch --all --tags
git checkout tags/5.0.3
nix-build -A cardano-db-sync -o db-sync-node
PGPASSFILE=config/pgpass-mainnet scripts/postgresql-setup.sh --createdb
PGPASSFILE=config/pgpass-mainnet db-sync-node/bin/cardano-db-sync \
    --config config/mainnet-config.yaml \
    --socket-path ../cardano-node/state-node-mainnet/node.socket \
    --schema-dir schema/ \
    --state-dir FILEPATH
```
`PGPASSFILE` is just an environment variable to indicate where pgpass is
for state dir create a folder and declare it in the command above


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

<br>

### Troubleshooting

```
$ ss -tln | grep :5432
LISTEN  0        244            127.0.0.1:5432           0.0.0.0:* 
```

big learning was made while trying to connect to the postgres database from another remote machine you figured that the port that was forwarded and open in the firewall was still resulting closed.
This happens because hte port not only needs to be open but also there must be something listening to it. 
As you can see in the command above to understand if a port is open if the program is listening locally, or remotely, 
 127.0.01 indicates the local machine, while 0.0.0.0 indicates any remote IP.
In this trouble shooting in paricular you had to change this linei n `postgresql.conf` in `/etc/postgresql/12/main/`
```
# from this
listen_addresses = '*' 
# to
listen_addresses = '0.0.0.0' 
```
and you had to comment the 127.0.0.1 here (/etc/postgresql/12/main/pg_hba.conf):
```
# TYPE   DATABASE      USER        ADDRESS        METHOD
host        all        all        0.0.0.0/0        md5

local   all             postgres                                peer
# ...
# ...
# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     peer
# IPv4 local connections:
#host    all             all             127.0.0.1/32            md5
```






