# Transactions

## The Transaction Life Cycle

```
   ① Tx. Created by client
   |
   |　② sent to API server
   V
 +-┼--------------------+
 |     API Server       | ③　API server preliminarily checks validity of tx.,
 +-┼--------------------+   prepares it to flatbuffer format if it is not already.
   |
   | ④ Send to スメラギ (via grpc., in flatbuffer format as consensus_event)
   |
┌--V----------┐
|  | スメラギ   | ⑤ スメラギ receives tx., adds to consensus_event queue
|┌-V---------┐|
|| stateless || ⑥ スメラギ performs stateless validation (check tx. format and signature(s))
|├-V---------┤| 
|| stateful  || ⑦ スメラギ performs stateful validation (checks that 
|└-|---------┘|    the world state is valid after tx. application); an order is assigned to the transaction
└--┼----------┘ ⑧ スメラギ signs the Merkle root of the new state after applying the consensus event
   |
   | ⑨ スメラギ sends tx. to peer via grpc (flatbuffer, consensus_event)
   |
┌--V----------┐
|  |  Peers   | (10) Peer receives tx., performs validation, then signs it. 
|┌-V---------┐|      Sends to other peers until consensus is obtained.
|| stateless || 
|├-V---------┤|
|| stateful  || 
|└-|---------┘| 
└--┼----------┘
   |
   | (11) Commit order once consensus is obtained.
   |
┌--V-----------┐
|  | Ametsuchi | (12) Ametsuchi receives the tx. to store and atomically adds 
|┌-V---------┐ |      it to the database, updates the World State View (WSV), and
||    WSV    | |      updates the Hash Tree.
|├-V---------┤ |
|| Hash Tree | | 
|└-|---------┘ | 
└--┼-----------┘

```