Welcome to the ckbstats wiki!

## How to deploy

### Minimum requirements

| Components | Version | Description |
|----------|-------------|-------------|
| [Node](https://nodejs.org/dist/) | &ge; v16.19.0 | NodeJs programming language |
| [CKB](https://github.com/nervosnetwork/ckb) | &ge; v0.101.0 | CKB Nodes |

### server
First, we should start server.

```bash
git clone https://github.com/Daryl-L/ckbstats.git server
cd server && yarn server
```

Modify or create the `.env` file in packages/server

```
SERVER_PORT=3002
CKB_NETWORK=AGGRON
CKB_INDEXER_URL=https://mainnet.ckb.dev/index
CKB_RPC_URL=https://mainnet.ckb.dev/rpc
```

### agent

It is not necessary.

```bash
git clone https://github.com/Daryl-L/ckbstats.git agent
cd server && yarn agent
```

Modify or create the `.env` file in packages/agent

```
SERVER_PORT=3002
CKB_NETWORK=AGGRON
CKB_INDEXER_URL=http://10.10.10.149:32365
CKB_RPC_URL=http://10.10.10.158:31123
CKBSTATS_URL=http://localhost:3002/report
CKBSTATS_NAME=test1
```

### server
Finally, we should start ui.

```bash
git clone https://github.com/Daryl-L/ckbstats.git ui
cd server && yarn ui
```

Modify or create the `.env` file in packages/ui

```
REACT_APP_SERVER_URL=your server api url
PORT=3001
```

## Datasource

### chart

BEST BLOCK: the latest block number from rpc `get_block_by_number`.

UNCLES: the uncles from rpc `get_block_by_number`.

LAST BLOCK: the current timestamp sub the block timestamp from rpc `get_block_by_number`.

AVG BLOCK TIME: the average block times in one epoch.

AVG NETWORK HASHRATE: difficulty from rpc `get_block_chain_info` to mod the average block time.

DIFFICULTY: difficulty from rpc `get_block_chain_info`.

BLOCK TIME: a set of time for past 50 blocks.

UNCLE COUNT: a set of uncles for past 50 blocks.

BLOCK PROPAGATION: latency from rpc `ping_peers`.

TRANSACTIONS: transactions from rpc `get_block_by_number`.

GAS SPENDING: txsFee from rpc `get_block_economic_state`.

DIFFICULTIS: a set of difficulties for past 50 epoches.

### node list

name: miner defined

version: version from `get_local_node_info`.

node latency: latency from rpc `ping_peers`.

peers: peers count from `get_peers`.

block_number: the latest block number from rpc `get_block_by_number`.

pending_transactions: pending txes from `get_raw_tx_pool`.

total difficulty: difficulty from rpc `get_block_chain_info`.

uncles: the uncles from rpc `get_block_by_number`.

last_block_time: the current timestamp sub the block timestamp from rpc `get_block_by_number`.