

# Flatbuffers scheme  
All scheme is in [flatbuffers](https://github.com/hyperledger/iroha/tree/develop/flatbuffers).for now, develop branch. and grpc endpoint is written in　[endpoint.fbs]（https://github.com/hyperledger/iroha/blob/develop/flatbuffers/endpoint.fbs）

## Current endpoint
```
table Query {
  publicKey:         string (required);
  signature:         Signature (required);
 
  //====  Used by Asset repository ====
  ledgerId:          string;
  domain:            string;
  asset              string;

  //====  Used by Transaction
  limit:          uint;  
}

//== Endpoint ====
rpc_service TransactionRepository {
    get(Query):Response (streaming: "none");
}
// Used by getting Asset/Account information.
rpc_service AssetRepository {
    get(Query):Response (streaming: "none");
}
rpc_service Sumeragi {
    Torii(Transaction):Response (streaming: "none");
}
```
## Torii
When client wants to change(add/update/remove), they should send transaction to Torii  

# How to send transaction  
  
1. Create transaction  
2. Send to Torii using grpc client  
3. Check response value "OK" or "CANCELED"
  
# How to access iroha's data
  
1. Create Query above scheme.
```
table Query {
  publicKey:         string (required);
  signature:         Signature (required);
 
  //====  Used by Asset repository ====
  ledgerId:          string;
  domain:            string;
  asset              string;
}
```
2. Send to AssetRepository using grpc client  
3. Receive this data
```
table AssetResponse{
  asset:          Asset (required); // Asset is ComplexAsset / Currency
  message:        string;
  timestamp:      ulong (required);
}
```

# How to add signature
Sorry In now, only C++. I will write other languages.
```C++
  // signature is signature vector.
  // publicKey is publicKey.
  std::vector<uint8_t> aNewPeerSigBlob;
  for (auto&& c : signature) {
    aNewPeerSigBlob.push_back(c);
  }
  signatures.push_back(::iroha::CreateSignatureDirect(
      fbbConsensusEvent, publicKey, &aNewPeerSigBlob,
      current_time
  ));
```
Sorry in now, flatbuffer's knowledge.
In iroha, could you read this? 
https://github.com/hyperledger/iroha/blob/develop/core/infra/service/flatbuffer_service.cpp#L551

# How to create hash of transaction
In now, frankness implements
https://github.com/hyperledger/iroha/blob/develop/core/infra/service/flatbuffer_service.cpp#L37

# How to Register Account
  
2. Create Account and AccountAdd
```
    auto account_vec = [&] {
        flatbuffers::FlatBufferBuilder fbbAccount;

        std::unique_ptr<std::vector<flatbuffers::Offset<flatbuffers::String>>> signatories(
            new std::vector<flatbuffers::Offset<flatbuffers::String>>( {fbbAccount.CreateString("publicKey1")})
        );

        auto account = iroha::CreateAccountDirect(fbbAccount, publicKey, "alias", signatories.get(), 1);
        fbbAccount.Finish(account);

        std::unique_ptr<std::vector<uint8_t>> account_vec(
            new std::vector<uint8_t>()
        );

        auto buf = fbbAccount.GetBufferPointer();

        account_vec->assign(
            buf, buf + fbbAccount.GetSize()
        );

        return account_vec;
    }();

    auto command = iroha::CreateAccountAddDirect(fbb, account_vec.get());
```
1. Create transaction and transaction/command_type() = Command_AccountAdd
3. send a transaction to Torii

# How to Transfer
  
2. Create Account and AccountAdd
```
    auto account_vec = [&] {
        flatbuffers::FlatBufferBuilder fbbAccount;

        std::unique_ptr<std::vector<flatbuffers::Offset<flatbuffers::String>>> signatories(
            new std::vector<flatbuffers::Offset<flatbuffers::String>>( {fbbAccount.CreateString("publicKey1")})
        );

        auto account = iroha::CreateAccountDirect(fbbAccount, publicKey, "alias", signatories.get(), 1);
        fbbAccount.Finish(account);

        std::unique_ptr<std::vector<uint8_t>> account_vec(
            new std::vector<uint8_t>()
        );

        auto buf = fbbAccount.GetBufferPointer();

        account_vec->assign(
            buf, buf + fbbAccount.GetSize()
        );

        return account_vec;
    }();

    auto command = iroha::CreateAssetTransferDirect(fbb, account_vec.get(), sender, receiver);
```
2. Create transaction and transaction/command_type() = Command_AssetTransfer
3. send a transaction to Torii

# How to get the Transaction History

1. Create Query
```
table Query {
  publicKey:         string (required);
  signature:         Signature (required);
 
  limit:          uint;  
}
```
2. send a query to TransactionRepository.get

# How to get the User Information (balances, etc...)
  
1. Create Query
```
table Query {
  publicKey:         string (required);
  signature:         Signature (required);
 
  //====  Used by Asset repository ====
  ledgerId:          string;
  domain:            string;
  asset              string;
}
```
2. send a query to AssetRepository.get

