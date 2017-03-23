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
|└-|---------┘|    the world state is valid after tx. application)
└--┼----------┘ ⑧ スメラギ signs consensus event
   |
   | ⑨ スメラギ sends tx. to peer via grpc (flatbuffer, consensus_event)
   |
┌--V----------┐
|  |  Peers   |  Peer
|┌-V---------┐|
|| stateless || ⑥ スメラギ performs stateless validation (check tx. format and signature(s))
|├-V---------┤|
|| stateful  || ⑦ スメラギ performs stateful validation (checks that 
|└-|---------┘|    the world state is valid after tx. application)
└--┼----------┘
```