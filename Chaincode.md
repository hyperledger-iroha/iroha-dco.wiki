The following is a proposal for v1.0 chaincode:

Data that are stored in Iroha consist of two types:
 1. Objects
 2. Functions

Functions can be predefined as part of the core transaction types, or can be custom defined using chaincode.

An example of a core transaction type as a function is:

```Transfer<Asset>(A, B, 100)```

Leader receives this:

SpecialTransfer:
ChaincodeBatch( ... )

```ChaincodeBatch(SpecialTransfer<Asset>(A, B, 100))```

Leader outputs this to the validating nodes:

```ChaincodeBatch(SpecialTransfer<Asset>(A, B, 100), Transfer<Asset>(A, B, 110))```

```java
class SpecialTransfer{
  void invoke(Transaction tx) {
    Transaction outputTx = new Transaction();

    outputTx.sender = tx.sender;
    outputTx.receiver = tx.receiver;

    Date d = new Date();
    if (d.day == "Thursday") {
        outputTx.value = tx.asset.value + tx.asset.value*0.1;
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

## How to implement

To enable chaincode, we are considering 2 options:

1. Use LXC to sandbox chaincode execution. We can set permissions on the container to safely execute. The advantages of this is that users can write chaincode in any language they want and the chaincode environment is portable. Disadvantages are performance issues associated with managing the containers, the need to provide SDKs in multiple languages to enable chaincode output, and the need for users to store chaincode output in a specific place.

2. Write our own language that is then converted to C++ and compiled. Advantages are speed of execution and ability to control the output. We can provide a convenient sdk in our sub language to make it easy to develop.