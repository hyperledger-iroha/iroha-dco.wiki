## Preconditions

Installed and launched postgres & redis. [TBD: add libraries] 

To bootstrap Iroha peer network, you will need to create configuration file in JSON format.

## Configuration file
* "block_store_path" — is a path to folder where blocks will be stored
* "torii_port" — port for communication between client and node 
* "pg_opt" - postgres parameters (check below)

```
{
  "block_store_path" : "/home/andrei/CLionProjects/iroha/block_store/",
  "torii_port" : 50051,
  "pg_opt" : "host=localhost port=5432 user=postgres password=mysecretpassword",
  "redis_host" : "localhost",
  "redis_port" : 6379
}
```

## Genesis block
Each peer in the same Iroha network must have the same genesis block. Genesis block is passed as a parameter to Irohad binary and is essentially a JSON document which contains transactions for zero block in the chain. It should be adjusted so that it will contain information, which is sufficient to perform functionality in the system.

[TBD: after preview add description on how to generate genesis block and its format]

An example block can be found here: [Genesis block](https://raw.githubusercontent.com/hyperledger/iroha/develop/docs/zero.block)

## Start up the server

`./irohad --config ./iroha.conf --genesis_block ./zero.block`