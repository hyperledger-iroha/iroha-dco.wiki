# How to use 

## Create point demo application
demo application requires this function

- Create Account
- Create Asset like Yen, Dollar, ...
- Account can transfer my balance to other account( transfer amount <= my balance amount

## Setup iroha 
- Read it.

## Create account.
```c++
  auto publicKey = "SamplePublicKey";
  flatbuffers::FlatBufferBuilder fbb;

  auto account_vec = [&] {
    flatbuffers::FlatBufferBuilder fbbAccount;
    std::unique_ptr<std::vector<flatbuffers::Offset<flatbuffers::String>>>
        signatories(new std::vector<flatbuffers::Offset<flatbuffers::String>>(
            {fbbAccount.CreateString("publicKey1")}));

    auto account = iroha::CreateAccountDirect(fbbAccount, publicKey, "PrevPubKey", "alias",
                                              signatories.get(), 1);
    fbbAccount.Finish(account);

    std::unique_ptr<std::vector<uint8_t>> account_vec(
        new std::vector<uint8_t>());

    auto buf = fbbAccount.GetBufferPointer();

    account_vec->assign(buf, buf + fbbAccount.GetSize());

    return account_vec;
  }();

  auto command = iroha::CreateAccountAddDirect(fbb, account_vec.get());
  std::vector<uint8_t> signatureBlob{'a', 'b', 'c', 'd'};
  std::vector<uint8_t> hashBlob{'b', 'e', 'e', 'f'};
  std::vector<uint8_t> dataBlob{'d', 'e', 'a', 'd'};

  std::vector<flatbuffers::Offset<iroha::Signature>> signatureOffset_vec{
      iroha::CreateSignatureDirect(fbb, publicKey, &signatureBlob)};
  auto tx_offset = iroha::CreateTransactionDirect(
      fbb, publicKey, iroha::Command::AccountAdd, command.Union(),
      &signatureOffset_vec, &hashBlob, datetime::unixtime(),
      iroha::CreateAttachmentDirect(fbb, "none", &dataBlob));
  fbb.Finish(tx_offset);
  auto tx = flatbuffers::BufferRef<iroha::Transaction>(fbb.GetBufferPointer(),
                                                       fbb.GetSize());
```