# Transactions

## The Transaction Life Cycle

```
   ① Tx. Created by client
   |
   |　② sent to API server
   V
 +-┼--------------------+
 |     API Server       | ③　API server preliminarily checks validity of tx.
 +-┼--------------------+
   |
   | ③
```