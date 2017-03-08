Data that are stored in Iroha consist of two types:
 1. Objects
 2. Functions

Functions can be predefined as part of the core transaction types, or can be custom defined using chaincode.

An example of a core transaction type as a function is:

```Transfer<Asset>(A, B)```

Leader receives this:

SpecialTransfer:
ChaincodeBatch( ... )

```ChaincodeBatch(SpecialTransfer<Asset>(A, B, 100))```

Leader outputs this to the validating nodes:

```ChaincodeBatch(SpecialTransfer<Asset>(A, B, 100), Batch(Transfer<Asset>(A, B, 110)), Update<Asset>("Ishikawa"))```

```java
class SpecialTransfer{
  void invoke(Api::Transaction tx) {
    Api::Transaction outputTx = new API::Transaction();
    outputTx.sender = tx.sender;
    outputTx.receiver = tx.receiver;

    Date d = new Date();
    if (d.day == "Thursday") {
        outputTx.value = tx.value + tx.value*0.1;
    }

    return outputTx;
  }
}
```

```ChaincodeBatch<[Function_Name](Input), ?>```

```ChaincodeBatch<Input, Output>```
```ChaincodeBatch<Input, Batch<Output>>```

Stored functions are referred to as **chaincode** and can be set by users with the proper permissions.

```
┏━━━━━━━━ MizukiDomain━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃     Asset         Function                                      ┃
┃┏━ MizukiYen ━━┓  Transfer <=> MizukiDomainTransferSmartContract ┃
┃┃   integer    ┃    ┣━ <MizukiYen> <-  template specialization   ┃
┃┗━━━━━━━━━━━━━━┛    ┗━ <NaoYen>                                  ┃
┃┏━   NaoYen  ━━┓  Add      <=> MizukiDomainAddSmartContract      ┃
┃┃   integer    ┃    ┗━ <NaoYen>                                  ┃
┃┗━━━━━━━━━━━━━━┛  MyCalc                                         ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
```