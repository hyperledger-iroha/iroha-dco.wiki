Data that are stored in Iroha consist of two types:
 1. Objects
 2. Functions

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