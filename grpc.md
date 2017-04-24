

# Flatbuffers scheme  
All scheme is in [flatbuffers](https://github.com/hyperledger/iroha/tree/develop/flatbuffers).for now, develop branch. and grpc endpoint is written in　[endpoint.fbs]（https://github.com/hyperledger/iroha/blob/develop/flatbuffers/endpoint.fbs）

## Current endpoint
```
rpc_service Sumeragi {

    Torii(Transaction):Response (streaming: "none");
    // ToDo rename it.

    // sumeragi uses.
    Verify(ConsensusEvent):Response (streaming: "none");
}
```
## Torii
When client wants to change(add/update/remove), they should send transaction to Torii  

# How to send transaction  
1. Create transaction  
2. Send to Torii using grpc  
3. Check response value
 
# How to access iroha's data

# How to add signature

# How to create hash of transaction

# How to Register Account

# How to Transfer

# How to get the Transaction History

# How to get the User Information (balances, etc...)

