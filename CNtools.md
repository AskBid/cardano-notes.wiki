remember that when running gLiveView it reads into the `env` file present in `/scripts`. Changing the variable `CNODE_PORT` in there will change the node shown from gLiveView. Remember to set also the right socket path variable (`$ socket` and `$socket1` if on Dell tower set `$CARDANO_NODE_SOCKET_PATH` otherwise). 

### gLiveView
how to start gLiveView so that it shows the BP and not the relay?
simple, gLiveView fetches the `env` file to look for the node port, which is usually set to that of the realy, you can interchange that number and launch a gLiveView instance jsut after to connect it to the port just saved in env file.