this is what worked in the end:
```
$ cd /opt/cardano/cnode/cardano-leader-logs
$ cncli sync --host 127.0.0.1 --port 8081

$ ledger-state

$ cncli leaderlog --ledger-set next --ledger-state ~/ledger.json --byron-genesis /opt/cardano/cnode/files/byron-genesis.json --pool-id c70d35ffc108348294aac06f8f2fc65eae8bef2c4723c535ebc0830a --shelley-genesis /opt/cardano/cnode/files/genesis.json --db /opt/cardano/cnode/cardano-leader-logs/cncli.db --tz UTC --pool-vrf-skey /opt/cardano/cnode/cardano-leader-logs/vrf.skey
```
----------------
you need to sync the DB first, see below
to get leaderlog of next epoch, you need to use the [scripts](https://github.com/AndrewWestberg/cncli/blob/develop/INSTALL.md#helper-scripts)
```
$ ./cncli-leaderlog.sh next UTC
```
it is though unlikely that is good to go, you'll have to edit it to match all of your file and paths
```
$ subl ./cncli-leaderlog.sh
```
at line `32` indicates where thefile will save the results.
in this case I have already edited:
```
getLeader > /opt/cardano/cnode/cardano-leader-logs/leaderlog.json
```
read the blocks you got next epoch:
```
$ cat /opt/cardano/cnode/cardano-leader-logs/leaderlog.json
```
------

[cncli repo](https://github.com/AndrewWestberg/cncli/blob/develop/INSTALL.md)

```
curl -sLJ https://github.com/AndrewWestberg/cncli/releases/download/v2.0.3/cncli-2.0.3-x86_64-unknown-linux-gnu.tar.gz -o /tmp/cncli-2.0.3-x86_64-unknown-linux-gnu.tar.gz

tar xzvf /tmp/cncli-2.0.3-x86_64-unknown-linux-gnu.tar.gz -C /usr/local/bin/

cd cardano-leader-logs/

socket

cncli sync --host 127.0.0.1 --port 8088

```
creates a db to use for leader log.

```
cd cardano-leader-logs/
```
folder where `cncli.db` is located and written from previous commands.
write ledger state
```
cardano-cli query ledger-state --mainnet --out-file ledgerstate-260.json
```

```
cncli leaderlog \
--pool-id c70d35ffc108348294aac06f8f2fc65eae8bef2c4723c535ebc0830a \
--pool-vrf-skey /opt/cardano/cnode/cardano-leader-logs/vrf.skey \
--byron-genesis /opt/cardano/cnode/files/byron-genesis.json \
--shelley-genesis /opt/cardano/cnode/files/genesis.json \
--ledger-state ./ledgerstate-260.json \
--ledger-set current
```

werdly enough with ledger state did not work if you remove that flag and add `--db cncli.db` it worked

```
cncli leaderlog \
--pool-id c70d35ffc108348294aac06f8f2fc65eae8bef2c4723c535ebc0830a \
--pool-vrf-skey /opt/cardano/cnode/cardano-leader-logs/vrf.skey \
--byron-genesis /opt/cardano/cnode/files/byron-genesis.json \
--shelley-genesis /opt/cardano/cnode/files/genesis.json \
--ledger-set 260 \
--tz 'Europe/London' \
--db cncli.db
```
