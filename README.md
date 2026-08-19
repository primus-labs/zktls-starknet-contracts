
# zktls-starknet-contracts

## Overview

The origin contract ref https://github.com/primus-labs/zktls-contracts.

## Build

Ref [Environment Setup](https://docs.starknet.io/quick-start/environment-setup/) to setup the environment.

```sh
scarb build
```

## Test

```sh
scarb test
```

## Deploy (DevNet)

**start local Starknet Devnet**

```sh
starknet-devnet --seed=0
```

**Import the account once, using a private key supplied through the environment.**

```sh
export STARKNET_ACCOUNT_ADDRESS=0x064b48806902a367c8598f4f95c305e8c1a1acba5f082d294a43793113115691
export STARKNET_ACCOUNT_PRIVATE_KEY=<local-devnet-private-key>
export STARKNET_RPC_NODE_URL=http://127.0.0.1:5050/rpc
export STARKNET_CONTRACT_ADDRESS=0x068f842547c076a2ab01e66e6a63e1f24ec7b5a0da942fc0812789038921ee8b

sncast account import \
    --address="$STARKNET_ACCOUNT_ADDRESS" \
    --type=oz \
    --url=http://127.0.0.1:5050 \
    --private-key="$STARKNET_ACCOUNT_PRIVATE_KEY" \
    --add-profile=devnet \
    --silent
```

**declare**

```sh
sncast --profile=devnet declare --contract-name=PrimusZKTLS
```
class_hash: 0x02cf465697738f0edb7e643ef4b691e1d122e945d66d091a9abd4124c5e64e7f


**Deploy**
```sh
sncast --profile=devnet deploy \
    --class-hash=0x02cf465697738f0edb7e643ef4b691e1d122e945d66d091a9abd4124c5e64e7f \
    -c "$STARKNET_ACCOUNT_ADDRESS" 0xAfC79DFa002408C479dDa0384831E73616B721C4 \
    --salt=0
```
contract_address: 0x068f842547c076a2ab01e66e6a63e1f24ec7b5a0da942fc0812789038921ee8b



## Deploy (Sepolia)

https://docs.starknet.io/quick-start/sepolia/

